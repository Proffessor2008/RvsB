# Архитектура Red vs Blue

> Документ описывает итоговую архитектуру после Этапов 1–3. Разделы 1–8 —
> доменная модель, границы раскрытия и IPC-фундамент; раздел 9 — безопасность
> после подключения сети и ИИ; раздел 10 — runtime, транспорт и рабочий стол.
> Исторический срез первого этапа — [STAGE-1.md](STAGE-1.md).

## 1. Что решаем

Red vs Blue — десктопная тактическая игра в реальном времени, где Red Team
атакует, а Blue Team защищает небольшую корпоративную сеть. Матч длится
10–15 минут. Игра асимметрична: Red получает одну скрытую главную цель и две
ложные, Blue — полную карту, целостность инфраструктуры и SLA-ограничения.

Ключевое архитектурное требование: **истина о матче живёт только в Rust**.
Frontend — тонкий клиент: он отправляет строку команды и сторону, получает уже
проверенный, отредактированный по правам снимок состояния и план выполнения.
Никакой парсинг, таймеры, проверка целей, расчёт шума или SLA не дублируются
в TypeScript.

Этап 1 закладывает фундамент:

1. полную структуру Tauri v2-проекта (безопасный минимум уже запускается);
2. строго типизированную доменную модель (`Node`, `Port`, `Vulnerability`,
   логи, игроки, контракты, `GameState`) и JSON-сценарий;
3. токенизатор, парсеры и валидаторы `nmap`/`iptables` с детерминированным
   прогнозом времени, ресурсов, шума, логов и SLA;
4. команды Tauri и фильтрацию состояния по сторонам (туман войны / секретная
   цель), чтобы заложить безопасный IPC с первого дня.

Сетевой слой, ИИ, исполняющий планировщик и полноценный рабочий стол — Этапы 2–3
(см. раздел 10).

## 2. Слои и направление зависимостей

```
┌────────────────────────────────────────────────────────────────────┐
│  WebView: React + TypeScript + Tailwind + Zustand                   │
│  src/  — только отображение и вызовы IPC; никакой игровой логики    │
└───────────────────────────────┬────────────────────────────────────┘
                                │ invoke (JSON): team, line, difficulty
                                ▼  get_game_view / reset_game / preview_command
                                   get_command_catalog
┌────────────────────────────────────────────────────────────────────┐
│  Tauri v2 shell: src-tauri/                                        │
│  SharedGame { game: Arc<Mutex<GameState>>, match_sequence }         │
│  IPC-команды: тонкая сериализация, ошибки → JSON, блокировка мьютекса│
└───────────────────────────────┬────────────────────────────────────┘
                                │ прямые вызовы Rust-функций
                                ▼
┌────────────────────────────────────────────────────────────────────┐
│  rvb-core (pure Rust library, без Tauri и без сети)                │
│                                                                    │
│  model/    ScenarioDefinition → validate → GameState               │
│            NetworkState, Node, Port, Vulnerability, VirtualFile,   │
│            Process, Backdoor, PlayerState, ObjectiveBoard, ...     │
│                                                                    │
│  command/  lexer → ParsedCommand → plan_command → ExecutionPlan     │
│            nmap.rs, iptables.rs, plan.rs, error.rs                 │
│                                                                    │
│  view.rs   GameState::view_for(Team) → GameView (redaction boundary)│
└────────────────────────────────────────────────────────────────────┘
```

Зависимости направлены только вниз. `rvb-core` не знает о Tauri, WebSocket,
файловой системе или UI; его можно тестировать как обычную библиотеку и
переиспользовать в headless-сервере Этапа 2. Tauri-оболочка не содержит правил
игры — только удержание `Arc<Mutex<GameState>>` и преобразование типов.

## 3. Структура репозитория

```
red-vs-blue/
├── Cargo.toml                     workspace: rvb-core + rvb-live + rvb-net + src-tauri
├── Cargo.lock
├── package.json                   Vite/React/Tailwind/Zustand/xterm deps
├── index.html
├── vite.config.ts  tsconfig*.json  tailwind.config.ts  postcss.config.js
├── scenarios/
│   ├── iron-harbor.json           встроенный сценарий: 7 узлов, 7 связей
│   └── campaign/                  все 12 JSON: CampaignMeta, required_tools, briefing, background_traffic
├── crates/rvb-core/
│   ├── Cargo.toml
│   ├── examples/stage1_probe.rs   воспроизводимый smoke-прогон
│   ├── tests/                     интеграционные тесты (QA-набор)
│   └── src/
│       ├── lib.rs                 публичные реэкспорты
│       ├── view.rs                GameView, NodeView, ObjectiveView, view_for
│       ├── model/
│       │   ├── id.rs              NodeId, ObjectiveId
│       │   ├── tool.rs            ToolId (23 утилиты, владелец-сторона)
│       │   ├── network.rs         Ipv4Net, Node, Port, Vulnerability,
│       │   │                      VirtualFile, Process, Backdoor, links
│       │   ├── player.rs          Team, ResourceDemand, PlayerResources,
│       │   │                      KnowledgeBase, PlayerState (access/pivots/
│       │   │                      known_attackers)
│       │   ├── campaign.rs        CampaignBranch/Meta/State, catalog, validation
│       │   ├── objective.rs       ObjectiveKind (вкл. ReconTargets), ObjectiveBoard
│       │   ├── log.rs             LogEntry, LogDraft, LogVisibility
│       │   ├── firewall.rs        FirewallRuleSpec, FirewallRule, state, SLA
│       │   ├── state.rs           GameMode, MatchClock, IntegrityState,
│       │   │                      GameJob, MatchResult, GameState
│       │   └── scenario.rs        ScenarioDefinition + инварианты + загрузка
│       └── command/
│           ├── lexer.rs           безопасная токенизация, лимиты
│           ├── error.rs           CommandErrorCode, CommandError
│           ├── nmap.rs            NmapCommand, NmapTiming, PortSelection
│           ├── iptables.rs        IptablesCommand + ufw-алиас
│           ├── ops.rs             common cost/noise helpers + ops/red.rs,
│           │                      ops/blue.rs: AST/парсеры всех 23 утилит
│           ├── plan.rs            NoiseForecast, EffectIntent, ExecutionPlan,
│           │                      plan_command для всех утилит, SLA, логи
│           └── mod.rs             parse_command + ParsedCommand (все утилиты)
├── crates/rvb-live/               Stage 2 runtime (без Tauri/сети)
│   ├── src/engine.rs              MatchEngine, очередь, эффекты, SLA, победы
│   ├── src/ai.rs                  RedAi, BlueAi (только &GameView)
│   └── tests/                     engine_core, red/blue_effects, ai, campaign, background (96 тестов)
├── crates/rvb-net/                Stage 2 WebSocket (tokio-tungstenite)
│   ├── src/{host,client,protocol,error}.rs
│   ├── tests/                     25 loopback-тестов
│   └── README.md                  API, протокол, Tauri integration
├── src/                           React-клиент
│   ├── main.tsx  App.tsx  index.css  vite-env.d.ts
│   ├── lib/      ipc.ts, types.ts, labels.ts, layout.ts, builderSpecs.ts,
│   │             completion.ts
│   ├── store/    gameStore.ts (Zustand)
│   └── components/ WindowManager, TopBar, Taskbar, TerminalWindow,
│                   CommandBuilder, NetworkGraph, SiemLogsWindow,
│                   OperationsWindow, ObjectivesWindow, NotesWindow,
│                   TutorialAssistant, LobbyModal, ResultOverlay, Icons
├── src-tauri/
│   ├── Cargo.toml  build.rs  tauri.conf.json  app-icon.png
│   ├── capabilities/default.json
│   ├── icons/…                   32/128/128@2x/ico/icns + tauri icon set
│   └── src/       main.rs, lib.rs, session.rs, commands.rs, hints.rs, catalog.rs
├── scripts/run-demo.ps1          ASCII-безопасный запуск embedded debug-сборки
├── scripts/smoke-network.mjs      реальный два-оконный HOST/JOIN E2E-смоук (24 проверки)
└── docs/
    ├── ARCHITECTURE.md
    ├── COMMAND_MODEL.md
    ├── STAGE-1.md  STAGE-2.md  STAGE-3.md  STAGE-4.md  STAGE-5.md  STAGE-6.md  STAGE-7.md  STAGE-8.md  STAGE-9.md  STAGE-10.md  STAGE-11.md  STAGE-12.md  STAGE-13.md  STAGE-14.md  STAGE-15.md  STAGE-16.md  STAGE-17.md  STAGE-18.md  STAGE-19.md  STAGE-20.md  STAGE-21.md  STAGE-22.md  STAGE-23.md  STAGE-24.md
    ├── CAMPAIGN.md              сюжетная библия, 12 миссий + бонус «Личность» (3), покрытие 23 утилит, фон, мануалы
    ├── STAGE-2-CONTRACT.md      внутренний контракт Этапа 2
    └── screenshots/              stage1-*, stage3-*, stage5-campaign-*, stage6-b1-ambient-siem.png
```

## 4. Владение состоянием и многопоточность

* **Источник истины после Этапа 2:** `rvb_live::MatchEngine` владеет `GameState`,
  runtime-планами задач, SLA-остатком, honeypot-списком и ботами. В solo Tauri
  держит `Arc<Mutex<MatchEngine>>` и тикает его в фоновом потоке; в host-режиме
  `HostSession` владеет движком в своём фоновом потоке; в client-режиме движка
  нет — только последний `GameView`, полученный по WebSocket. `GameState` не
  пересекает границу IPC.
* **Сессия Tauri:** `AppState { session: Mutex<CurrentSession>, match_sequence }`,
  где `CurrentSession = Idle | Solo | Host | Client`. IPC-команды захватывают
  сессию и коротко блокируют движок/сессию; блокировки не удерживаются через
  `.await`. Команда для чужой стороны отклоняется до вызова движка.
* **Время:** реальное время подаёт фоновый тик (solo — 100 мс sleep + `advance`
  по фактическому elapsed; host — 200 мс). Внутри `MatchEngine` шаг 100 мс,
  `MatchClock.elapsed_ms` — единственное игровое время, остаток тика копится.
  `duration_secs` сценария ограничен 600..=900.
* **Сброс/выход:** `start_solo/host_game/join_game` заменяют активную сессию,
  останавливая прежний поток/сокет; `leave_game` возвращает `Idle`. Старые
  владельцы `Arc` не могут писать в новую сессию.
* **Детерминизм:** парсеры/планировщик и движок используют целочисленные формулы
  и независимы от системного времени; одинаковые `GameState` + команда дают
  одинаковый `ExecutionPlan`, а `advance` — детерминированный результат.
  `Intern/Intern` AI-vs-AI-прогон побайтно воспроизводим.

## 5. Граница раскрытия данных (view boundary)

`GameState` содержит всю правду: истинную топологию, скрытые цели, знания
обеих сторон, firewall, исходные IP. **Он никогда не сериализуется клиенту.**
Наружу уходит только `GameView`, построенный `GameState::view_for(team)`.

### Red Team

* Только узлы из `red.knowledge.known_nodes` (в старте — один `gateway`).
* У известных узлов — только порты из `known_ports`, CVE из
  `known_vulnerabilities`, файлы из `known_files`.
