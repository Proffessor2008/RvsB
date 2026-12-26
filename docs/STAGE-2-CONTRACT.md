# Stage 2 — внутренний контракт (движок, команды, IPC)

> **Исторический снимок.** Отчёт об этапе 2 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

> Рабочий документ для параллельной реализации Этапов 2–3. Не является
> пользовательской документацией; итоговые отчёты — `STAGE-2.md`, `STAGE-3.md`.

## 1. Зоны ответственности

| Область | Владелец | Файлы |
|---|---|---|
| Доменные типы, `EffectIntent`, `PlayerState.access/pivots`, reachability | lead | `crates/rvb-core/src/model/`, `command/plan.rs`, `command/error.rs` |
| Парсеры/планировщики новых утилит | ops-dev | `crates/rvb-core/src/command/**`, новые `tests/stage2_*.rs` |
| Движок, планировщик ресурсов, эффекты, AI | live-dev | `crates/rvb-live/**` |
| WebSocket-протокол, хост/клиент, лобби | net-dev | `crates/rvb-net/**` |
| Stage 3 UI | ui-dev | `src/**`, `index.html`, `tailwind.config.ts`, `package.json` (deps) |
| Tauri-интеграция, tutorial hints, сетевой мост, финальная сборка | lead | `src-tauri/**`, `Cargo.toml`, docs |

Core-тесты Этапа 1 должны остаться зелёными (кроме одного теста
`unsupported_tools_are_rejected…`: после реализации утилит он должен проверять
реально неизвестную программу, например `metasploit`).

## 2. Уже добавленные типы (lead)

* `PlayerState.access: BTreeMap<NodeId, AccessLevel>` — foothold Red (не для Blue).
* `PlayerState.pivots: BTreeSet<NodeId>` — узлы с активным SSH/chisel-туннелем.
* `ToolId::Exfil` — игровая утилита эксфильтрации (`exfil`).
* `EffectIntent` расширен вариантами (см. `command/plan.rs`):
  `BruteForce`, `ExploitCve`, `EstablishPivot`, `EnumeratePrivilegeEscalation`,
  `EscalatePrivilege`, `ExfiltrateFile`, `WipeEvidence`, `DisruptNode`,
  `SqlInjection`, `RevealForensics`, `ListProcesses`, `KillProcess`, `PatchService`,
  `DeployHoneypot`, `StartRestore`.
* Вспомогательные enum: `ExploitPayload { ReverseShell, WebShell, Persistence }`,
  `WipeMethod { Shred, Rm }`, `DisruptionMethod { Dd, ForkBomb }`.
* Новые коды ошибок: `TargetUnreachable`, `RequirementNotMet`.
* `GameState::red_reachable_nodes()` / `is_red_reachable(&NodeId)` — BFS от gateway;
  ребро с `requires_pivot` проходимо только из узла в `red.pivots`; знания Red
  обязательны. Red-планировщики обязаны отклонять недостижимую известную цель
  кодом `TargetUnreachable` (для nmap — до `TargetNotDiscovered`).

## 3. Грамматика новых команд и эффекты

Общие правила: флаги в любом порядке до цели/операнда, канонический порядок —
как в таблице; дубли/конфликты/неизвестные флаги — ошибка; цели-узлы
разрешаются по IP/hostname; Red-действия требуют известной и достижимой цели
(`red_reachable_nodes`), Blue-действия — существующего узла. Все проверки
делает `plan_command` (планировщик не мутирует состояние); движок повторно
проверяет изменяемые условия в момент выполнения.

### Red Team

