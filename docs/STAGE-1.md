# Этап 1 — отчёт о реализации

> **Исторический снимок.** Отчёт об этапе 1 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

**Статус:** завершён. Дата среза: 20.12.2026. Проект расположен в
`red-vs-blue/`. Существовавший в корне рабочий проект SSH//CLASH сохранён:
в ходе работ его шесть файлов были перемещены в Корзину; они обнаружены и
восстановлены в корень побайтно из Корзины (размеры и mtime совпадают с
исходными). Сборка `red-vs-blue/` от них не зависит.

## 1. Что требовалось и что сделано

| Пункт Этапа 1 | Реализация | Где |
|---|---|---|
| Полная структура директорий Tauri v2 | Cargo workspace `rvb-core` + `src-tauri`; Vite/React/TS/Tailwind/Zustand; capabilities, CSP, иконки, конфиг сборки | `Cargo.toml`, `src-tauri/`, `src/`, `package.json` |
| Модели узлов, портов, уязвимостей | `Node`, `Port`, `Vulnerability`, `VirtualFile`, `Process`, `Backdoor`, `NetworkLink`, `NetworkState` + валидация инвариантов | `crates/rvb-core/src/model/network.rs` |
| Модели логов | `LogEntry`, `LogDraft`, `LogId`, `LogLevel`, `LogChannel`, `LogVisibility` (`Siem` / `Forensic` / `RedConsole`) | `model/log.rs` |
| Состояние игрока | `PlayerState`, `PlayerResources`, `ResourceDemand`, `KnowledgeBase`, `Team` | `model/player.rs` |
| Контракты / цели | `Objective`, `ObjectiveKind` (4 типизированных условия), `ObjectiveStatus`, `ObjectiveBoard` (1 main + 2 diversions) | `model/objective.rs` |
| Игровое состояние | `GameState`, `GameMode`, `AiDifficulty`, `MatchPhase`, `MatchClock`, `IntegrityState`, `GameJob`, `MatchResult`, `FirewallState`, `FirewallRule`, `SlaPenalty`, `DefensePolicy` | `model/state.rs`, `model/firewall.rs` |
| JSON-сценарий | «Iron Harbor»: 7 узлов, 7 связей, 13 минут, 21 открытый порт, 7 CVE, 1 main + 2 ложные цели | `scenarios/iron-harbor.json`, `model/scenario.rs` |
| Парсер + валидатор `nmap` | Токенизатор → `NmapCommand`; флаги `-sS/-sT`, `-sV`, `-p` (списки/диапазоны/`-p-`), `-T1..-T4`, `--script=vuln`; цели IPv4/hostname; туман войны | `command/lexer.rs`, `command/nmap.rs`, `command/plan.rs` |
| Парсер + валидатор `iptables` | `-A INPUT`, `-s IP/CIDR`, `-p`, `--dport`, `-j DROP|REJECT`, `--node`; нормализация, SLA-прогноз | `command/iptables.rs`, `command/plan.rs` |
| Время, CPU/RAM/канал, шум, логи | Детерминированные формулы, `duration_secs`, `ResourceDemand`, `NoiseForecast`, `LogDraft`, `EffectIntent`, `SlaPenalty` | `command/nmap.rs`, `command/plan.rs`; формулы — `docs/COMMAND_MODEL.md` |
| Безопасный backend-контур (сверх минимума) | `Arc<Mutex<GameState>>` в Tauri; наружу только `GameView`/`ExecutionPlan`/`CommandError`; Red/Blue-проекции; ошибка цели не раскрывает топологию | `src-tauri/src/state.rs`, `commands.rs`, `crates/rvb-core/src/view.rs` |
| Рабочий диагностический UI (сверх минимума) | HUD, карта-сводка, цели, консоль проверки команд, карточка плана/ошибки, переключение стороны/сложности | `src/` |

## 2. Модели: ключевые решения

* **Один источник истины.** `GameState` — полный документ матча; он никогда не
  уходит клиенту. `GameState::view_for(Team)` строит `GameView`.
* **Типизированные контракты.** Цели — не строки, а `ObjectiveKind`:
  `ExfiltrateFile`, `EscalatePrivilege` (главные) и `DisruptNode`,
  `BruteForceService` (ложные). Валидатор проверяет количество (1+2), тип,
  существование узла, файла и сервиса.
* **Целостность.** `integrity_weight` каждого узла — 1..100, сумма всех весов
  равна 100. `NodeStatus::Down`/`Restoring` исключают вес из
  `outage_integrity()`. Стартовое значение `IntegrityState` — 100/100.