* Скрыты: `integrity`, `defense` (SLA-политика), `firewall_rules`, процессы,
  бэкдоры, restore-статус, вес/критичность/health/status/OS узла. Это поля
  `Option`, отсутствующие в JSON Red-проекции.
* Связи — только между известными узлами.
* Цели: `red_main` + `red_diversions`; `blue_directive` отсутствует.
* Логи: только `RedConsole` (вывод собственной консоли).
* Задания: только задания Red.
* `player` — состояние Red; знание Blue не отправляется.

### Blue Team

* Полная карта: все 7 узлов, все порты/сервисы/CVE/файлы/процессы, веса,
  статусы, restore.
* `integrity`, `defense.trusted_networks`, `firewall_rules`.
* Только `blue_directive`; поля `red_main` и `red_diversions` **отсутствуют**
  в JSON. Это главная проверка на утечку скрытого контракта.
* Логи: `Siem` + раскрытые (`revealed=true`) `Forensic`. Нераскрытые записи
  `tcpdump` не попадают в проекцию. `RedConsole` не попадает.
* Задания: только задания Blue.

### Прочие барьеры

* **Оракул ошибок целей:** для Red несуществующая цель и существующая, но
  неизвестная, дают одинаковый `TargetNotDiscovered`; код `TargetNotFound` в
  этом пути не используется. Так перебором целей нельзя выяснить топологию.
* **Права на утилиты:** `ToolId::team()` — единственный источник прав. Даже
  если клиент пришлёт чужую команду в обход UI, `plan_parsed` вернёт
  `ToolForbiddenForTeam`. Red не может планировать `iptables`, Blue — `nmap`.
* **Отсутствие исполнения ОС:** парсер не запускает shell; операторы оболочки
  отклоняются; данные не попадают в командную строку ОС. Это симулятор, а не
  инструмент реального пентеста.
* **Tauri capabilities:** окно получает только `core:default`; плагины с
  доступом к файлам/шеллу не подключены. Кастомные команды — узкий белый список
  из трёх read/preview/reset операций.
* **Никаких секретов в статическом фронтенде:** TS не хардкодит узлы, IP, цели
  или флаги сценария; примеры команд — только подсказки для ввода.

## 6. Доменная модель

### 6.1. Сеть

| Тип | Назначение / ключевые поля |
|---|---|
| `NodeId` | newtype-строка (slug), отделён от `ObjectiveId` |
| `Node` | `id, hostname, ip, role, zone, criticality, integrity_weight, os, health, status, ports, vulnerabilities, files, processes, backdoors, restore` |
| `NodeRole` | `Gateway, WebServer, MailServer, Database, BackupVault, DomainController, AdminWorkstation` |
| `Zone` | `Edge, Dmz, Internal`; валидатор следит за совместимостью роли и зоны |
| `NodeStatus` | `Online, Compromised, Down, Restoring, Isolated` |
| `Node.integrity_weight` | 1..100; сумма по сценарию = 100. `Down`/`Restoring` вычитают вес из целостности |
| `Port` | `number, protocol (tcp/udp), state (open/closed/filtered), service, version, business_critical` |
| `Vulnerability` | `cve, title, port, service, severity, cvss, patched, exploit_seconds, patch_seconds, required_access` |
| `VirtualFile` | `path, owner, size_bytes, sensitivity (public/internal/confidential/restricted), sha256, exfiltrated` |
| `Process` | `pid, name, owner, command, cpu_percent, kind (system/service/reverse_shell/brute_force/fork_bomb/persistence)` |
| `Backdoor` | `id, kind (reverse_shell/authorized_key/cron_job/web_shell/local_account), installed_at_ms, privilege` — переживает restore без очистки |
| `RestoreProgress` | `started_at_ms, completes_at_ms, clean_backdoors` |
| `NetworkLink` | `from, to, requires_pivot`; связи неориентированные для достижимости, граф проверяется на связность из Gateway |
| `NetworkState` | `nodes: Vec<Node>`, `links: Vec<NetworkLink>` + поиск по id/IP/hostname, соседи, суммарный вес, `outage_integrity()` |

Валидатор сценария проверяет: 5–7 узлов, ровно один Gateway, уникальность
id/IP/hostname/PID/CVE/путей, допустимые IPv4 (без loopback/multicast/broadcast),
сумму весов 100, связность графа, корректность портов и привязку уязвимостей к
открытым сервисам, бизнес-критичные порты только `open`, целостность
`restore`/`status`, наличие файлов/процессов, валидность путей и SHA-256.

### 6.2. Игроки, ресурсы, знания

* `Team { Red, Blue }`.
* `ResourceDemand { cpu_percent, ram_mb, bandwidth_kbps }` — резерв одной задачи.
* `PlayerResources { cpu_load_pct, ram_used_mb/ram_total_mb, bandwidth_used_kbps/bandwidth_total_kbps }` — шкалы HUD. В старте: 0% CPU, 0/4096 MB, 0/100 000 kbps.
* `KnowledgeBase { known_nodes, known_ports, known_vulnerabilities, known_files }`
  — разведданные Red; у Blue заполнено полностью. `view_for` фильтрует по ним.
* `PlayerState { team, display_name, resources, knowledge, score }`.

### 6.3. Контракты и исход

* `ObjectiveBoard { red_main: Objective, red_diversions: Vec<Objective>, blue_directive: String }`.
  Валидатор требует ровно 1 главную и 2 ложные цели, уникальные id, `Active`
  на старте, существующие цели и файлы/сервисы.
* `ObjectiveKind` — типизированные условия, а не текст:
  * главные: `ExfiltrateFile { node, path }`, `EscalatePrivilege { node }`;
  * ложные: `DisruptNode { node }`, `BruteForceService { node, service }`.
  Движок Этапа 2 сможет вычислять их без парсинга UI-текста.
* `MatchClock`, `IntegrityState`, `MatchPhase { Lobby, Running, Finished }`,
  `VictoryReason`, `MatchResult { winner, reason, finished_at_ms }`.
* `GameMode { Solo { human_team, ai_difficulty }, Multiplayer { host_team } }`,
  `AiDifficulty { Intern, Specialist, Apt }`.

### 6.4. Логи, firewall, задания

* `LogEntry { id, at_ms, node_id, channel, level, visibility, source, message, revealed }`.
  `LogVisibility`: `Siem` (виден Blue сразу), `Forensic` (только после tcpdump),
  `RedConsole` (только Red). `LogDraft` — прогноз до исполнения (без id/времени).
* `FirewallRuleSpec { node_id, chain, source, protocol, destination_port, action }`;
  `FirewallRule { id, #[flatten] spec, installed_at_ms }`;
  `FirewallState { rules, next_rule_id }` + `install`.
* `DefensePolicy { trusted_networks }`, `SlaPenalty { severity, integrity_drain_per_minute, reason }`.
* `GameJob { id, team, tool, canonical_command, targets, started_at_ms, completes_at_ms, status, resource_demand, noise_score }`
  — заготовка очереди Этапа 2 (этап 1 не создаёт задания).
* `EffectIntent`: `ScanPorts { targets, ports, service_detection, vulnerability_script }`
  и `InstallFirewallRule { rule }` — типизированный контракт «что должен
  применить движок», без побочных эффектов в планировщике.

## 7. Сценарий Iron Harbor

`scenarios/iron-harbor.json` встраивается в `rvb-core` через `include_str!`;
`ScenarioDefinition::builtin()` парсит и валидирует его. Сценарий можно
заменить своим JSON, передав его в `ScenarioDefinition::from_json` — те же
инварианты обязательны.

* **Матч:** 780 секунд (13 минут), 7 узлов, 7 связей, сумма весов 100.
* **Сеть:**
  * Edge: `gateway` / `gw-edge` — 10.0.0.1, вес 20.
  * DMZ: `web-public` — 10.0.1.10, вес 15; `mail-relay` — 10.0.1.11, вес 10.
  * Internal: `jump-01` — 192.168.1.20, вес 5; `db-internal` — 192.168.1.50,
    вес 25; `backup-vault` — 192.168.1.60, вес 10; `dc-01` — 192.168.1.70,
    вес 15.
* **Связи:** gateway↔web-public, gateway↔mail-relay (без pivot);
  web-public↔jump-01 и jump-01↔{db-internal, backup-vault, dc-01} с
  `requires_pivot=true`; db-internal↔backup-vault внутри LAN.
* **Старт Red:** известен только `gateway`; порты не разведаны. Старт Blue:
  вся карта (22 порта: 21 open, один TCP filtered; из них один UDP-порт).
* **Red main:** эксфильтрировать `/srv/postgres/dumps/clients_dump.sql` с
  `db-internal`. **Ложные:** обрушить `web-public`; брутфорс `smtp` на
  `mail-relay`. **Blue:** удержать целостность >0% и не дать выполнить главную
  цель; слепые блокировки бьют по SLA.
* **Уязвимости:** OpenSSH regreSSHion, HTTP/2 Rapid Reset, NGINX resolver,
  Postfix SMTP smuggling, PostgreSQL, Samba vfs_fruit — привязаны к открытым
  сервисам с временем эксплуатации/патча.
* **Trusted networks:** 10.20.0.0/16, 10.30.0.0/24, 198.51.100.0/24. IP Red —
  203.0.113.42 (документационный диапазон, вне доверенных сетей).

Подробности правил и SLA — в [COMMAND_MODEL.md](COMMAND_MODEL.md).

## 8. IPC и ошибки

Четыре команды Tauri:

| Команда | Аргументы | Результат | Мутация |
|---|---|---|---|
| `get_game_view` | `team: Team` | `GameView` | нет |
| `preview_command` | `team: Team, line: String` | `Ok(ExecutionPlan)` / `Err(CommandError)` | нет |
| `reset_game` | `team: Team, difficulty: AiDifficulty` | `GameView` | заменяет матч на свежий Solo-матч |
| `get_command_catalog` | — | `CommandCatalog` (read-only примеры для консоли) | нет |

`team` в JSON — `"red"`/`"blue"`; `difficulty` — `"intern"`,
`"specialist"`, `"apt"`. `preview_command` — единственный путь к парсеру;
клиент не может прислать AST или изменить `GameState` напрямую.

`GameView.remaining_secs` — авторитетное оставшееся время, вычисленное Rust
при создании снимка (`MatchClock::remaining_secs()`); `clock` содержит исходные
`duration_secs`/`elapsed_ms`. Frontend только форматирует число и не реализует
собственный таймер или формулу остатка.

`CommandError` сериализуется в `{ code, message, argument?, hint? }`
(см. таблицу кодов в COMMAND_MODEL.md). `ExecutionPlan` содержит:

```json
{
  "actor": "red",
  "tool": "nmap",
  "canonical_command": "nmap -sS -p 22,443 -T1 10.0.0.1",
  "target_nodes": ["gateway"],
  "duration_secs": 10,
  "resource_demand": { "cpu_percent": 6, "ram_mb": 66, "bandwidth_kbps": 32 },
  "noise": { "score": 4, "band": "stealth", "siem_visible": false, "instant_alert": false },
  "logs": [ { "node_id": "gateway", "channel": "packet_capture", "level": "info", "visibility": "forensic", "source": "tcpdump", "message": "…" } ],
  "effects": [ { "type": "scan_ports", "targets": ["gateway"], "ports": [22, 443], "service_detection": false, "vulnerability_script": false } ],
  "sla_penalty": null
}
```