| Команда (каноническая запись) | Эффект | Условия/смысл |
|---|---|---|
| `hydra -l <login> -P <wordlist> -t <1..64> -s <port> <target>` | `BruteForce { node, port, service, login, wordlist, threads }` | Порт открыт, сервис `ssh|ftp|http|https|smtp`. `-t` по умолчанию 8, `-l` = admin, `-P` = rockyou.txt. SSH/FTP/HTTP успех → foothold User (если его ещё нет); SMTP — шумная диверсия без доступа. Требует reachable+known. |
| `exploit --cve <CVE> --rhost <target> --payload <reverse_shell\|web_shell\|persistence>` | `ExploitCve { node, cve, payload }` | CVE известна Red (`known_vulnerabilities`), есть у узла, не пропатчена, сервис открыт. Успех → User (или сохраняет Root), node Compromised, ReverseShell/WebShell процесс; payload `persistence` добавляет Backdoor. |
| `chisel -D <port> --node <id>` или `chisel -L <local>:<host>:<port> --node <id>` | `EstablishPivot { node, local_port, dynamic }` | Нужен foothold ≥ User на узле; `-D` и `-L` взаимоисключающие. Успех → `red.pivots.insert(node)`. `ssh` принимает ту же грамматику (программа ssh). |
| `ssh -D <port> --node <id>` / `ssh -L <local>:<host>:<port> --node <id>` | `EstablishPivot { … }` | То же, что chisel; отдельный `ToolId::Ssh`. |
| `linpeas --node <id>` | `EnumeratePrivilegeEscalation { node }` | Нужен User+ на узле. Добавляет файлы узла в `red.knowledge.known_files`, пишет вывод в RedConsole. |
| `sudo --node <id>` | `EscalatePrivilege { node }` | Нужен foothold ≥ User; успех → Root, добавляет Backdoor `local_account`; если все CVE узла пропатчены — `RequirementNotMet`. |
| `exfil --node <id> --file <path>` | `ExfiltrateFile { node, path }` | Нужен Root на узле; файл существует. Помечает `file.exfiltrated=true`; при совпадении с main-целью завершает матч. |
| `shred [-u] [-z] <path> --node <id>` | `WipeEvidence { node, path, method: Shred }` | Нужен foothold ≥ User; файл существует. Удаляет файл; для `/var/log/...` удаляет ещё не раскрытые Forensic-логи узла. |
| `rm [-r] [-f] <path> --node <id>` (также `-rf`) | `WipeEvidence { node, path, method: Rm }` | То же; канонизация флагов: `-rf`, если оба. |
| `dd [if=<src>] [of=<dst>] [bs=<size>] --node <id>` | `DisruptNode { node, method: Dd, threads: None }` | Нужен User+; по умолчанию `/dev/zero`, `/dev/sda`, `1M`. В конце узел Down (health=0), Red доступ снимается, целостность пересчитывается; диверсия `disrupt_node` закрывается. |
| `forkbomb --node <id> [--threads <1..512>]` | `DisruptNode { node, method: ForkBomb, threads: Some(n) }` | Нужен User+; по умолчанию 128 потоков. В конце узел Down. |
| `sqlmap -u <url> [--dbs] [--dump] [--level <1..5>] [--risk <1..3>]` | `SqlInjection { node, url, dbs, dump, level, risk }` | URL `http://`/`https://` с host из известного reachable узла и открытым web-портом; level по умолч. 1, risk 1. Шумный; результат — RedConsole/логи, без прямого доступа. |

### Blue Team

| Команда (каноническая запись) | Эффект | Условия/смысл |
|---|---|---|
| `tcpdump -i <iface> [-n] [port <p>] [host <ip>] [--node <id>]` | `RevealForensics { node?, port?, host?, interface, numeric }` | `-i` по умолч. `any`, `-n` опционален. Раскрывает подходящие ещё не раскрытые `Forensic`-логи; создаёт SIEM-лог. |
| `ps aux [--node <id>]` | `ListProcesses { node? }` | Показывает процессы (лог/вывод Blue); без `--node` — все узлы. |
| `kill -9 <pid> --node <id>` | `KillProcess { node, pid, signal: 9 }` | Процесс должен существовать. Удаляет процесс; если это reverse shell и на узле нет Root/backdoor — снимает доступ Red и возвращает Online. |
| `patch --node <id> --service <service>` | `PatchService { node, service }` | Должна быть хотя бы одна непропатченная CVE этого сервиса. В конце все CVE сервиса `patched=true`; длительность = max(patch_seconds). |
| `honeypot --deploy --port <1..65535> --fake-service <name> [--node <id>]` | `DeployHoneypot { node, port, fake_service }` | `--node` по умолч. gateway. Ловушка в runtime движка: атака Red на этот порт даёт Blue Critical-лог с IP Red и сигнатурой. |
| `restore --node <id> [--clean-backdoors]` | `StartRestore { node, clean_backdoors }` | 45 с. Нельзя для Restoring; требуется Down/Compromised. На старте статус Restoring, `Node.restore`; в конце доступ возвращается по backdoor, если их не очистили; целостность восстанавливается на вес узла (SLA-урон остаётся). |
| `ufw` | алиас `iptables` | В `parse_command` программа `ufw` парсит те же аргументы, что iptables, и нормализуется в `iptables …`; отдельного AST нет. |

Новые `ParsedCommand` варианты — по одному на утилиту (кроме ufw-алиаса),
`#[serde(tag = "tool", rename_all = "snake_case")]` сохраняет существующий
wire-format (как у nmap/iptables). Канонические строки должны быть
идемпотентны: `parse(canonical) == parse(line)`.