* **SLA.** `DefensePolicy.trusted_networks` + `SlaPenalty` описывают простой
  бизнес-процессов; правила расчёта — в `COMMAND_MODEL.md`, §4.3.
* **Persistence / restore.** `Backdoor` хранится на узле; `RestoreProgress`
  содержит `clean_backdoors`. Семантика сохранения бэкдоров при восстановлении
  заложена в модель и будет исполняться движком Этапа 2.
* **Туман войны.** `KnowledgeBase` Red/Blue заполняется при создании матча:
  Red знает только `gateway` и не знает портов; Blue получает полную карту.
  `view_for` фильтрует узлы, порты, CVE, файлы и связи по этому знанию.
* **Логи.** `LogDraft` — прогноз до исполнения; `LogDraft::into_entry` ставит
  id/время и `revealed=false` для `Forensic`. `LogVisibility` разделяет
  SIEM-поток, перехват `tcpdump` и консоль Red.
* **Очередь и эффекты.** `GameJob` и `EffectIntent` уже описывают единицу
  отложенной работы и её результат; `plan_command` их только формирует и не
  мутирует состояние.

Подробная карта типов — [ARCHITECTURE.md](ARCHITECTURE.md#6-доменная-модель).

## 3. Парсер и планировщик: коротко

```rust
let scenario = ScenarioDefinition::builtin()?;
let mode = GameMode::Solo { human_team: Team::Red, ai_difficulty: AiDifficulty::Specialist };
let state = GameState::from_scenario(scenario, mode, "demo")?;

let plan = plan_command(&state, Team::Red, "nmap -sT -T4 -p 22,80,443 10.0.0.1")?;
assert_eq!(plan.noise.band, NoiseBand::Critical); // 96/100, instant_alert
assert_eq!(plan.duration_secs, 2);
assert_eq!(plan.resource_demand.cpu_percent, 48);
assert!(plan.logs.iter().any(|log| log.visibility == LogVisibility::Siem && log.level == LogLevel::Critical));

let err = plan_command(&state, Team::Red, "nmap -sS 10.0.1.10").unwrap_err();
assert_eq!(err.code, CommandErrorCode::TargetNotDiscovered); // не раскрывает, существует ли цель
```

Проверенный smoke-пример (`stage1_probe`) показывает:

| Команда | Шум | Время | CPU/RAM/канал | Логи / SLA |
|---|---:|---:|---|---|
| Red: `nmap -sS -T1 -p 22,443 10.0.0.1` | 4 · Stealth | 10 с | 6% / 66 MB / 32 kbps | 3 `Forensic` (`tcpdump`), SIEM не видит |
| Red: `nmap -sT -T4 -p 22,80,443 10.0.0.1` | 96 · Critical | 2 с | 48% / 67 MB / 40 kbps | Critical SIEM-алерт + 2 Info-лога по открытым TCP 22,443 |
| Red: `nmap -sS -T3 10.0.1.10` | — | — | — | `TargetNotDiscovered` |
| Blue: `iptables -A INPUT -s 203.0.113.42 --dport 443 -j DROP --node web-public` | 0 · Silent | 1 с | 4% / 24 MB / 8 kbps | Audit Info; SLA нет; канонизация добавит `-p tcp` |
| Blue: `iptables -A INPUT -s 0.0.0.0/0 --dport 443 -j DROP --node web-public` | 0 · Silent | 1 с | 4% / 24 MB / 8 kbps | Audit Info + SLA Warning; Moderate, −3%/мин |
| Blue: `iptables -A INPUT -s 0.0.0.0/0 -j DROP --node db-internal` | 0 · Silent | 1 с | 4% / 24 MB / 8 kbps | Audit Info + SLA Critical; Severe, −6%/мин |

Все формулы, пороги, таблицы шума/времени/ресурсов и SLA — в
[COMMAND_MODEL.md](COMMAND_MODEL.md).

## 4. Безопасность и границы

* Парсер не вызывает shell и не запускает ОС-команды; `; | & ` $ < >` вне
  кавычек запрещены. Это модель, а не инструмент пентеста.
* Роль проверяется на бэкенде (`ToolId::team()`); Red не может планировать
  `iptables`, Blue — `nmap`, даже если обойдёт UI.
* Blue-JSON не содержит `red_main` и `red_diversions`; Red-JSON не содержит
  скрытых узлов/портов/целей Blue, `integrity`, `defense`, firewall и чужих
  логов. Оракул существования цели закрыт одинаковым `TargetNotDiscovered`.
* `preview_command` — чистая функция: не меняет `GameState`, не создаёт
  `GameJob`, не пишет логи и не расходует ресурсы. Это проверено тестом.
* В Этапе 1 Tauri-команда `get_game_view(team)` принимает сторону параметром,
  потому что это локальный диагностический стенд. Для мультиплеера Этапа 2
  сторона будет привязана к WebSocket-сессии; см. оговорку в
  [ARCHITECTURE.md](ARCHITECTURE.md#9-безопасность-и-угрозы-кратко).
* В Этапе 1 нет аутентификации, сетевого кода, реальных команд ОС и хранения
  пользовательских секретов.

## 5. Проверка

### 5.1. Backend-ядро

```powershell
cargo test -p rvb-core
```

Результат: **93 passed, 0 failed, 0 ignored** в пяти интеграционных наборах
(+ 0 unit/doc). Тесты используют только публичный API и не зависят от времени
или случайности. Полный `cargo test --workspace` добавляет 7 unit-тестов
Tauri-оболочки: **100 passed, 0 failed**.

| Набор | Тестов | Что фиксирует |
|---|---:|---|
| `scenario_validation.rs` | 20 | валидный Iron Harbor + ~15 отклонённых мутаций инвариантов |
| `state_and_views.rs` | 11 | стартовое состояние, Red/Blue-проекции, отсутствие утечек, `remaining_secs`, round-trip |
| `tokenizer_and_nmap_syntax.rs` | 19 | кавычки/операторы/лимиты, дефолты, флаги, порты, канонизация, ошибки |
| `nmap_planner.rs` | 16 | роль, туман войны, пороги 35/60, время/ресурсы, SIEM vs Forensic, отсутствие мутаций |
| `iptables_and_policy.rs` | 27 | синтаксис/канонизация, SLA-матрица, default gateway, статусы узлов, JSON-контракт |

```powershell
cargo clippy -p rvb-core --all-targets -- -D warnings   # чисто
cargo fmt -p rvb-core -- --check                         # чисто
cargo run -p rvb-core --example stage1_probe             # smoke, см. таблицу выше
```

Покрыты, в частности: все 20 стабильных кодов `CommandErrorCode`; отсутствие
ключей скрытых целей в Blue-JSON; равенство ошибок для несуществующей и
неразведанной цели; рост шума/времени; `-p-`; `-sS`/`-sT`; `-T4` → Critical при
любом типе скана; только TCP/open порты в per-port логах; SLA `None/Low 1/
Moderate 3/Severe 6`; несовпадение протокола; Lobby/Finished; неизменность
`GameState` после preview; JSON round-trip всех планов и ошибок.

### 5.2. Desktop-оболочка и UI

| Проверка | Результат |
|---|---|
| `cargo test --workspace` | **100 passed, 0 failed** (93 `rvb-core` + 7 `rvb-desktop`) |
| `cargo clippy --workspace --all-targets -- -D warnings` | exit 0, 0 предупреждений |
| `cargo fmt --all -- --check` | чисто |
| `npm run build` (`tsc -b && vite build`) | exit 0; 50 модулей; JS 292.57 kB, CSS 30.98 kB |
| `npm run tauri build --debug --no-bundle` | exit 0; embedded exe 14 218 752 B |
| `npm run demo -- -Rebuild` | сборка + ASCII-launcher; окно `RED//BLUE — Диагностический стол` открылось |
| `cargo test -p rvb-desktop` | 7 passed: проекции, reset Red↔Blue и сложности, неизменность состояния после preview, SLA-прогноз, каталог примеров |

**Интерактивный smoke на embedded debug-сборке** выполнялся через WebView2
remote debugging (CDP) с реальными Tauri IPC-вызовами. CUA-доступ к окну в этой
сессии не был выдан (`APP_ACCESS_TIMED_OUT`), поэтому CDP использован как
не-UI-альтернатива для проверки собственного debug-билда; скриншоты сняты
страницей приложения (1440×900 CSS px, DPR 1.5).

Подтверждено в UI и через реальный IPC:

* **Старт Red:** `IPC ONLINE`, 1 узел `gateway` / `gw-edge` 10.0.0.1, портов 0,
  «ТУМАН ВОЙНЫ», 1 главная цель + 2 отвлекающих, `blue_directive` и integrity
  отсутствуют, таймер `13:00` из `remaining_secs=780`, режим
  `solo/red/specialist`, CPU 0%, RAM 0/4096, канал 0/100000.
* **Чип «Тихий SYN-скан»** только заполняет textarea и не отправляет команду.
  Enter → `ExecutionPlan`: `nmap -sS -p 22,443 -T1 10.0.0.1` (флаги
  нормализованы), `10 с`, шум `04` / `stealth · СКРЫТНО`, 3 `FORENSIC`-записи,
  эффект сканирования портов, SLA отсутствует. Свежий `get_game_view` до/после
  совпал; `jobs=0`, `logs=0` — preview ничего не исполняет.
* **Ошибка:** чип «Неразведанная цель» → `target_not_discovered`, `argument:
  10.0.1.10`, подсказка, план сброшен, состояние не изменилось.
* **Переключение на Blue** (кнопка в UI): новый `match_id`, 7 узлов, 22 порта
  (21 open), `ЦЕЛОСТНОСТЬ 100%`, директива SOC, 3 доверенные сети; Red-контракт
  отсутствует. После примера «Wildcard 10.20.0.0/16» → `ExecutionPlan`:
  `iptables ... -p tcp --dport 443 -j DROP --node web-public`, `1 с`, CPU 4% /
  RAM 24 МБ / 8 кбит/с, `SILENT`, **SLA Moderate −3 целостности/мин**, 2
  `SIEM`-лога (`iptables` Info + `sla-monitor` Warning), integrity осталась 100%.
* **Сложность APT** → reset, Blue сохраняется, `AI: APT`. Прямой вызов
  `window.__TAURI_INTERNALS__.invoke('preview_command', …)` с чужой утилитой
  вернул объект `{ argument, code: "tool_forbidden_for_team", hint, message }` —
  подтверждён реальный wire-формат `CommandError` (не `Error`); `toCommandError`
  в UI его распознаёт.

Скриншоты (реальные, не макеты): [stage1-red.png](screenshots/stage1-red.png),
[stage1-blue.png](screenshots/stage1-blue.png),
[stage1-error.png](screenshots/stage1-error.png).

**Особенность запуска в этой папке.** Путь к проекту содержит кириллицу
(`…\Мои проги\…`). На этой машине WebView2 не создаёт webview для embedded
exe, лежащего по такому пути: `Failed to setup app: ... HRESULT 0x800700AA`
(«The requested resource is in use»); тот же exe, скопированный в ASCII-путь,
запускается штатно (проверено с чистым профилем и без remote debugging).
Поэтому добавлен `scripts/run-demo.ps1` / `npm run demo`: он собирает embedded
debug-сборку при необходимости, копирует exe в `%LOCALAPPDATA%\RvB\runtime`
(ASCII) и запускает. Проверены оба режима: `npm run demo` без сборки и
`npm run demo -- -Rebuild` (полная пересборка). Штатный `npm run tauri dev`
в этом каталоге не является рабочим путём из-за того же ограничения WebView2;
на ASCII-пути он должен работать штатно, но в этом сеансе отдельно не
проверялся.

## 6. Ограничения Этапа 1

* нет исполняющего тика, планировщика ресурсов и применения `EffectIntent`;
* нет остальных парсеров (`hydra`, `sqlmap`, `exploit`, `ssh`, `tcpdump`,
  `restore`, …) — их идентификаторы есть в `ToolId`, но `parse_command` честно
  возвращает `UnsupportedTool`;
* нет WebSocket-сервера/клиента, ИИ-бота, лобби и host-authority;
* UI — диагностический workbench Этапа 1, а не полный рабочий стол: нет
  Window Manager, вкладок `xterm.js`, Конструктора команд и наставника;
* SLA-прогноз не списывает целостность автоматически (это работа тика Этапа 2);
  `ResourceDemand` не вычитается из пула до появления планировщика;
* `GameJob`, `FirewallState::install`, `LogDraft::into_entry`, restore/backdoor
  поля и типы целей — готовые точки расширения, а не работающий движок.

## 7. Следующие шаги

### Этап 2 (по запросу)

1. **Движок/тик:** ресурсный планировщик (резервы, очередь, замедление),
   применение планов, `GameJob` → `LogEntry`/эффекты, SLA-дренаж, restore и
   бэкдоры, проверка победы.
2. **Сеть:** `tokio-tungstenite`, лобби с кодом комнаты, Host/Client,
   авторизация стороны в сессии, синхронизация снимков; клиентские сообщения —
   только строки команд.
3. **ИИ:** FSM/BT для Red и Blue, три сложности; бот использует те же
   `view_for`/`plan_command`.
4. **Остальные утилиты:** расширение парсеров и эффектов в `rvb-core`.

### Этап 3 (по запросу)

Window Manager, вкладки `xterm.js` с историей и Tab-автодополнением, гибридный
Конструктор команд, интерактивный граф сети, SIEM/live logs, Packet Sniffer,
Notes, ассистент-наставник.