Поля `#[serde(flatten)]` у firewall-правила превращают его в плоский JSON
`{ id, node_id, chain, source, protocol, destination_port, action, installed_at_ms }`.

## 9. Безопасность и угрозы (кратко)

| Угроза | Мера (после Этапов 1–3) |
|---|---|
| Клиент подделывает состояние/результат | Клиент не может писать `GameState`; только строка → серверный парсер/план |
| Клиент вызывает чужую утилиту | `ToolId::team()` + проверка в `plan_parsed`; UI-фильтр не является защитой |
| Blue узнаёт скрытую цель | `view_for(Blue)` не содержит `red_main`/`red_diversions`; тесты на JSON |
| Red узнаёт сеть до разведки | `view_for(Red)` фильтрует узлы/порты/CVE/файлы по `KnowledgeBase`; ошибки не раскрывают существование |
| Инъекция команд ОС | Нет запуска shell; операторы вне кавычек запрещены; AST типизирован |
| Утечка через `GameState` | Tauri-команды сериализуют только `GameView`/`ExecutionPlan`/`CommandError` |
| DoS парсера | Лимиты 4096 символов, 256 токенов, 16 целей; порты ограничены `u16` |
| Утечка через нераскрытые forensic-логи | `view_for(Blue)` отбрасывает `Forensic` с `revealed=false` |
| Ошибки в формулах/инвариантах | Интеграционные тесты + валидатор сценария + детерминизм |
| Клиент запрашивает чужую проекцию по сети | `ClientSession` привязан к назначенной стороне; чужой `GameView` не отправляется; `team_mismatch` |
| Клиент подменяет сторону в команде | host проверяет `team` по привязке соединения до вызова движка; Tauri проверяет свою сторону сессии |
| Клиент шлёт произвольное состояние/план | по сети принимаются только строки `preview/submit`; план строит хост; состояние не принимается |
| Читер-хост в P2P | host authority — доверенная сторона; это LAN/P2P-режим без anti-cheat для самого хоста |
| Утечка через ИИ | `RedAi`/`BlueAi` получают только `&GameView` своей стороны и приватную память; `GameState` им недоступен |

**Актуальная авторизация в Tauri.** После Этапа 2 Tauri-команды больше не дают
произвольно выбирать сторону: `AppState` знает активную сессию. Solo отдаёт
`get_game_view`/`preview`/`submit` только human-стороне (AI-сторона — ошибка),
host Tauri — только стороне хоста, client — только назначенной стороне. Сервер
HostSession проверяет `team` каждого WS-запроса по привязке соединения; чужой
`GameView` не отправляется. Параметр `team` в IPC остаётся явным идентификатором
стороны для UI, но больше не является «пропуском» к чужой проекции.

Ограничения: это **учебный симулятор**, не средство реального пентеста; сеть
работает по `ws://` на localhost/LAN без TLS и аккаунтов; хост в P2P доверенный.
Локальный пользователь, управляющий собственным процессом, всё ещё может
отлаживать свой экземпляр; защита от него не является целью учебной игры.

## 10. Runtime, ИИ, сеть и рабочий стол (Этапы 2–3)

### `rvb-live::MatchEngine`

* Тик 100 мс. `advance(delta_ms)` дробит delta, копит остаток, в Lobby/Finished
  ничего не делает.
* `submit_command(team, line)` → `plan_command` → постановка в FIFO-очередь с
  учётом CPU/RAM/канала; активные задачи резервируют ресурсы, при завершении
  освобождают. Для каждой задачи в runtime хранится `ExecutionPlan`.
* Завершение: `EffectIntent` → результат-логи/состояние → `plan.logs` → пересчёт
  целостности/целей/победителя → старт очереди.
* SLA: `rate × ms` в милли-пунктах, 60 000 = 1 п.п.; `integrity =
  max(0, outage_integrity() − sla_damage)`.
* Restore 45 с начинается на старте задачи (Restoring, `Node.restore`, снятие
  pivot), финализируется на завершении; backdoors решают, вернётся ли доступ
  Red. `forfeit(winner)` завершает матч досрочно.
* Победы: main-цель Red → `MainObjectiveCompleted`; целостность 0 →
  `IntegrityDepleted`; таймер 0 → `Blue/TimeExpired`.

Подробный контракт и семантика эффектов — [STAGE-2.md](STAGE-2.md) и
[STAGE-2-CONTRACT.md](STAGE-2-CONTRACT.md).

### ИИ