### Стоимость, шум, логи (новые команды)

Числа — на усмотрение ops-dev, но детерминированные и задокументированные в
`COMMAND_MODEL.md`/`STAGE-2.md`. Требования:

* шумные атаки (hydra с большим `-t`, `sqlmap --risk 3`, `forkbomb`, `dd`)
  дают `Elevated/Critical`; тихие (`linpeas`, `chisel`, `sudo`, `exfil`, `shred`)
  — `Stealth` (<35) с Forensic-логами, если это атака; локальные Blue-действия —
  `Silent` (0) + Siem Audit-логи;
* планы обязаны содержать `logs`-прогноз (Siem/Forensic/RedConsole) и
  `resource_demand`; длительности: restore ровно 45 с, patch из CVE,
  exploit из `exploit_seconds`, hydra/остальные — разумные 3–30 с;
* SLA-прогноз для iptables остаётся как в Этапе 1.

## 4. `rvb-live` — движок и AI

Публичный API (минимальный, его используют net/Tauri):

```rust
pub struct MatchEngine { /* state: GameState, runtime, bots… */ }
pub struct SubmitOutcome { pub job_id: JobId, pub status: JobStatus, pub canonical_command: String, pub duration_secs: u32 }

impl MatchEngine {
    pub fn new(state: GameState) -> Self;
    pub fn new_solo(human_team: Team, difficulty: AiDifficulty) -> Result<Self, String>;
    pub fn enable_ai(&mut self, team: Team, difficulty: AiDifficulty);
    pub fn start_match(&mut self);                  // Lobby -> Running
    pub fn state(&self) -> &GameState;
    pub fn view_for(&self, team: Team) -> GameView;
    pub fn preview(&self, team: Team, line: &str) -> Result<ExecutionPlan, CommandError>;
    pub fn submit_command(&mut self, team: Team, line: &str) -> Result<SubmitOutcome, CommandError>;
    pub fn advance(&mut self, delta_ms: u64);      // ticks + AI + completions + SLA
    pub fn is_finished(&self) -> bool;
}
```

* Внутренний шаг — 100 мс; `advance` дробит delta. Реальное время подаёт Tauri/
  net; `clock.elapsed_ms` — единственное игровое время. AI и таймеры — только
  внутри движка.
* Ресурсы: активные (Running) задачи резервируют `ResourceDemand` в
  `PlayerResources`; задачи, не влезающие в CPU 100 / RAM / канал, получают
  `Queued` и стартуют в порядке постановки, когда ресурсы освободятся. На
  старте/финише обновляются `cpu_load_pct`, `ram_used_mb`, `bandwidth_used_kbps`.
* `SubmitOutcome.status` = Queued/Running. `GameJob.started_at_ms`/`completes_at_ms`
  заполняются; у Queued `completes_at_ms=0` до старта. `state.jobs` хранит все
  задачи матча; runtime-детали (parsed/plan) — в движке.
* Завершение: применить `EffectIntent`, добавить `plan.logs` (id/time/revealed),
  затем результат-логи. `next_log_id`/`next_job_id` инкрементировать.
* SLA: `integrity = max(0, 100 - outage_weights - sla_damage)`. Дренаж
  `drain_per_minute` копится в милли-единицах (`rate * ms`, 60 000 = 1 п.п.);
  остаток сохраняется. Целостность пересчитывать после изменений статусов/SLA.
* Победа: main-цель Red → Red/MainObjectiveCompleted; целостность 0 →
  Red/IntegrityDepleted; таймер 0 при целостности >0 → Blue/TimeExpired.
  На Finished команды отклоняются, `advance` не меняет состояние.
* `EffectIntent::StartRestore`: статус Restoring и `Node.restore` ставятся на
  старте задачи; через 45 с — финализация. Backdoor без очистки возвращает
  доступ Red (статус Compromised), с `clean_backdoors` — Online, доступ снят.
* AI вызывается движком раз в свой интервал; вход — **только `GameView`**
  (своя сторона), выход — строки команд, отправляемые через `submit_command`.
  Red AI: разведка → foothold → pivot → Root → exfil + шумные диверсии.
  Blue AI: мониторинг алертов → точечный iptables по атакующему IP →
  patch/kill → restore; избегать trusted-сетей и SLA-штрафов. Сложности
  Intern/Specialist/Apt меняют скорость реакции, выбор флагов/шума и полноту
  цепочки. Бот должен укладываться в ≤100 мс CPU на решение (без sleeps).

## 5. `rvb-net` — WebSocket

* `tokio-tungstenite`, JSON-протокол с `#[serde(tag = "type", rename_all = "snake_case")]`.
* Сервер (хост): bind `127.0.0.1:0` (или заданный порт), генерирует room code
  (6–8 символов), принимает одного клиента по коду, назначает ему
  противоположную сторону. Хост — единственный авторитет: тикает `MatchEngine`
  (например, 200 мс), рассылает `GameView` для team хоста и клиента.
* Клиент: подключается по `ws://…`, отправляет hello с кодом, получает team +
  snapshot, отправляет команды/preview-запросы, получает ack/ошибки/snapshot.
  Клиент не создаёт `GameState` и не выполняет план. Сервер проверяет, что
  `team` сообщения совпадает с привязанной к соединению. Клиент не может
  запросить чужой `GameView`.
* Протокол минимум: hello/welcome/lobby, snapshot, submit command/ack/reject,
  preview request/response, ping/pong (или WS ping), error. Все ID коррелируют
  запрос-ответ. Состояние лобби до старта: ожидание, подключён, матч начался.
* Лобби: матч стартует, когда подключился клиент; до этого `phase=Lobby` и
  часы стоят. Host UI получает `SessionInfo` через Tauri-мост.
* Обязательны тесты: два клиента/хост на localhost, wrong room code,
  подключение второго клиента, команда не своей стороны, синхронизация
  тиков, preview round-trip, закрытие/ошибки. Никакого реального внешнего
  трафика/интернета.

## 6. Tauri API для Stage 3 UI

Аргументы Tauri — однословные (`team`, `difficulty`, `line`, `url`, `code`).

```ts
type SessionMode = "idle" | "solo" | "host" | "client";
interface SessionInfo {
  mode: SessionMode; team: Team | null; difficulty: AiDifficulty | null;
  room_code: string | null; endpoint: string | null;
  match_ready: boolean; connected: boolean; error: string | null;
}
interface SubmitAck { job_id: number; canonical_command: string; status: "queued" | "running"; }
interface TutorialHint { step: number; title: string; body: string; tool: string | null; example: string | null; }
```

| Команда | Аргументы | Результат |
|---|---|---|
| `start_solo` | `team, difficulty` | `SessionInfo` — локальный матч с AI-противником; тикает бэкенд |
| `get_session_info` | — | `SessionInfo` |
| `get_game_view` | `team` | `Result<GameView, string>` — при `match_ready=false` ошибка |
| `preview_command` | `team, line` | `Result<ExecutionPlan, CommandError>` (в client — через хост) |
| `submit_command` | `team, line` | `Result<SubmitAck, CommandError>` — реальная постановка в движок |
| `host_game` | `team` | `SessionInfo` — ждёт клиента, `match_ready=false` |
| `join_game` | `url, code` | `SessionInfo` — после welcome/snapshot |
| `leave_game` | — | `SessionInfo` (idle) |
| `get_command_catalog` | — | `CommandCatalog` — примеры для чипов |
| `get_tutorial_hint` | `team` | `TutorialHint` |
| `reset_game` | `team, difficulty` | `GameView` — совместимый алиас start_solo |

`CommandError` в rejection — объект `{ code, message, argument?, hint? }`;
для транспортных/сессионных ошибок code может быть вне core-enum (например
`transport_error`, `session_not_ready`) — TS-тип `code: string`.

Tauri после каждого шага движка (≈200–250 мс) позволяет UI опрашивать
`get_session_info`/`get_game_view`; допустим polling ~400–500 мс. Для
client-режима `get_game_view(team)` возвращает последний снимок, полученный по
WS (только для team клиента).

## 7. Stage 3 UI (ui-dev)

Полностью заменить диагностический workbench на рабочий стол:
Window Manager (drag/resize/z-index/focus/minimize/close), taskbar/tray/clock,
2–3 вкладки xterm.js (Tab-автодополнение утилит/путей, история ↑↓, цветной
stdout/stderr), Конструктор команд (иконки, модалка с чекбоксами флагов в
каноническом порядке, ручной ввод аргументов, live-строка, отправка), граф сети
с туманом войны/цветами/зумом, SIEM & live logs с фильтрами, Notes, Objectives,
переключатель «Ассистент-наставник» с подсказками из backend и подсветкой
утилиты, лобби/режимы (solo Red/Blue, Host, Join), экран итога матча. Только
реальные данные из Tauri; без моков скрытых целей/узлов. При отсутствии Tauri —
диагностический баннер, не падать.