`crates/rvb-live/src/ai.rs`: `RedAi`/`BlueAi` (FSM с очередью шагов, памятью и
кулдаунами), `poll(&GameView) -> Option<String>`. Движок передаёт результат
отправки обратно (`on_submitted`, `on_command_error`). Бот не импортирует
`GameState`. Сложности Intern/Specialist/Apt различаются темпом, шумом
инструментов, полнотой цепочки и реакцией Blue. **AI 2.0:** Red ведёт приватную
память наблюдений (`observe`) по своим RedConsole-логам — учится на DROP/honeypot,
после kill/clean-restore переходит на `--payload persistence`, а при старте
restore выжидает 40 с для re-pivot к финализации; Blue Intern — alert-driven
(тихие компромиссы без следов/backdoor игнорирует). Замеры, матрица победителей
и ограничения — в [STAGE-2.md](STAGE-2.md#поведение-ботов) и
[STAGE-4.md](STAGE-4.md).

### `rvb-net`

* `HostSession::start(host_team, state, bind_addr)` → listener на
  `127.0.0.1:0`, код комнаты, фоновый поток; `ClientSession::connect(url, code)`
  → welcome + первый snapshot. Оба фасада синхронные, `Send + Sync`, без утечки
  async-типов; внутри — tokio-рантайм, `tokio-tungstenite`.
* Сообщения JSON с `type`-тегом: hello/welcome/lobby_state/snapshot/
  preview_request/response, submit_request/response, ping/pong/goodbye/error.
  RPC коррелируются `request_id`; ошибки — `SessionError` с плоским
  `{code,message,argument?,hint?}`.
* Host authority: движок только на хосте; remote-клиент привязан к стороне,
  получает только свой `GameView`, может только preview/submit; при неверном коде
  место не занимается; один клиент; после disconnect место закрывается.
* Документация API/протокола — `crates/rvb-net/README.md`.

### Tauri-сессия

`src-tauri/src/session.rs`: `AppState` + `CurrentSession` (Idle/Solo/Host/Client),
`start_solo/host_game/join_game/leave_game`, `preview/submit`, `get_game_view`,
`get_tutorial_hint`; `IpcError {code,message,argument?,hint?}` объединяет
`CommandError`/`SessionError`. Solo тикает фоновый поток; host/client — фасады
`rvb-net`. `get_tutorial_hint` считает `TutorialHint` только по `GameView`
(см. `src-tauri/src/hints.rs`), не подставляет аргументы и не мутирует состояние.
Для кампании добавлены `get_campaign_catalog`, `start_campaign(scenario_id)` и
`SessionMode::Campaign`; `SoloRuntime` получает флаг campaign, а `hints.rs`
ведёт куратора по `view.campaign.required_tools/used_tools/recon_done`.

### Сюжетный режим (кампания, 12 миссий)

`ScenarioDefinition.campaign: Option<CampaignMeta>` задаёт ветку, номер/код
миссии, operation_title, curator, briefing/debrief, unlocked_tools,
required_tools, new_tools, initial_known_nodes, initial_access, initial_pivots и
opponent. initial_access/initial_pivots допустимы только для Red и проверяются
валидатором. `GameState.campaign` (`CampaignState`, flat в `GameView.campaign`)
добавляет used_tools и recon_done. Валидатор допускает пустой required_tools
только у финальных R6/B6 (new_tools тогда тоже пуст).

`GameState::is_tool_unlocked(team, tool)` ограничивает только оператора
кампании; AI-противник сохраняет полный арсенал. `plan_command` возвращает
`ToolNotUnlocked`; raw-программа ufw проверяется отдельно. `MatchEngine` ведёт
`requested_tools` (job → исходная программа), засчитывает first-use и
required_tools после завершения задач оператора, пишет сюжетные логи куратора.
`ObjectiveKind::ReconTargets` закрывается тихим nmap; `GainAccess` (R2/R3)
сверяется с реальным red.access; EscalatePrivilege/ExfiltrateFile используют
обычные эффекты. **Гейт победы Red:** main Completed не завершает матч, пока
required_tools не применены полностью (R1–R5); R6/B6 с пустым required — обычный
финальный экзамен. Обычный `iron-harbor.json` не имеет campaign — открыты все
23 утилиты, поведение не изменилось. Все 12 миссий + бонус «Личность» (3) и
23 утилиты (13 Red + 10 Blue) реализованы;
план, покрытие и ограничения — [CAMPAIGN.md](CAMPAIGN.md), отчёты —
[STAGE-5.md](STAGE-5.md) (Этап 1) и [STAGE-6.md](STAGE-6.md).

### Фоновая рутина и man-страницы

`ScenarioDefinition.background_traffic` (2 правила на сценарий, включая обычный
iron-harbor) + `GameState.background_traffic`; MatchEngine хранит
ambient_next_ms/ambient_seq и на тике детерминированно выбирает сообщение по
кругу. На событие пишутся два LogEntry с `ambient: true`: SIEM/Info для Blue и
RedConsole/Info для Red. Уровень только Info, без red_origin_ip, без алертов и
изменения состояния: Blue AI игнорирует (тесты: known_attackers/firewall пусты).
Валидатор: every_secs 20..=180, ≤8 правил, только channel system/auth/audit,
сообщения 12..=260 символов без origin IP. UI SIEM: бейдж ФОН, приглушение,
счётчик, кнопка «Скрыть фон/Показать фон»; RedConsole выводит те же ambient
Info-строки.

`src/lib/toolManual.ts` строит man-страницы из `BuilderSpec` (синтаксис,
описание, все поля/флаги, defaults, пример, статус в матче). Терминал
перехватывает `nmap help|man`, `man nmap`, `help nmap`, `--help`, `-h` до
submit_command: это локальная справка, не used_tools и не обход гейта; закрытая
утилита показывает страницу с пометкой. Неизвестное имя → «раздел не найден».


### Рабочий стол (Этап 3)

`src/` реализует Window Manager, три вкладки xterm.js (с курсорным
редактированием строки), Конструктор команд, интерактивный граф, SIEM/логи,
операции, цели, заметки, наставника, лобби и экран результата. Все данные — из
перечисленных Tauri-команд; при отсутствии Tauri показывается offline-баннер.
Сборка итерации 4: Terser + vendor-split (`vendor-xterm`, `vendor-react`,
`vendor-state`), `React.lazy` для стартующих закрытыми `Operations`,
`Objectives`, `Notes`. После Stage 24 eager JS —
929.2 КБ / 254.5 КБ gzip, CSS — 71.7 КБ / 14.7 КБ gzip (ленивые
Objectives/Operations/Notes грузятся по открытию). В лобби — вкладка
«КАМПАНИЯ»: 12 миссий + бонус «Личность» (3), брифинг, [NEW], `unlocked_tools`-фильтр Конструктора/
автодополнения, чек-лист шагов и финальный экзамен в ObjectivesWindow,
кампанейский ResultOverlay, localStorage `rvb.campaign.v1`; SIEM — ФОН-строки и
фильтр «Скрыть фон»; терминал — man-страницы утилит. Подробности, скриншоты и
ограничения — [STAGE-3.md](STAGE-3.md), [STAGE-4.md](STAGE-4.md),
[STAGE-5.md](STAGE-5.md), [STAGE-6.md](STAGE-6.md), [STAGE-7.md](STAGE-7.md),
[STAGE-8.md](STAGE-8.md), [STAGE-9.md](STAGE-9.md), [STAGE-10.md](STAGE-10.md), [STAGE-11.md](STAGE-11.md), [STAGE-12.md](STAGE-12.md), [STAGE-13.md](STAGE-13.md), [STAGE-14.md](STAGE-14.md), [STAGE-15.md](STAGE-15.md), [STAGE-16.md](STAGE-16.md), [STAGE-17.md](STAGE-17.md), [STAGE-18.md](STAGE-18.md), [STAGE-19.md](STAGE-19.md), [STAGE-20.md](STAGE-20.md), [STAGE-21.md](STAGE-21.md), [STAGE-22.md](STAGE-22.md), [STAGE-23.md](STAGE-23.md), [STAGE-24.md](STAGE-24.md).

`src/lib/builderDraft.ts` хранит черновики Конструктора (последняя утилита и
BuilderState по каждой утилите) в localStorage `rvb.builder.draft.v1` в области
match_id + сторона (до 8 последних областей); новый матч чистый, закрытие
модалки/окна и перезагрузка WebView восстанавливают утилиту и поля.
`SiemLogsWindow` по умолчанию показывает записи хронологически (старые сверху)
и автоматически прокручивает вниз к новым, пока курсор вне окна; наведение
курсора ставит follow на паузу, уход — возобновляет и прижимает к нижнему краю.
См. [STAGE-7.md](STAGE-7.md).

### Stage 8 — Post-Mortem, отмена задач и аварийный air-gap

* **Отчёт:** <code>rvb-core/src/model/report.rs</code> (<code>MatchReport</code>,
  <code>OperatorRating</code>, <code>RatingMetric</code>,
  <code>RevealedObjective</code>, <code>TimelineEvent</code>,
  <code>ReportTotals</code>) экспортируется через <code>rvb_core::*</code>.
  <code>GameView.report</code> заполняется только в <code>view_for</code> при
  <code>result.is_some()</code>; в сети отчёт едет в финальном Snapshot без
  отдельного RPC. <code>LogEntry.actor: Option&lt;Team&gt;</code> ставится в
  <code>MatchEngine::push_draft</code>, ambient/game — None.
  <code>GameState.integrity_history</code> наполняется в
  <code>recompute_integrity</code> при каждом изменении pct; отчёт нормализует
  концы и прореживает историю до 140 точек.
* **Рейтинг:** <code>rating_for</code> в report.rs — Red: 45% time-score + 55%
  noise (пик 60/avg 40, пороги 34/59/79), Blue: 75% SLA-loss + 25% survival;
  S≥90/A≥75/B≥60; поражение → C. UI (<code>PostMortem.tsx</code>) только рисует
  готовые grade/score/metrics, не пересчитывает.
* **Отмена:** <code>MatchEngine::cancel_job(team, JobId)</code> проверяет
  владельца/статус/StartRestore, Queued отменяет молча, Running — освобождает
  ресурсы, НЕ применяет эффекты, пишет SIEM Warning ≥35 или Forensic &lt;35 с
  actor Red; затем <code>start_queued_jobs</code>. <code>CancelOutcome</code>
  содержит освобождённые CPU/RAM/канал. Команда идёт через
  <code>commands::cancel_job</code> → <code>AppState::cancel_job</code>
  (Solo/Host/Client); в сети — CancelJobRequest/Response и
  HostSession/ClientSession::cancel_job. UI: кнопка в OperationsWindow,
  Ctrl+C в TerminalWindow при пустой строке (<code>cancelLatestActiveJob</code>).
* **Air-gap:** <code>MatchEngine::emergency_airgap(Team::Blue, &amp;NodeId)</code>
  отменяет все Queued/Running-задачи с узлом в targets, удаляет Red access/pivot,
  ставит NodeStatus::Isolated; Isolated добавлен в <code>causes_outage</code>
  (мгновенное падение integrity на вес узла) и исключён из
  <code>is_manageable</code>/<code>red_reachable_nodes</code>; атаки Red на узел
  дают NodeUnavailable (в т.ч. nmap). <code>plan_restore</code> и
  <code>begin_restore</code> принимают Isolated: 45 с → Restoring → Online;
  backdoor-семантика restore без изменений. RPC AirgapRequest/Response,
  HostSession/ClientSession::emergency_airgap, Tauri command + AppState;
  UI — блок «АВАРИЙНЫЙ AIR-GAP» в NetworkGraph с подтверждением и блок
  «Узел изолирован» с restore-подсказкой.
* Полный отчёт — [STAGE-8.md](STAGE-8.md).

### Stage 9 — Honey-Creds (canary-файл и ловушка входа)

* **Модель:** <code>VirtualFile.canary: Option&lt;CanaryFile&gt;</code>,
  <code>CanaryFile { login, password, protected_node, planted_at_ms,
  triggered_at_ms }</code>; константы <code>CANARY_LOGIN</code> =
  admin_backup, <code>CANARY_PASSWORD</code> = Winter2026!,
  <code>CANARY_PROTECTED_NODE</code> = db-internal, пути
  <code>CANARY_WEB_PATH</code> / <code>CANARY_MAIL_PATH</code> и
  <code>canary_path_for(node)</code> в rvb-core model/network.rs. В
  <code>view::node_view_for</code> для Red поле <code>canary</code> зануляется —
  метаданные приманки не попадают в Red GameView JSON (проверено тестом).
* **Команда:** honeypot получил режим <code>--canary --node
  &lt;web-public|mail-relay&gt;</code> (<code>HoneypotCommand.canary: bool</code>,
  старый deploy-режим совместим; канон canary без лишних флагов).
  <code>plan_honeypot_canary</code> разрешает только два узла, проверяет
  is_manageable и наличие db-internal; эффект —
  <code>EffectIntent::PlantCanary { node, path, login, password, protected_node }</code>
  (wire tag <code>plant_canary</code>). UI-спека honeypot в
  src/lib/builderSpecs.ts: choice mode --deploy/--canary, отдельное обязательное
  поле canaryNode; man/autocomplete строятся из неё.
* **Effect:** <code>effect_plant_canary</code> добавляет/заменяет
  <code>VirtualFile</code> (Confidential, 2.4 МБ, owner postgres) с canary;
  <code>effect_exfil</code> при canary-файле дописывает RedConsole-разбор дампа с
  учёткой и hydra-подсказкой (Blue-алерта на exfil нет);
  <code>effect_brute_force</code> ищет совпадение login через
  <code>canary_matches_for_login</code>: на protected_node вызывается
  <code>trigger_canary_trap</code>, на другом узле — просто отказ.
* **Trap:** <code>trigger_canary_trap</code> помечает canary.triggered_at_ms,
  отменяет активные Red-задачи с target=источник (освобождает ресурсы,
  requested_tools/plans), отзывает red.access/pivots на источниках и
  db-internal, ставит через <code>ensure_auto_ban_rule</code> точечные INPUT
  DROP /32 для origin на этих узлах (без SLA-дрейфа) и пишет Critical
  IntrusionDetection source=canary с фразой «Попытка входа по
  скомпрометированной приманке» + Audit source=canary-ban AUTO-BAN. В
  RedConsole — «ВХОД ОТКЛОНЁН… трафик заблокирован межсетевым экраном Blue».
  <code>finish_job</code> при таком отказе пропускает оптимистичную
  RedConsole-строку hydra-плана («получен foothold User»). Post-mortem
  timeline_tags добавляет теги <code>canary</code>/<code>ban</code>.
* **UI:** в CommandBuilder подпись эффекта honey-creds; NetworkGraph в файлах
  Blue показывает CANARY-бейдж и HONEY-CREDS-блок (логин : пароль → цель;
  размещена / выгружена / сработала); PostMortem — теги ПРИМАНКА/БАН;
  hints.rs — generic honeypot lesson + blue_hint «Honey-Creds» при отсутствии
  приманки. Сетевых/Tauri-команд не добавлялось: это обычная submit-команда.
* Полный отчёт — [STAGE-9.md](STAGE-9.md).

### Stage 10 — Evidence → NodeBelief, FogMode и fog-safe планировщик

* **Модель:** <code>rvb-core/src/model/evidence.rs</code>: <code>FogMode
  { Training, Standard }</code> (default Training), <code>Evidence { id, at_ms,
  node_id, actor_ip, kind, weight, log_ids, is_redacted }</code>,
  <code>EvidenceKind { Alert, Honeypot, Canary, ProcessSeen, PacketCapture,
  CounterProof }</code>, <code>NodeBelief { NoData | Suspected { confidence,
  evidence_ids } | Confirmed { evidence_ids } }</code>, <code>belief_for</code>,
  <code>prune_known_attackers_after_redaction</code>. Вес: Warning 25, Critical
  60, ps/tcpdump 85, honeypot/canary 100; порог 80. <code>GameState</code>:
  <code>fog_mode</code>, <code>evidence</code>, <code>next_evidence_id</code>,
  <code>self_inflicted_sla</code>; <code>RestoreProgress.idle</code> (skip
  serialize). <code>NodeView.belief</code>, <code>GameView.fog_mode/evidence</code>.
* **Сбор улик:** <code>MatchEngine::push_draft</code> строит Evidence из
  Red-алертов (source canary/honeypot/Critical/Warning), Blue <code>ps</code>
  Warning → ProcessSeen; <code>effect_reveal</code> — PacketCapture по каждому
  узлу с раскрытыми forensic-логами; ambient/Blue-логи/AUTO-BAN исключены.
  В Standard <code>known_attackers</code> учится только из улик/сообщений с
  origin; Training не создаёт Evidence.
* **Проекция:** <code>view::node_view_for</code> в Standard маскирует
  Compromised→Online и скрывает processes/backdoors до Confirmed; Down/
  Restoring/Isolated видны; belief строится <code>belief_for</code>. Redacted
  evidence не входит в <code>GameView.evidence</code>/belief, а логи из её
  log_ids скрываются из live Blue view (в GameState/отчёте остаются).
* **Планировщик:** <code>plan_kill</code> в Standard пропускает проверку PID
  (нейтральные план-логи; effect_kill даёт «подходящая сессия не найдена»);
  <code>plan_ps</code> в Standard отдаёт в preview только Audit (без процессов);
  <code>plan_restore</code> разрешает Online, <code>begin_restore</code> ставит
  idle, <code>effect_restore_finalize</code> в Standard: redact улик по узлу,
  known_attackers pruning, при idle — <code>self_inflicted_sla +10</code>
  (IDLE_RESTORE_SELF_SLA), recompute_integrity; Training сохраняет старые
  запреты. <code>recompute_integrity</code> вычитает self_inflicted_sla.
* **Сессии/UI:** <code>AppState::start_solo_with_fog/start_campaign_with_fog</code>,
  старые методы → Training; <code>host_game</code> ставит Standard; Tauri
  commands принимают <code>fog_mode?</code>; TS IPC/Store прокидывают
  <code>fogMode</code>. LobbyModal: Training-checkbox в SOLO Blue и КАМПАНИИ
  Blue, fixed Standard note в HOST/JOIN. NetworkGraph: belief-тоны, секция
  «ОЦЕНКА BLUE · STANDARD FOG» с confidence/уликами, скрытые процессы/закладки.
  hints.rs: <code>blue_fog_hint</code> (NoData → tcpdump/ps; Suspected →
  tcpdump/ps + предупреждение о холостом restore; Confirmed → kill/restore),
  Blue AI/ Training → old blue_hint.
* **Тесты:** <code>crates/rvb-live/tests/stage10_fog.rs</code> (6) +
  Tauri session fog test; всего 321 после Stage 11. Подробности — [STAGE-10.md](STAGE-10.md).

### Stage 11 — потоковая телеметрия, инциденты и плановый скан подрядчика

* **Модель:** <code>model/incident.rs</code> — <code>IncidentStatus { New,
  Investigating, Closed, FalsePositive }</code>, <code>IncidentKind { Alert,
  Telemetry, Honeypot, Canary, ProcessSeen, PacketCapture }</code>,
  <code>Incident { id, kind, status, node_id?, actor_ip?, count, first_seen_ms,
  last_seen_ms, evidence_ids, is_contractor }</code>. <code>model/inject.rs</code>
  — <code>ScheduledContractorScan { ip, target_node, start_sec, duration_sec }</code>;
  <code>ScenarioDefinition.injects</code> + валидация; <code>GameState.injects,
  incidents, next_incident_id</code>. <code>GameJob.emitted_milestones: u8</code>
  (биты 25/50/75%). <code>Evidence.is_retracted</code> и новые
  <code>EvidenceKind::{Telemetry, ContractorScan}</code> (вес 5 / 25);
  <code>belief_for</code> и known_attackers pruning игнорируют retracted.
* **Движок:** в <code>tick</code> добавлены <code>emit_scheduled_injects(now)</code>
  и <code>emit_job_milestones(now)</code> (Standard fog). Milestone-логи:
  шумный Red → SIEM Warning source progress + Telemetry 5; тихий Red →
  Forensic source progress (tcpdump связывает log_ids); Blue → SIEM Info.
  <code>record_evidence</code> коррелирует Evidence в Incident по
  (is_contractor, node, actor_ip); Training-инциденты строит
  <code>incident_kind_for_entry</code> в push_draft. <code>record_incident_event</code>
  растит count/evidence_ids и поднимает kind по priority; Closed переоткрывается
  новой не-контрактной уликой.
  <code>MatchEngine::update_incident_status(team,id,status)</code> → только Blue,
  только Running, без job/времени; <code>GameState::set_incident_status</code>
  ретрактит/возвращает Evidence (FalsePositive) и пересчитывает known_attackers.
  <code>effect_install_firewall</code>: Drop/Reject на IP инжекта →
  <code>self_inflicted_sla += CONTRACTOR_BAN_SELF_SLA (15)</code> один раз на IP.
  <code>emit_scheduled_injects</code>: 0:00 contractor-schedule Info, start_sec
  Warning-скан + ContractorScan evidence + Alert-инцидент, end Info + count+1.
* **Сеть/Tauri:** <code>ClientMessage::UpdateIncidentStatusRequest</code>,
  <code>ServerMessage::UpdateIncidentStatusResponse</code>;
  <code>HostSession::update_incident_status</code> (свежий Snapshot клиенту),
  <code>ClientSession::update_incident_status</code>,
  <code>AppState::update_incident_status</code>, Tauri command
  <code>update_incident_status</code>, TS <code>ipc.updateIncidentStatus</code>,
  store action. <code>GameView.incidents</code> только Blue (и в Training).
* **UI:** <code>IncidentCards.tsx</code> в <code>SiemLogsWindow</code>:
  data-incident-id/status/kind, ×N, узел/IP/интервал/E#, статус-бейдж, кнопки
  investigating/closed/false_positive/reopen; title-подсказка для контрактного
  инцидента. <code>NetworkGraph</code> labels: «ПРОГРЕСС · телеметрия»,
  «Внешний скан». <code>iron-harbor.json</code>: inject 198.51.100.23 →
  web-public, 240 с, 20 с.
* **Тесты:** <code>rvb-live/tests/stage11_incidents.rs</code> (5),
  <code>rvb-net/tests/host_client.rs</code> +1 (WebSocket RPC),
  <code>rvb-core/tests/stage11_incidents.rs</code> (3); всего 321
  (core 153, live 119, net 27, desktop 22). CDP: карточка ×4, RPC
  NEW→INV→FP→INV, retraction/belief/known_attackers. Подробности —
  [STAGE-11.md](STAGE-11.md).

### Stage 12 — containment-победа, IntegrityLedger и split rating

* **Модель:** <code>model/containment.rs</code> — <code>ContainmentState {
  first_confirmed_at?, clean_since?, window_secs = 40, threat_seen }</code>;
  <code>model/ledger.rs</code> — <code>IntegrityLedgerKind { AttackerOutage,
  AttackerRecovery, SelfInflictedSla }</code>, <code>IntegrityLedgerEntry</code>,
  <code>IntegrityLedger { attacker_outage, attacker_recovery,
  self_inflicted_sla, entries }</code> + <code>attacker_net_loss()</code>,
  <code>projected_integrity()</code>, <code>record()</code>.
  <code>GameState.containment/integrity_ledger</code>;
  <code>GameView.containment</code> (Blue Standard only) и
  <code>GameView.integrity_ledger</code> (Blue). <code>VictoryReason::
  ThreatContained</code>.
* **Containment:** <code>record_evidence</code> ставит <code>first_confirmed_at</code>
  при Confirmed NodeBelief / прямой улике / Critical-алерте; сбрасывает clean
  на новой не-контрактной улике. <code>finish_if_needed</code> (только Standard)
  выставляет <code>threat_seen</code> при <code>red.access</code> или
  Compromised-узле, затем <code>update_containment(now)</code>: clean = нет
  Compromised/Restoring, <code>red.access</code> пуст, нет Queued/Running
  Red-задач; 40 с → Blue ThreatContained. Порядок: Red main → integrity 0 →
  containment → time expiry. Training containment не ведёт.
* **Ledger:** <code>recompute_integrity</code> сравнивает outage loss
  (<code>100 − outage_integrity</code>) и self total
  (<code>sla_damage + self_inflicted_sla</code>) с курсорами
  <code>ledger_outage_seen/ledger_self_seen</code> и пишет дельты:
  outage↑ → AttackerOutage, outage↓ → AttackerRecovery, self↑ →
  SelfInflictedSla. Identity: <code>100 − outage + recovery − self =
  projected_integrity()</code> (до clamp).
* **Report/rating:** <code>RatingSplit { attacker_outage, attacker_recovery,
  self_inflicted_sla, attacker_net_loss, resilience_score, discipline_score,
  summary }</code>; <code>MatchReport.integrity_ledger/split</code>; Blue rating
  = 55% resilience + 25% discipline + 20% survival, loss_score bands; Red rating
  прежний + ledger metrics; старые ключи sla/integrity/survival сохранены.
* **UI:** TopBar containment chip (<code>data-containment="active|clean"</code>,
  «УДЕРЖАНИЕ Nс»); PostMortem <code>LedgerPanel</code> (формула, 3 карточки,
  SPLIT RATING, последние записи ledger); ResultOverlay и labels —
  ThreatContained.
* **Тесты:** <code>rvb-live/tests/stage12_containment.rs</code> (5); всего 326
  (core 153, live 124, net 27, desktop 22); CDP active/clean chip + ledger panel.
  Подробности — [STAGE-12.md](STAGE-12.md).

### Stage 13 — ScenarioBlueprint, архетипы смены и EngineModifiers

* **Модель:** <code>model/blueprint.rs</code> — <code>BlueprintArchetype
  { Perimeter, NightShift, OldBackup, ContractorDay }</code>,
  <code>EngineModifiers { telemetry_delay_ms, restore_duration_sec,
  restore_data_loss_sla, require_live_backup }</code> (default 0/45/0/false),
  <code>BlueprintInfo { archetype, seed }</code>,
  <code>ScenarioBlueprint { archetype, seed }</code> с
  <code>compile()</code> через <code>StdRng::seed_from_u64</code>.
  <code>ScenarioDefinition.modifiers/blueprint</code>,
  <code>GameState.modifiers/blueprint</code>, <code>GameView.modifiers/blueprint</code>.
  <code>CommandErrorCode::BackupVaultUnavailable</code>.
* **compile:** базовый iron-harbor → id <code>iron-harbor-&lt;slug&gt;</code>,
  title/briefing с архетипом и seed, seeded-инъекты (Perimeter/NightShift/
  OldBackup — 1 окно 150..=330 с × 15..=30 с; ContractorDay — 2 окна),
  NightShift telemetry delay 1.2–3.2 с + фон вдвое; OldBackup restore
  60..=90 с, data loss 5..=15, require_live_backup; ContractorDay delay
  0..=500 мс. validate() в конце. Канон не меняется.
* **Движок:** telemetry_delay сдвигает due milestone
  (<code>started + total*X/100 + delay</code>); <code>plan_restore</code>
  берёт duration из modifiers и при require_live_backup возвращает
  BackupVaultUnavailable, если backup-vault не Online;
  <code>tick_backup_vault_autorestore</code> (tick после start_queued_jobs)
  автономно восстанавливает vault из Down/Compromised/Isolated через
  restore_duration_sec (логи, очистка backdoors/процессов/access, recompute);
  <code>effect_restore_finalize</code> добавляет restore_data_loss_sla к
  self_inflicted_sla (+лог, Ledger SelfInflictedSla). <code>begin_restore</code>
  пишет фактическую длительность.
* **UI/IPC:** LobbyModal Solo — select архетипа (канон по умолчанию) + seed
  input, подсказка; <code>start_solo(..., blueprint?)</code>,
  <code>AppState::start_solo_blueprint</code>; TS types/ipc/store; TopBar-чип
  <code>data-blueprint / data-blueprint-seed / data-modifiers</code>.
  Blueprint только Solo; host/join/кампания — канон; сетевой протокол не
  менялся (новые поля GameView serde-default).
* **Тесты:** <code>rvb-core/tests/stage13_blueprint.rs</code> (5),
  <code>rvb-live/tests/stage13_modifiers.rs</code> (4),
  <code>rvb-desktop</code> +1; всего 336 (core 158, live 128, net 27,
  desktop 23). CDP: лобби OldBackup/777 → view.blueprint/modifiers/chip;
  air-gap backup-vault → BackupVaultUnavailable + лог авто-восстановления.
  Подробности — [STAGE-13.md](STAGE-13.md).

### Stage 14 — BotProfile, spoof-log, exfil_bytes_per_sec, 23 инструмента и бонус «Личность»

* **BotProfile:** <code>model/bot_profile.rs</code> — <code>BotProfile { team,
  difficulty, name, summary, noise_tolerance, bluff_probability,
  persistence_priority, paranoia_threshold, tool_weights }</code>; 6 паспортов
  (Red Script-Bot v4/LockBit-Sim/APT-41, Blue Дежурный L1/Параноик/Threat
  Hunter). <code>GameView.opponent_profile</code> для Solo; TS
  <code>BotProfile</code>/<code>BOT_PASSPORT</code>; лобби показывает
  паспорт выбранного противника, карточки сложности — имя бота.
* **Spoof-log:** <code>ShredCommand.spoof_ip</code>, <code>--spoof-ip</code>
  syntax/canonical, валидация internal IP в plan_shred;
  <code>EffectIntent::SpoofLog</code> → <code>effect_spoof_log</code>:
  переписывает свежие (120 с) Red-логи узла (actor_ip + текст → fake),
  создаёт <code>Evidence { kind: Alert, weight: 25, is_spoofed: true }</code>
  на fake-узел, Incident. <code>LogEntry.actor_ip</code>,
  <code>Evidence.is_spoofed</code> (skip serializing),
  <code>belief_for</code> исключает CounterProof. <code>effect_reveal</code>:
  tcpdump на fake-узел/host fake/раскрытые forensic/без фильтра → spoof
  is_retracted + <code>CounterProof</code> (weight 0, actor origin).
  <code>effect_install_firewall</code>: DROP/REJECT активного fake-IP →
  self_inflicted_sla + SPOOF_FALSE_BAN_SELF_SLA(15) один раз на IP
  (<code>spoof_penalty_ips</code>), ledger SelfInflictedSla; после refutation
  штрафа нет.
* **exfil_bytes_per_sec:** <code>EngineModifiers.exfil_bytes_per_sec</code>
  (default 18 432); <code>plan_exfil</code> duration =
  <code>ceil(size/rate).clamp(1,600)</code>; main 184 320 B = 10 c; TS поле,
  TopBar/summary, validate 256..=10_000_000.
* **23 инструмента:** <code>ToolId::{Sessions,Revoke}</code> (Blue, noise 0,
  2 с), <code>ToolId::ALL = [Self;23]</code>; AST в ops/blue.rs, parser dispatch
  <code>sessions [--node id]</code> / <code>revoke --node id --session pid</code>,
  <code>EffectIntent::{ListSessions,RevokeSession}</code> →
  <code>effect_sessions</code> (Warning source sessions → ProcessSeen 85 /
  Incident ProcessSeen; чистый — Info) и <code>effect_revoke</code> (завершает
  подозрительную сессию; reverse shell без Root/backdoor снимает access/pivots
  и возвращает Online; неизвестный PID нейтрален). Планировщик Standard — Audit
  forecast. hints lessons; TS ToolId. Базовая кампания — 21 (B6/R6 без бонусных
  утилит), стандартные режимы — все 23.
* **Бонус «Личность»:** <code>model/bonus.rs</code> — <code>BonusMissionInfo</code>,
  <code>bonus_missions()/bonus_scenario()</code> (3 Iron Harbor-вариации, campaign
  None, unlocks [Sessions,Revoke]; «Перехват сессий» Apt + telemetry_delay 1000).
  Tauri <code>get_bonus_catalog/start_bonus_mission</code>,
  <code>AppState::start_bonus_mission</code>; store bonusCatalog/
  loadBonusCatalog/startBonusMission; LobbyModal <code>BonusPanel</code> в
  вкладке «Кампания» (data-bonus-module/mission/start, бейдж «+2 · sessions /
  revoke», вне 12 кампании). base <code>campaign_catalog</code> = 12.
* **Полировка (Stage 14.1):** backdoor-подсказки sessions/revoke; CounterProof →
  Incident.status=FalsePositive + resolution_note (истинный источник), UI
  IncidentCards note + drawer «Контрдоказательство · CounterProof»; BLUE_SPECS
  sessions/revoke в группе «Идентичность / Реагирование»; бонус-прогресс
  rvb.bonus.identity.v1 + бейдж 0/3→МАСТЕР; удалены дубль tcpdump и лишний
  enable_ai в start_solo_blueprint.
* **Тесты:** stage14_spoof (5), stage14_tools (3), core stage14_identity (3),
  Tauri bonus-persona test; всего 348 (core 161, live 136, net 27, desktop 24).
  CDP: паспорта Параноик/LockBit-Sim; бонус-карточка 3 миссии → старт
  bonus-persona-blue, sessions/revoke preview, fog standard, campaign null;
  карточки sessions/revoke в группе «Идентичность / Реагирование»; prefilled
  бонус-прогресс 0/3→2/3→3/3/МАСТЕР. Подробности — [STAGE-14.md](STAGE-14.md).
  <b>Stage 24:</b> behavior-деревья BotProfile реализованы (см. Stage 24 ниже).
  <b>Осталось:</b> полноценные учётки/MFA/lockout, новые топологии,
  «Окно изменений»/«Тихий четверг», PvP-сиды, Post-Mortem 2.0.

### Stage 15 — fullscreen без рамок по умолчанию и досрочная победа Blue-кампании

* **Окно:** <code>tauri.conf.json</code>: <code>fullscreen:true</code>,
  <code>decorations:false</code>; setup дополнительно вызывает
  <code>set_decorations(false)</code> и <code>set_fullscreen(true)</code>.
  Tauri-команды <code>toggle_fullscreen/get_fullscreen/quit_app</code>; IPC
  <code>toggleFullscreen/getFullscreen/quitApp</code>. <code>TopBar</code>:
  кнопка <code>data-fullscreen-toggle</code> + глобальный <code>keydown F11</code>
  (в браузере — DOM fullscreen fallback); <code>data-tauri-drag-region</code>
  на HUD-шапке; в футере <code>LobbyModal</code> — кнопка «Выйти из
  приложения» (<code>data-quit-app</code>) и подсказка F11.
  Проверено CDP+Win32: 1707×960 = screen, style 0x14000000, hasCaption=false,
  hasThickFrame=false, rect (0,0)–(1707,960); F11 → false/1440×900 → true;
  quit_app завершает процесс.
* **Blue-кампания:** <code>VictoryReason::BlueObjectivesCompleted</code>
  (<code>blue_objectives_completed</code>); в <code>finish_if_needed</code>
  после Red main/integrity, до containment: branch=Blue, непустые
  required_tools, <code>required_tools_done()</code> → finish Blue
  немедленно. B6 (пустой required_tools) не автопобеждает на t=0;
  solo/бонус/сеть/Red не затронуты. UI: VICTORY_REASON_TEXT,
  ResultOverlay-пояснение, TS VictoryReason + PostMortem через словарь.
  Тесты: B1 ожидает немедленный BlueObjectivesCompleted
  (<code>finished_at_ms &lt; 700_000</code>), B6 проверяет
  <code>!is_finished()</code> на старте.
* **Артефакт:** exe 22 099 456 Б, 21.12.2026 15:29:56, SHA-256
  16F3B1F93B6A7DAAD67D252C799431F96BF8299A07447497EB8AED4B0B8F35EF; UI 62
  модуля, JS 841.3/230.6 КБ gzip, CSS 68.5/14.2; smoke 24/24; всего 348 тестов
  (core 161, live 136, net 27, desktop 24); fmt/clippy чисты. Подробности —
  [STAGE-15.md](STAGE-15.md).

### Stage 16 — «Передняя дверь» (P0 из ENTRY-AUDIT)

* **Цель на экране:** <code>GoalStrip.tsx</code> под TopBar (data-goal-strip) —
  цель+шаг для Red (кампанийные required_tools → recon/access/Root/exfil) и
  Blue (checklist → containment clean window → инциденты → подозрения);
  <code>fetchViewNow</code> при новом running-матче автооткрывает
  <code>objectives</code> (openWindow). ObjectivesWindow: Red main выше
  CampaignBlock/брифинга; Blue data-blue-victory (40 с containment, таймер,
  чек-лист, целостность 0%); Standard-fog data-blue-belief-summary
  Подтверждено/Подозрение/Нет данных вместо «Затронуто».
* **Лобби:** первый запуск (пустой campaign+bonus completed) → вкладка
  «Кампания» (data-lobby-default-tab), R1 data-recommended-badge
  «РЕКОМЕНДУЕТСЯ ДЛЯ СТАРТА», data-campaign-progress «Освоено N/12 · следующая»;
  CampaignPanel порядок summary → compact fog → CTA → briefing (1366×768 CTA
  bottom 665 без скролла); BonusPanel — свёрнутый аккордеон (data-bonus-toggle,
  data-bonus-open) с бейджем/прогрессом. Solo: сторона/сложность/сводка
  (data-solo-summary)/CTA; паспорт без сырых чисел, blueprint+seed и training
  в details data-solo-advanced; BOT_PASSPORT/BotProfile summaries честные.
* **Рематч/маршрут:** types MatchConfig; store matchConfig (mode/team/
  difficulty/fogMode/blueprint/scenarioId/missionId/isBonus) + acceptedCommandSeq;
  rematch повторяет точные условия (campaign/bonus/solo/host + fallback по
  view), nextCampaignMission() по mission_number; ResultOverlay
  data-next-mission «Следующая миссия → B2» primary + rematch вторичен.
  Report/PostMortem 55/25/20 + survival по reason + ledger data loss/spoof;
  toolManual 23; restore/modifiers/Online-rollback; «оценка по уликам».
* **Ментор/SIEM:** data-mentor-insert-example → sendToTerminal(example)+Enter;
  acceptedCommandSeq>0 → автосворачивание в .mentor-pill (новый матч
  раскрывает); hintSignature + belief/evidence/incidents/containment.
  SIEM вкладки data-siem-tab incidents/stream; IncidentCards embedded,
  локализация статусов/действий, data-fp-legend, ПОДРЯДЧИК, data-retracted-evidence,
  без «status RPC…»; кнопки 26 px.
* **Проверка:** 348 тестов, fmt/clippy; smoke 24/24 (1-й прогон флейк);
  CDP: fresh campaign/R1/CTA 1366×768; Solo spoiler; R1 GoalStrip+objectives;
  Blue B1 victory/belief; SIEM tabs; mentor insert+Enter+collapse; B1 early win
  → next B2 → Blue Standard rematch; R1 rematch Training. Exe 22 105 600 Б,
  21.12.2026 16:29:31, SHA-256
  4B59F3B68B35372BE1B2EFFFD23B428ACDE9E2628B8C1E500C3E2E3A8D6EAC60; UI 63
  модуля, JS 855.2/234.5 КБ gzip, CSS 68.7/14.2. Подробности — [STAGE-16.md](STAGE-16.md).
  Не входило: «Дебютная смена», preview restore consequences, UI-масштаб,
  first-contact cards, Полигон, PostMortem 2.0, BotProfile behavior.

### Stage 17 — P1/P2 ENTRY-AUDIT: наставник, разбор, доступность, FP-Undo

* **Первый матч:** FirstMatchChecklist (data-onboarding-checklist: Цели открыты
  → Команда принята → Разбор открыт; skip/complete → rvb.onboarding.v1);
  reportViewed в store при открытии PostMortem; Blue fog hint — цель + 3 шага;
  mentor dock toggle (data-mentor-dock-toggle, rvb.mentor.dock.v1, left/right).
* **Restore preview:** PreviewCard data-restore-consequences (план. длительность
  из modifiers, data loss, backdoors, затирание улик/known_attackers, Online
  idle −10, require_live_backup); Training-подписи честные.
* **После матча:** ResultOverlay primary: NextMission (победа в кампании с
  next) → Report (поражение / первый матч / финал ветки) → Rematch; PostMortem
  data-debrief-summary (3 key moments + lesson), ledger → details
  data-ledger-details.
* **Доступность:** eyebrow 10px, chip 10px, text-mist/55–70→/85, incident
  buttons h-7; UI scale 100/115/130% (data-ui-scale, rvb.uiScale.v1,
  --rvb-ui-scale, #root zoom с inverse width/height); 130% screenshot OK.
* **FP:** IncidentCards inline data-fp-confirm, Undo→investigating,
  data-retracted-evidence E# list; engine record_incident_event не
  переиспользует false_positive (новый инцидент; contractor исключён) —
  ручной FP sticky; CDP: FP 4с → false_positive + E#5–7 отозваны, Undo →
  investigating + evidence restored.
* **Stage 26:** UI-scale 115/130% — workspace по clientWidth/clientHeight, проценты
  вместо `vh` в лобби/модалках, порталы Конструктора в `#root`, drag/resize
  `/ scale`, `clampWorkspace` при смене масштаба, sticky-футер свитчера;
  IP узлов слегка рандомизируются (последний октет) с переписыванием текстов.
* **P2:** initBridge offline/error → lobbyOpen true; offline/error lobby не
  закрывается Esc/фон/X (X disabled). В online-idle X/Esc/фон закрывают меню,
  возврат — кнопка «МЕНЮ» в HUD (Stage 25).
* **Проверка:** 348 тестов, fmt/clippy; smoke 24/24 (повтор); CDP — onboarding,
  restore preview, B1 win → короткий разбор, FP/Undo, idle Esc, 115/130%.
  Exe 22 109 184 Б, 21.12.2026 17:02:31, SHA-256
  6BDDC82BE001695BCC21E6021C7B3C1253290795C72B5EFC06E6368F9FFAF850; UI 64
  модуля, JS 865.7/237.5 КБ gzip, CSS 69.3/14.3. Подробности — [STAGE-17.md](STAGE-17.md).
  Вне таблицы: «Дебютная смена», Полигон, F1-устав/first-contact карточки,
  доковый ментор, типографический проход, PostMortem 2.0, BotProfile behavior.

### Stage 18 — Подготовительное время 20 с (мир заморожен, ввод заблокирован)

* **State/view:** <code>MATCH_PREPARATION_SECS=20</code>;
  <code>GameState.preparation_remaining_ms</code> (serde default 0),
  <code>is_preparing()</code>, <code>preparation_seconds_left()</code>;
  <code>GameView.preparation_remaining_ms</code>.
* **Engine:** <code>arm_preparation(secs)</code>; <code>advance</code> consumes
  prep first, freezes clock/logs/AI/jobs/background/SLA, carries leftover delta
  into the first real tick (2050→50→100 test). <code>plan_parsed</code> blocks
  preview/submit with <code>MatchNotRunning</code> «Подготовка к матчу:
  осталось N с…»; <code>cancel_job</code>/<code>emergency_airgap</code>/
  <code>update_incident_status</code> guarded via preparation_error().
* **Launch wiring:** Tauri commands start_solo, start_campaign,
  start_bonus_mission, host_game, reset_game call
  <code>AppState::arm_preparation</code>; HostSession::arm_preparation arms in
  Lobby before client join (bot sides get countdown through host view).
  Direct AppState/engine test starts stay zero-preparation unless armed.
* **UI:** <code>PreparationOverlay.tsx</code> (fixed z-[1500], role=dialog
  aria-modal, data-preparation-overlay, data-prep-remaining/countdown/team/
  goal/conditions/campaign/objective). Shows Red main + diversions; Blue
  directive + victory/containment conditions; campaign checklist/new tools;
  fog/duration/integrity/modifiers/blueprint; blocks keys except F11, focuses
  itself every 500 ms, App global shortcuts disabled during prep; auto-hides at
  countdown 0 with auto-opened Objectives + GoalStrip behind.
* **Tests:** stage18_preparation (2) + Tauri arm_preparation (1); total 351
  (core 161, live 138, net 27, desktop 25); fmt/clippy clean. CDP R1: overlay
  remaining 20, goals/conditions, preview+submit rejected 16s, elapsed 0,
  logs 0; countdown 15; then overlay closed, elapsed≈1000, preview OK.
  smoke updated step 2b (overlay both sides, focus, frozen clock, wait 20 s)
  and dialog exclusion → PASS.
* **Artifact:** exe 22 117 888 Б, 21.12.2026 18:30:41, SHA-256
  069EA2508D547CFA91D46F834AA0AA871C0075191E035B68D329E850899A393D; UI 65
  modules, JS 876.2/240.1 KB gzip, CSS 69.6/14.4. Docs 25 md; see
  [STAGE-18.md](STAGE-18.md). Limits: fixed 20 s, no skip; test/self-play
  direct engine calls remain prep-free by design; remaining Stage 16–17
  vector items unchanged.

### Stage 19 — багфиксы аудита после подготовки + сокращение/пропуск подготовки

* **CampaignPanel:** nextMission по активной ветке; прогресс «ВЕТКА N: X/6 ·
  всего Y/12 · следующая»; recommended badge только mission_number===1;
  default select recommended→branch next→first. CDP R1 completed → Red R2
  no badge, Blue B1 next+badge.
* **Checklist:** step3 = reportViewed||result; auto-dismiss on result or
  match_id change; CDP B1 win → dismissed, no checklist.
* **Training:** GoalStrip Blue Training goal «до конца таймера»; prep &
  Objectives omit containment condition/40s; Training note without 40s.
* **Post-match:** side-aware PostMortem lesson (operator team + outcome +
  reason); next mission only on win; client rematch hidden (session.mode
  client; report primary); closed incident action «Переоткрыть → В работе»
  vs FP «Отменить FP → В работе»; report.rs resilience detail fixed.
* **Terms/features:** UI sweep for containment/known_attackers/Standard fog/
  Training/preview_command/get_*/submit_command; shred --spoof-ip Builder +
  man; blue_session_hint sessions→revoke→restore for suspicious processes/
  backdoors in both Blue hint paths; EFFECT_LABELS + EffectIntent TS for
  spoof_log/list_sessions/revoke_session.
* **Typography:** all inline text-[Npx] <10 raised to 10px (320 occurrences,
  18 files; now 0). CTA 1366×768 at 650–690.
* **Preparation shorter + skip:** MatchEngine::skip_preparation,
  HostSession::skip_preparation, AppState/Tauri skip_preparation, IPC/store;
  data-prep-skip (hidden for client); new overlay copy: main goal 2 lines,
  concise Blue «Как победить», campaign strip, common strip, extras in closed
  details data-prep-details; no Standard fog/containment/known_attackers/
  preview_command/get_* in DOM. CDP skip → overlay gone ≤600ms, elapsed 600.
* **Tests/build:** 352 (core 161, live 139, net 27, desktop 25), fmt/clippy;
  smoke PASS. Exe 22 125 568 Б, 21.12.2026 18:57:43, SHA-256
  C2210CA11A49609BC33E609AA11BF3A4E692A101FB43AF2725B1161641CA57C9; UI 65
  modules, JS 880.7/240.7 KB gzip, CSS 69.4/14.3. Docs 26 md; see
  [STAGE-19.md](STAGE-19.md).

### Stage 20 — согласованность логов exploit при блокировке во время задачи

* **Root cause:** plan_exploit creates optimistic forecast logs (RedConsole
  «получен foothold User», RAW/SIEM, curator story) at submit; Blue can
  DROP/patch/air-gap while job runs; finish_job pushed all plan.logs before
  factual effect result, then still ran record_campaign_progress. This showed
  success + failure back-to-back, curator false success and could mark R2
  mandatory exploit used / grant victory even though effect failed.
* **Fix (engine.rs finish_job):** exploit_failed = plan.tool==Exploit and no
  factual result log contains «успешно эксплуатирована». On failure: suppress
  ALL plan.logs (success/forensic/SIEM forecasts), keep only factual result
  (failure console or honeypot alert); skip record_campaign_progress and remove
  requested_tools entry. Successful exploit + hydra canary unchanged.
* **Tests:** new stage20_exploit_consistency (2): blocked CVE-2023-44487 on
  web-public mid-job → only failure, no access/forensic/optimistic logs; R2
  failed required exploit → has_used(Exploit) false, used_tools unchanged,
  no «CVE сработала», not finished. Existing R2 gate test now uses
  campaign_engine_without_ai (old AI setup passed only because the blocked
  exploit was wrongly credited). 354 tests (core 161, live 141, net 27, desktop
  25); fmt/clippy/smoke clean.
* **Artifact:** exe 22 126 080 Б, 21.12.2026 19:21:12, SHA-256
  78E911602DF97B5DC61499E92986CDB0BE3ABEF937C67AB88AE8614936A059FC; runtime
  matches. Docs 28 md; see [STAGE-20.md](STAGE-20.md).

### Stage 21 — Полигон (Песочница)

* **Core sandbox:** rvb-core/src/model/sandbox.rs — SandboxConfig (name,
  description, fog_mode, nodes[1..=8], links, firewall, honeypots),
  compile_sandbox -> ScenarioDefinition + firewall FirewallRuleSpec +
  honeypot configs, validate_sandbox_config, sandbox_presets (basic/pivot/
  fortified), sandbox_cve_catalog (6 CVEs). GameMode::Sandbox; relaxed
  ScenarioDefinition::validate_sandbox; GameState::is_sandbox.
* **Engine:** sandbox match never ends (finish_if_needed early false for
  is_sandbox; timer/integrity/objective/containment disabled), AI never
  enabled, campaign=None -> all 23 tools for both teams, clock still advances
  for mechanics (internal duration 30 days). seed_honeypot for presets.
* **Session/commands:** AppState::start_sandbox (from_scenario Sandbox,
  fog_mode, FirewallState::install, seed honeypots, no preparation),
  switch_sandbox_team (runtime.human, view/commands allow both teams only in
  sandbox), reset_sandbox (fresh match_id, seed.initial_state, new engine,
  re-seed honeypots, keep active team); SessionMode::Sandbox; Tauri commands
  get_sandbox_presets/get_sandbox_catalog/start_sandbox/switch_sandbox_team/
  reset_sandbox. No team restrictions in sandbox view/preview/submit/cancel/
  airgap/update_incident_status.
* **UI:** LobbyModal tab «Полигон» -> SandboxPanel (3 presets, builder nodes/
  ports/CVEs/files/links/firewall/honeypots, localStorage rvb.sandbox.v1
  saved schemes, sticky quick start). SandboxBar (role switch + reset +
  «без таймера/поражения/ИИ, 23/23»), TopBar sandbox phase/timer ∞, sandbox
  objectives guide; GoalStrip/checklist/prep/mentor hidden. TerminalWindow
  per-team runtime bundles by match_id:team (history/buffer/cursor/draft
  saved+restored, visible logs replayed; IPC ack suppressed on switch);
  CommandBuilder draft scopes already per match:team.
* **Tests:** core 163 (+2), live 143 (+2 stage21_sandbox no-defeat/all-tools
  and fortified presets), net 27, desktop 26 (+1 AppState start/switch/reset/
  firewall/honeypot/prep0) = 359; fmt/clippy; smoke PASS. CDP: Полигон tab,
  presets, add node/CVE auto-port, save scheme → reload → load → start,
  blue 5 nodes/CVE/rule, instant switch same match, Red/Blue terminal drafts
  & ArrowUp history preserved, reset new match empty, no prep/timer/goal,
  quick start visible 1366x768, JS errors none, below-10px inline = 0.
* **Build:** exe 22 540 288 Б, 21.12.2026 20:22:35, SHA-256
  B3AC493BD0D3FC38D1DB3EDA6CA63542D2B0B2D6FE42A4140CEFF915C695CFE0; UI 67
  modules, JS 914.2/248.6 KB gzip, CSS 71.5/14.6; docs 29 md. Limits: local
  one-player sandbox, local saved schemes, 1–8 nodes/TCP, 6-CVE catalog,
  scrollback rebuilt from visible logs (history/draft/input preserved).
  See [STAGE-21.md](STAGE-21.md).

### Stage 22 — терминал: вставка конструктора в историю, structured output, итог задач

* **Terminal insertion:** TerminalWindow terminalDraft effect pushes the
  trimmed inserted command into rt.history immediately (consecutive dedupe),
  clears draft, redraws normal prompt+buffer like manual typing (also after
  fitTab RAF), never auto-submits. History lives in per-side runtime bundle
  (match_id:team), survives Red⇄Blue and ↑/↓. CDP: builder nmap → В ТЕРМИНАЛ →
  prompt line → clear → ↑ recalls → Enter submits.
* **Structured output:** src/lib/terminalStructured.ts. formatStructuredLog
  returns ANSI blocks for NMAP (port + CVE tables), PS AUX (PID/PROCESS/
  OWNER/TYPE/CPU table + ↳ commands), SESSIONS (PID/PROCESS/OWNER table,
  backdoors, revoke, ЧИСТО), LINPEAS (file table), SQLMAP (params + findings),
  TCPDUMP (facts), plus tool cards for hydra/exploit/sudo/exfil/chisel/ssh/
  shred/rm/dd/forkbomb/patch/restore/iptables/ufw/revoke/kill/honeypot/
  canary/spoof-log/smtp-user-enum with outcome badge. Progress/ambient/
  curator/game/airgap/ids remain linear; unknown patterns fallback. Integrated
  in writeLogBatch and replayVisibleLogs; table headers styled after padding
  so ANSI doesn't truncate them; width fits term.cols. CDP verified real nmap
  port/CVE tables, ps table, sessions clean card.
* **Job outcome:** JobOutcome {Success, Error, Failed}; GameJob.outcome
  default None. engine finish_job uses Self::classify_job_outcome(result_logs,
  exploit_failed): Error for missing target/file/process/precondition; Failed
  for DROP/honeypot/canary/patched/closed/bad creds/exploit_failed/
  cancellation; Success otherwise (empty linpeas/ps result not an error).
  Cancelled jobs set Failed. OperationsWindow: badge УСПЕХ/ОШИБКА/ПРОВАЛ
  (data-job-outcome-badge), outcome colors/progress text, cancelled =
  «отменено · провал», summary «ИТОГИ ЗАВЕРШЁННЫХ: успех N · ошибка N ·
  провал N». CDP: three success jobs 3/0/0; cancelled Blue tcpdump 3/0/1 with
  ПРОВАЛ card. Tests: stage21 outcome success/cancel, stage20 blocked exploit
  Failed asserts, engine classifier unit.
* **Validation:** 361 tests (core 163, live 145, net 27, desktop 26);
  fmt/clippy; smoke PASS. UI 68 modules, JS 924.3/252.5 KB gzip, CSS
  71.6/14.6; inline text <10px = 0 (622 decls). Exe 22 564 352 Б,
  21.12.2026 21:14:45, SHA-256
  DEB47941E8B80B5ACBC043569D207D0965B0AC79B94AD7D08A7129CF0F24275B;
  docs 30 md. See [STAGE-22.md](STAGE-22.md).

### Stage 23 — documentary intel: exfil → Notes, Zero Auto-Map, blind IP targeting

* **Model:** FileIntelKind {Target, IntelValid, IntelOutdated, DecoyRoutine};
  FileIntel {kind, document_date, content_snippet}; VirtualFile.intel optional
  (canary stays separate VirtualFile.canary). ExfilIntel {file_name, file_path,
  node_id, kind, document_date, content, at_ms} in GameState.exfil_intel and
  GameView.exfil_intel (Red only; Blue gets empty). effect_exfil builds the
  entry from the file (or a generic summary); does NOT touch KnowledgeBase.
  node_view_for(Red) strips file.intel so content never leaks via known files.
* **Canonical + blueprint + sandbox:** iron-harbor.json got 11 files on
  web-public / mail-relay / jump-01 (valid current charts with hidden IPs,
  ports, CVEs, contractor window; 2023/2024 outdated drafts with old IPs,
  sshd :2222 and CVE-2021-41773; decoy menu/drivers/access log/license).
  ScenarioBlueprint NightShift/OldBackup/ContractorDay injects seeded
  /var/www/html/blueprint/shift_handover_<seed>.md (contains modifier summary)
  and network_map_<year>_seed<seed>.old; Perimeter untouched. Sandbox file
  config adds intel_kind/content_snippet/document_date; builder exposes kind
  select, document date, content textarea, "Шаблон" template generator; basic
  preset ships valid/outdated/decoy examples; validator caps text 4000 chars,
  date 40.
* **Blind targeting:** GameState.red_contact_reachable_nodes BFS from gateway
  over topology allowing requires_pivot links only with an active pivot at the
  current node; does not require KnowledgeBase for the endpoint. New
  resolve_red_target_blind used only by hydra, exploit, sqlmap, plan_pivot
  (ssh/chisel): exact IPv4 of an existing unknown node that is contact-reachable
  is allowed; alias/non-existent/unreachable -> TargetNotDiscovered; known but
  unreachable -> TargetUnreachable; preview stays pure. Submit_command(Red)
  inserts still-unknown target_nodes into known_nodes (contact moment) without
  ports/CVE/files. plan_exploit skips the known_vulnerability gate for blind
  targets (still validates real CVE/service/access/patched) and for known-node
  exact-IP strikes when the CVE string is present in exfil_intel
  (red_intel_mentions_cve). Notes auto-append: maybeAppendExfilNotes in
  gameStore fetchViewNow; block has EXFIL file name, source node/path,
  document date, content; existing user notes preserved; dedupe
  match_id+file_name persisted at rvb.notes.exfil.v1; canary exfil gets no note.
* **Validation:** 368 tests (core 166, live 149, net 27, desktop 26) — new
  stage23_intel (3: canonical docs, blueprint seeded valid/outdated, sandbox
  presets) and stage23_documentary_intel (4: exfil payload/no map changes,
  old/decoy kinds, blind reachability/reveal, notes-CVE allowance); updated
  old hidden-IP TargetNotDiscovered expectations in stage2_planners and
  red_effects and linpeas count. fmt/clippy; smoke PASS. UI 68 modules, JS
  928.9/254.2 KB gzip, CSS 71.7/14.7, text<10px=0 (626), lazy chunks
  Objectives 28.20/7.10, Operations 15.55/4.97, Notes 2.68/1.35. Exe 22 693 376 B,
  21.12.2026 21:54:26, SHA-256
  6A0C6553068A8C1FB3E591B1CFCDD3EBCBF3E1A984239A2B86802D3922EBCBB6;
  docs 31 md. CDP: sandbox exfil → notes 464 chars preserved user text, dedup
  after poll/reload; blind db-internal hidden before submit, after submit ports
  0/CVE 0/files 0, job success User; builder 12 file rows, templates; no JS errors.
  See [STAGE-23.md](STAGE-23.md).

### Stage 24 — финальный релиз: behavior-деревья BotProfile, синхронизация docs, новый логотип

* **Live BotProfile:** RedAi::with_profile / BlueAi::with_profile bind a
  BotProfile (engine uses for_difficulty; new(difficulty) preserved for tests).
  Red: noise_tolerance → nmap -T4/-T3/-T2 + hydra 64/16/2; persistence_priority
  ≥50 enables --payload persistence after foothold loss (Intern never);
  tool_weights order hydra/exploit, drive Specialist dd/forkbomb sabotage of an
  accessible off-path DMZ foothold, APT exfil/blind/shred bluff; bluff ≥60 and
  shred weight ≥60 → linpeas + shred --spoof-ip neighbouring internal IP.
  APT-41 paper flow: Rooted DMZ intel exfil (root escalation gated on Blue
  resistance so passive baseline stays unchanged), exfil_intel CVE+IP lines →
  blind exact-IP exploit before nmap; Check::{Bluff, Sabotage, Intel,
  AccessIp, Root, ...} extended; stop sets keep runs finite.
  Blue: paranoia_threshold gates evidence (Intern ≥70 wakes only Critical /
  known attacker / visible backdoor, ignores warning-only spoof and contractor,
  uses no tcpdump/sessions/revoke/honeypot; Specialist ≤30 immediately DROPs
  any active evidence suspect — including spoofed internal IP and trusted
  contractor — on the gateway without tcpdump; Threat Hunter internal suspects
  first tcpdump --node (CounterProof retracts spoof; fake not banned), ignores
  contractor/trusted, sessions→revoke→restore --clean-backdoors, proactive
  tcpdump when weight ≥60, honeypot on free DMZ port after 60 s under attack).
  Blue patch policy derived from paranoia: ≥70 attacked-only, ≤30 attacked or
  Edge/DMZ, else all. Profiles in rvb-core/model/bot_profile.rs and frontend
  BOT_PASSPORT summaries/values are synchronized; lobby wording says live
  behavior passport (raw numbers hidden).
* **Tests:** stage24_bot_profiles (10): passport values/summaries, Intern loud
  but no bluff/sabotage/persistence, Specialist dd sabotage, APT spoof +
  exfil→blind strike from Notes, Specialist Blue spoof gullibility (no
  tcpdump), Hunter tcpdump→CounterProof no fake ban, Hunter sessions→revoke→
  clean restore, Hunter honeypot, Intern ignores warning spoof. Full suite 378
  (core 166, live 159, net 27, desktop 26), 0 failed; fmt/clippy clean.
* **Logo:** new RED//BLUE 1254×1254 mark in src-tauri/app-icon.png and all
  src-tauri/icons regenerated with tauri icon (ico/icns/png/Windows tiles/
  mobile); src/assets/red-blue-logo.png (256) used by BrandMark in HUD/lobby/
  taskbar; public/red-blue-logo.png (64) favicon; docs/screenshots/
  red-blue-logo.png. CDP: 3 images loaded 256×256, favicon resolves, old lobby
  wording absent.
* **Docs sync:** README top status, docs TOC, game modes (campaign 12+3
  Persona, blueprint solo, Polygon, host/join), 23 tools (13 Red + 10 Blue),
  Stage 10–16 mechanics, Split Rating 55/25/20 and limits updated; stale
  21/75-25/«full Blue map»/descriptive BotProfile claims removed. STAGE-16.md
  updated (live passport, remaining list, release section), CAMPAIGN.md
  coverage 23 with sessions/revoke into Persona bonus, STAGE-24.md added.
* **Build:** 69 modules, eager JS 929.2/254.5 KB gzip (index 380.69/104.08,
  react 219.76/68.63, state 0.35/0.25, xterm 328.41/81.52), CSS 71.7/14.7;
  logo PNG 50.75 KB; text<10px=0 (626). Exe 22 943 232 B, 21.12.2026 22:30:55,
  SHA-256 87007E2B455ACEA0010973A29308039A979343849B49F4E9CE489475C945C303;
  runtime copy matches; smoke PASS; 32 md files (README + 31 in docs/). See [STAGE-24.md](STAGE-24.md).
