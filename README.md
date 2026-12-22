# RED//BLUE — тактический симулятор противостояния Red Team vs Blue Team

Десктопная игра в реальном времени: **Red Team** ведёт скрытую операцию против
корпоративной сети, **Blue Team** защищает инфраструктуру, целостность которой
зависит от каждого упавшего узла и от последствий слепых блокировок. Матч —
13 минут, 7 узлов, асимметричные цели и инструменты.

Стек: **Tauri v2** (Rust) + **React + TypeScript + Tailwind CSS + Zustand**.
Вся игровая логика, парсинг команд, таймеры и расчёты находятся в Rust;
frontend — тонкий клиент. Рабочий стол оператора построен на `xterm.js` и
собственном Window Manager.

> **Статус: финальный релиз (Stage 24) + Stage 25: «Хардкор / Bare Terminal» и
> исправление закрытия меню режимов.** Готовая игра: авторитетный
> Rust-движок матча, **23 утилиты (13 Red + 10 Blue)** — включая sessions, revoke и
> shred --spoof-ip, адаптивный ИИ обеих сторон (Intern / Specialist / Apt) с
> живыми behavior-деревьями BotProfile, WebSocket Host/Client, рабочий стол с
> xterm.js, Конструктором команд, графом сети, SIEM и наставником. Сюжетная
> кампания «Инцидент: Железная Гавань» — 12 миссий (R1–R6, B1–B6) + бонусный
> модуль «Личность» (3 миссии на sessions/revoke); Solo с ScenarioBlueprint
> (Канон / Ночная смена / Старый бэкап / День подрядчика), FogMode Standard /
> Training и паспортами ИИ; Полигон (Песочница) с конструктором сети и живым
> Red ⇄ Blue; сетевой 1 на 1 в Standard fog. Механики Stage 10–16: «Синий
> туман» (Evidence → NodeBelief), потоковые milestone-инциденты и инъекты
> подрядчика, containment-победа и IntegrityLedger + Split Rating 55/25/20,
> Honey-Creds, anti-forensics spoof-log, документальная разведка exfil → Заметки
> (Zero Auto-Map) с Blind Targeting, новый логотип RED//BLUE.
>
> **Оглавление документации**
>
> * **Хардкор и хотфикс:** [STAGE-25.md](docs/STAGE-25.md) (режим «Хардкор /
>   Bare Terminal» для Solo и Host/Join, закрытие меню X/Esc в online-idle,
>   обновлённые installer/exe).
> * **Финальный релиз и сверка:** [STAGE-24.md](docs/STAGE-24.md) (behavior-деревья
>   BotProfile, релизная синхронизация, логотип), [STAGE-16.md](docs/STAGE-16.md)
>   («Передняя дверь» + актуализация финального релиза), [STAGE-23.md](docs/STAGE-23.md)
>   (документальная разведка), [STAGE-22.md](docs/STAGE-22.md) (терминал),
>   [STAGE-21.md](docs/STAGE-21.md) (Полигон), [STAGE-20.md](docs/STAGE-20.md),
>   [STAGE-19.md](docs/STAGE-19.md), [STAGE-18.md](docs/STAGE-18.md),
>   [STAGE-17.md](docs/STAGE-17.md).
> * **Архитектура и аудит:** [ARCHITECTURE.md](docs/ARCHITECTURE.md),
>   [COMMAND_MODEL.md](docs/COMMAND_MODEL.md), [ENTRY-AUDIT.md](docs/ENTRY-AUDIT.md),
>   [ENTRY-REAUDIT.md](docs/ENTRY-REAUDIT.md), [REALISM-PROPOSAL.md](docs/REALISM-PROPOSAL.md).
> * **Сюжет:** [CAMPAIGN.md](docs/CAMPAIGN.md) — «Инцидент: Железная Гавань»,
>   12 миссий + бонус «Личность» (3), покрытие 23 утилит.
> * **История этапов:** [STAGE-1.md](docs/STAGE-1.md), [STAGE-2.md](docs/STAGE-2.md),
>   [STAGE-2-CONTRACT.md](docs/STAGE-2-CONTRACT.md), [STAGE-3.md](docs/STAGE-3.md),
>   [STAGE-4.md](docs/STAGE-4.md), [STAGE-5.md](docs/STAGE-5.md),
>   [STAGE-6.md](docs/STAGE-6.md), [STAGE-7.md](docs/STAGE-7.md),
>   [STAGE-8.md](docs/STAGE-8.md), [STAGE-9.md](docs/STAGE-9.md),
>   [STAGE-10.md](docs/STAGE-10.md), [STAGE-11.md](docs/STAGE-11.md),
>   [STAGE-12.md](docs/STAGE-12.md), [STAGE-13.md](docs/STAGE-13.md),
>   [STAGE-14.md](docs/STAGE-14.md), [STAGE-15.md](docs/STAGE-15.md).
> * **Идентичность:** [docs/screenshots/red-blue-logo.png](docs/screenshots/red-blue-logo.png).

---

## Быстрый старт

Требования: Windows 10/11 с WebView2, Rust stable (MSVC), Node.js 20+ и npm,
Visual Studio Build Tools с C++ linker. Для сборки Tauri на Windows нужен
установленный WebView2 Runtime (в Windows 11 обычно уже есть).

```powershell
cd red-vs-blue
npm install
npm run demo             # собрать (если нужно) и открыть приложение
```

`npm run demo` — рекомендуемый запуск в текущем расположении проекта. Он
собирает embedded debug-сборку (если исполняемого файла ещё нет), копирует её
в ASCII-каталог `%LOCALAPPDATA%\RvB\runtime` и запускает. После правок кода
используйте `npm run demo -- -Rebuild`. Причина: в пути проекта есть кириллица
(`Мои проги`), и WebView2 на этой машине не создаёт webview для `.exe`,
лежащего в не-ASCII пути (`HRESULT 0x800700AA`). Тот же embedded exe из
ASCII-каталога запускается штатно. На ASCII-пути можно пользоваться и обычным
`npm run tauri dev`. Подробнее — в [docs/STAGE-1.md](docs/STAGE-1.md#52-desktop-оболочка-и-ui).

Проверка только backend-ядра и его тестов (без WebView):

```powershell
cargo test --workspace
cargo run -p rvb-core --example stage1_probe
```

Проверка production-сборки:

```powershell
npm run build
cargo check -p rvb-desktop
npm run tauri build      # release + NSIS-установщик (Windows x64)
```

### Готовый установщик (Windows x64)

* [RVB-Console_0.1.0_x64-setup.exe](release/RVB-Console_0.1.0_x64-setup.exe) —
  **3 961 139 Б (3,78 МиБ)**, SHA-256
  `6D70DBAEB0FC7AEACA438160DEBDE412B7888C26B6A0867011D2F6902C4A1F0F`.
* [rvb-desktop.exe](release/rvb-desktop.exe) — portable release-версия,
  **6 281 216 Б (5,99 МиБ)**, SHA-256
  `CD8C2E78E8E64AA622783D500F28E5D256D68B184EDCB0DBF7AA6807495B9293`.

Сборка включает режим **«Хардкор / Bare Terminal»** и исправление закрытия
меню выбора режима (X / Esc / клик по фону в online-idle).
* Проверка: `npm run smoke:network -- --exe=release/rvb-desktop.exe` —
  PASS (два окна, HOST/JOIN, xterm, WebSocket). Установщик — NSIS:
  **currentUser** (без прав администратора, `%LOCALAPPDATA%\RvB Console`),
  русский/английский интерфейс, LZMA-solid, `embedBootstrapper` для WebView2
  (если runtime уже есть — не трогается), ярлык в меню Пуск «RED BLUE».
* Release-профиль (`Cargo.toml`): `opt-level="s"`, `lto="thin"`,
  `codegen-units=1`, `strip="symbols"`, `panic="abort"` — exe уменьшен с 22,9 МБ
  (debug) до 6,28 МБ. Сборка: `npx tauri build` (targets = `nsis`).
* Установщик не подписан: SmartScreen может показать «Неизвестный издатель» —
  «Подробнее» → «Выполнить в любом случае». Контрольные суммы —
  [release/SHA256SUMS.txt](release/SHA256SUMS.txt), заметка —
  [release/README.txt](release/README.txt).

`npm run dev` поднимает только Vite-превью интерфейса; без Tauri-хоста оно
покажет offline-баннер и не будет подменять реальные данные моками. Для
интерактивной работы нужен `npm run demo` (или `npm run tauri dev` в ASCII-каталоге).

## Режимы игры

* **Сюжетная кампания «Инцидент: Железная Гавань»:** 12 миссий — Red R1–R6 и
  Blue B1–B6 — с куратором, обязательными шагами, накопительным арсеналом и
  прогрессом освоения; плюс бонусный модуль **«Личность»** (3 отдельные миссии
  на освоение sessions/revoke, вне прогресса базовой кампании). Всего 23
  утилиты: 13 Red и 10 Blue.
* **Соло-матч с архетипами смен (ScenarioBlueprint):** Канон, Ночная смена,
  Старый бэкап, День подрядчика — с детерминированным seed, настраиваемым
  FogMode (Standard / Training) и паспортами ИИ BotProfile (живые behavior-
  деревья RedAi / BlueAi).
* **Полигон (Песочница):** конструктор топологии (1–8 узлов, порты, CVE, типы
  файлов и тексты разведки, правила фаервола, honeypot), 3 готовых пресета,
  сохранение схем в localStorage и мгновенное переключение **Red ⇄ Blue** в
  одном живом мире без таймера, ИИ и поражения.
* **Сетевой мультиплеер 1 на 1 (Host / Join):** WebSocket-дуэли в честном
  Standard fog: хост создаёт комнату, второй игрок подключается по
  ws://127.0.0.1:PORT и коду комнаты.
* **Хардкор / Чистый терминал (Bare Terminal, Stage 25):** опциональный режим
  для Solo и Host/Join. В лобби Solo (внутри «Дополнительные параметры смены»)
  и Host есть чекбокс «Режим хардкора (без конструктора и подсказок)»; клиент
  наследует настройку комнаты. В матче скрыты Конструктор команд (окно,
  иконка, Alt+2, «Открыть в конструкторе»), наставник, чек-лист первого матча
  и автозаполнение Заметок из exfil; остаются терминал xterm.js (3 вкладки,
  Tab, история, man), карта, SIEM, цели и пустой для ручных записей блокнот.
  В TopBar — бейдж **HARDCORE · BARE TERMINAL** (и «Режим комнаты: Хардкор»
  у клиента), в ResultOverlay/PostMortem — плашка «ПРОЙДЕНО В РЕЖИМЕ ХАРДКОР
  (БЕЗ КОНСТРУКТОРА И ПОДСКАЗОК)»; `report.hardcore` сохраняется в разборе.
  rematch сохраняет флаг. Подробности — [docs/STAGE-25.md](docs/STAGE-25.md).

Автоматизированная проверка **реального двухоконного сетевого UI** (host + client,
настоящий Tauri IPC + WebSocket, без инъекций моста):

```powershell
npx tauri build --debug --no-bundle
npm run smoke:network
```

Скрипт `scripts/smoke-network.mjs` сам запускает два экземпляра embedded exe с
изолированными WebView2-профилями, создаёт лобби через UI, подключается по коду,
проверяет fog-проекции Red и Blue (расследование Blue по уликам), шлёт iptables из xterm Blue и nmap из xterm Red,
проверяет SIEM-алерт и синхронизацию, выход клиента, `room_closed` и выход хоста,
после чего закрывает окна и удаляет временные профили. **24 проверки**, включая
загрузку ленивых окон «Операции»/«Цели»/«Заметки» из embedded-ассетов.

---

## Что реализовано в Этапе 1

| Блок | Результат | Где смотреть |
|---|---|---|
| Каркас Tauri v2 | Rust-оболочка, capabilities, иконки, Vite/React/TS/Tailwind/Zustand | `src-tauri/`, `src/`, `package.json` |
| Доменная модель | `Node`, `Port`, `Vulnerability`, `VirtualFile`, `Process`, `Backdoor`, `LogEntry`/`LogDraft`, `PlayerState`, `KnowledgeBase`, `ObjectiveBoard`, `FirewallState`, `GameJob`, `GameState` | `crates/rvb-core/src/model/` |
| Сценарий | `scenarios/iron-harbor.json`: 7 узлов, 13 минут, 3 контракта Red, 7 CVE, 21 открытый порт; строгая валидация инвариантов | `crates/rvb-core/src/model/scenario.rs` |
| Токенизатор | Кавычки, лимиты длины/токенов, запрет shell-операторов, отсутствие запуска ОС-команд | `crates/rvb-core/src/command/lexer.rs` |
| `nmap` (Red) | Флаги `-sS/-sT`, `-sV`, `-p` (списки/диапазоны/`-p-`), `-T1..-T4`, `--script=vuln`; канонизация, тайминг, CPU/RAM/канал, шум, логи | `command/nmap.rs`, `command/plan.rs` |
| `iptables` (Blue) | `-A INPUT`, `-s IP/CIDR`, `-p`, `--dport`, `-j DROP/REJECT`, игровой `--node`; канонизация, SLA-прогноз, аудит-логи | `command/iptables.rs`, `command/plan.rs` |
| Планировщик-валидатор | Роль игрока, фаза матча, туман войны, обнаружение целей, `ExecutionPlan` с `NoiseForecast`, `LogDraft`, `EffectIntent`, `SlaPenalty` | `command/plan.rs` |
| Безопасный IPC | `Arc<Mutex<GameState>>`; `get_game_view`, `reset_game`, `preview_command`, `get_command_catalog`; наружу — только `GameView`/план/ошибка/статический каталог | `src-tauri/src/`, `crates/rvb-core/src/view.rs` |
| Разграничение проекций | Red: туман войны, только свои цели и RedConsole-логи. Blue: вся топология, integrity, SLA и расследование по уликам (Evidence → NodeBelief в Standard fog), но **без** скрытых целей Red | `view.rs`, тесты |
| Диагностический UI | Тёмный SOC-стиль: HUD, карта-сводка, цели, консоль проверки команд, карточка `ExecutionPlan`/ошибки, переключатель стороны и сложности | `src/` |
| Документация | Архитектура, модель угроз, формулы, API, границы этапа | `docs/` |

### Что можно проверить прямо сейчас

Backend (без запуска окна):

```powershell
cargo run -p rvb-core --example stage1_probe
```

Программа загружает встроенный сценарий и печатает два плана Red (тихий SYN-скан
и шумный T4-скан), ошибку тумана войны для неизвестной цели, точечную блокировку
Blue без SLA, блокировку бизнес-сервиса для всех с предупреждением −3%/мин и
полную изоляцию узла с −6%/мин.

В приложении (`npm run demo`):

1. На старте — Red, известен только `gateway` (10.0.0.1). Введите
   `nmap -sS -T1 -p 22,443 10.0.0.1` → Stealth, 4/100, 10 с, только forensic-логи.
2. Введите `nmap -sT -T4 -p 22,80,443 10.0.0.1` → Critical, 96/100, 2 с,
   мгновенный красный SIEM-алерт.
3. Введите `nmap -sS 10.0.1.10` → `TargetNotDiscovered`: цель скрыта туманом.
4. Переключитесь на Blue. Введите
   `iptables -A INPUT -s 203.0.113.42 --dport 443 -j DROP --node web-public` →
   SLA нет, канонизация добавит `-p tcp`.
5. Введите `iptables -A INPUT -s 0.0.0.0/0 --dport 443 -j DROP --node web-public`
   → Moderate SLA, −3%/мин. Вариант с `db-internal` без `--dport` → Severe, −6%/мин.

### Скриншоты smoke-прогона

Все три снимка сделаны с реального embedded debug-билда через WebView2 CDP
(окно 1440×900 CSS px):

* [Red: тихий SYN-скан и `ExecutionPlan`](docs/screenshots/stage1-red.png)
* [Blue: инфраструктура и SLA, расследование по уликам](docs/screenshots/stage1-blue.png)
* [Red: `target_not_discovered`](docs/screenshots/stage1-error.png)

---

## Архитектура в одном абзаце

`rvb-core` — чистая Rust-библиотека без Tauri и сети: модели, сценарий,
`tokenize → ParsedCommand → plan_command(GameState, Team, &str) → ExecutionPlan`.
`rvb-live` добавляет авторитетный `MatchEngine` (тик 100 мс, ресурсная очередь,
эффекты, SLA, победы) и ботов Red/Blue. `rvb-net` поднимает WebSocket-хост или
клиент и синхронизирует только `GameView`; хост владеет движком. Tauri-сессия
хранит один из режимов `idle/solo/host/client`. Клиент получает исключительно
`GameState::view_for(team) -> GameView`: Red — туман войны по `KnowledgeBase`,
Blue — топологию, integrity и расследование по уликам (Evidence→NodeBelief в
Standard fog), но без скрытого контракта Red. Планирование и советы
наставника не мутируют состояние; ОС-команды не запускаются.

Подробно: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). Точные формулы шума,
времени, ресурсов и SLA: [docs/COMMAND_MODEL.md](docs/COMMAND_MODEL.md).
Чек-лист и результаты проверки Этапа 1: [docs/STAGE-1.md](docs/STAGE-1.md).

---

## Структура

```
red-vs-blue/
├── crates/rvb-core/            чистое ядро: model, command, view, тесты, example
├── crates/rvb-live/            MatchEngine, эффекты/SLA, RedAi/BlueAi (AI 2.0), 96 тестов
├── crates/rvb-net/             WebSocket Host/Client, протокол, 25 тестов
├── scenarios/iron-harbor.json  встроенный сценарий (все 23 утилиты открыты)
├── scenarios/campaign/         все 12 JSON: CampaignMeta, required_tools, briefing, background_traffic
├── src/                        Stage 3 рабочий стол: окна, xterm.js, Builder, граф, SIEM
├── src-tauri/                  Tauri v2: AppState сессии, IPC, tutorial hints
├── scripts/run-demo.ps1        ASCII-безопасный запуск embedded debug-сборки
├── scripts/smoke-network.mjs    E2E-смоук двух реальных окон (HOST/JOIN, WebSocket)
├── docs/                       ARCHITECTURE, COMMAND_MODEL, STAGE-1..7, CAMPAIGN, screenshots/
├── Cargo.toml                  workspace: rvb-core, rvb-live, rvb-net, src-tauri
└── package.json                Vite, React, Tailwind, Zustand, xterm.js
```

Полное дерево и зоны ответственности модулей — в
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#3-структура-репозитория).

---

## Этап 2 — движок, ИИ и сеть

| Компонент | Что реализовано |
|---|---|
| `crates/rvb-core` | Все 23 утилиты из `ToolId` (13 Red + 10 Blue, включая `exfil`, `sessions`, `revoke`, `ufw`-алиас): строгие AST, канонизация, `plan_command`, `EffectIntent`, время/CPU/RAM/канал, шум и прогноз логов; кампания, фоновая рутина. `cargo test -p rvb-core`: **148 passed** (вкл. 8 campaign + 2 background). |
| `crates/rvb-live` | Детерминированный `MatchEngine` с шагом 100 мс; FIFO-очередь и резервы CPU/RAM/канала; применение эффектов, SLA-дренаж, restore 45 с и сохранение бэкдоров, honeypot, патчи, повышение прав, эксфильтрация, победы; кампанейские цели/гейт required_tools, фоновая рутина. **96 tests**. |
| ИИ | `RedAi`/`BlueAi` (FSM/поведение) со сложностями Intern/Specialist/Apt. Боты видят только `GameView` своей стороны и действуют строками через `submit_command`/`plan_command`. Red идёт «разведка → foothold → pivot → root → exfil» + шумная диверсия; Blue — SIEM/tcpdump → точечный DROP по IP атакующего → kill → patch → restore. **AI 2.0:** Red учится на DROP/honeypot, после kill меняет payload на persistence и переподнимает pivot вокруг 45-с restore; Intern Blue — alert-driven. |
| `crates/rvb-net` | `tokio-tungstenite` WebSocket: HostSession/ClientSession, 7-символьный код комнаты, Host authority, team binding, снимки `GameView`, submit/preview RPC, ping/pong, таймауты. **25 tests** на localhost. |
| Tauri | `AppState` управляет solo/host/client/кампания-сессией; solo тикает в фоновом потоке; сетевые сессии — синхронные фасады; tutorial hints считаются только по `GameView`, куратор — по `view.campaign`. **19 tests**. |

## Этап 3 — рабочий стол оператора

* **Window Manager:** перетаскивание, изменение размера, z-index/фокус, сворачивание,
  закрытие/повторное открытие из taskbar; сохранение раскладки.
* **Терминал xterm.js:** три вкладки с независимой историей, Tab-автодополнение
  утилит/флагов/известных путей, ↑↓-история, курсорное редактирование строки
  (←/→, Home/End, Delete, Ctrl+A/E/K), Ctrl+L, цветной вывод и реальная
  отправка команд в движок; ошибки валидатора показываются с подсказкой.
* **Конструктор команд:** каталог утилит по сторонам, модалка с чекбоксами/полями
  в каноническом порядке, описания, ручной ввод аргументов и целей, live-команда,
  «В терминал», «Проверить» (`preview_command`), «Выполнить» (`submit_command`).
* **Карта сети:** SVG-граф из `view.nodes`/`view.links`, туман войны Red, цвета
  статусов Blue, аномалии, выбор узла, drag/zoom, pivot-рёбра.
* **SIEM:** фильтры по уровню/узлу/каналу, критичные алерты, операции и очередь
  задач, firewall-правила.
* **Цели, заметки, наставник:** контракт Red / директива Blue, локальные заметки,
  включаемый «Ассистент-наставник» с подсказками `get_tutorial_hint` и подсветкой
  утилиты; аргументы за игрока не вводятся.
* **Режимы:** SOLO Red/Blue (сложность), HOST (код комнаты + endpoint), JOIN
  (URL + код), экран результата, выход в меню. Всё — только реальный Tauri IPC;
  без Tauri показывается offline-баннер без моков.

Скриншоты реального embedded-билда: [лобби](docs/screenshots/stage3-lobby.png),
[solo-матч и терминал](docs/screenshots/stage3-solo.png),
[Конструктор команд](docs/screenshots/stage3-builder.png),
[Red-хост](docs/screenshots/stage3-multiplayer-host.png),
[Blue-клиент](docs/screenshots/stage3-multiplayer-client.png) в реальном
двухоконном WebSocket-матче и [лобби 1280×800](docs/screenshots/stage3-1280x800.png).

Подробный отчёт: [STAGE-3.md](docs/STAGE-3.md) (компоненты, горячие клавиши,
CDP-smoke, ограничения).

## Итерация 4 — AI 2.0 и оптимизация

* **AI 2.0:** Red учится на собственных RedConsole-логах (DROP/honeypot → больше
  не долбит заблокированный узел), после kill/clean-restore использует
  `--payload persistence`, а при восстановлении узла Blue выжидает окно 45-с
  restore и переподнимает pivot. Intern Blue — alert-driven (не замечает тихую
  компромиссацию без следов/бэкдора); Specialist/Apt реагируют на статус.
* **Результат:** Apt Red честно побеждает Intern Blue за **297.1 с**
  (`MainObjectiveCompleted`, integrity 100, 14 Red / 2 Blue job, без firewall и
  известных атакующих); остальные 8 пар AI-vs-AI — `Blue/TimeExpired`. Red
  против пассивного Blue проходит за 132.1 / 268.1 / 297.1 с (Intern /
  Specialist / Apt).
* **Оптимизация:** Terser + vendor-split + `React.lazy` для вторичных окон и
  курсорное редактирование xterm. Eager JS: **749.9 КБ / 206.6 КБ gzip** вместо
  1 406.1 КБ / 284.6 КБ gzip (−46.7% raw, −27.4% gzip); CSS 60.7 КБ / 13.0 КБ
  gzip; ленивые окна 26.3 КБ / 8.9 КБ gzip не грузятся на старте. После
  кампании, фонового трафика и man-страниц eager JS — 776.1 КБ / 213.2 КБ gzip
  (см. [STAGE-6.md](docs/STAGE-6.md)).

Подробно: [STAGE-4.md](docs/STAGE-4.md).
## Сюжетный режим — 12 миссий + бонус «Личность» (3 миссии)

В лобби — вкладка **«КАМПАНИЯ»**: ветки Red «Операция „Тихий Прилив“» и Blue
«Протокол „Волнорез“», по 6 миссий, брифинг куратора, [NEW], обязательные шаги,
открываемый арсенал, сложность AI и запуск. Сюжетная библия и полная матрица
покрытия — [CAMPAIGN.md](docs/CAMPAIGN.md), отчёт итерации —
[STAGE-6.md](docs/STAGE-6.md).

* **R1 «Внешний контур»** — тихий nmap по gateway/web-public (шум ≤ 59, только
  nmap).
* **R2 «Инъекция и взлом»** — sqlmap → nmap -T1 → hydra → exploit; цель —
  GainAccess User на gateway. Победа не засчитается без всех шагов.
* **R3 «Слепая зона и туннели»** — стартовый foothold на web-public; chisel + ssh
  открывают DMZ, затем nmap -T1, hydra и exploit по jump-01.
* **R4 «Призрак в ядре»** — linpeas → sudo → shred → rm на gateway (root и
  зачистка следов).
* **R5 «Удар по инфраструктуре»** — dd по mail-relay + forkbomb по backup-vault,
  затем root и exfil с db-internal.
* **R6 «Железная Гавань»** — 13 минут, Apt Blue, весь Red-арсенал; финальный
  экзамен без обязательного чек-листа.
* **B1–B5** — iptables/ufw → tcpdump/ps/kill → patch → honeypot → restore;
  B6 «Шторм в Гавани» — 13 минут, Apt Red, весь Blue-арсенал.
* **Бонус «Личность» (3 миссии вне базовой кампании):** Red «перехват сессии»,
  Blue «аномалии входа» и Blue Apt «Перехват сессий» осваивают sessions/revoke;
  прогресс отдельный (`rvb.bonus.identity.v1`), базовые 12 миссий и 21/21 не меняются.
* **Гейтинг арсенала:** оператору доступны только unlocked_tools миссии
  (Конструктор, Tab, help); AI-противник сохраняет полный набор. Заблокированная
  команда — tool_not_unlocked. Арсенал накопительный; R6/B6 открывают все
  13 Red-утилит и 10 Blue-утилит; ещё 2 Blue-утилиты (sessions/revoke) — в бонусе «Личность».
* **Гейт победы:** для Red R1–R5 победа по main-цели не завершает матч, пока не
  применены все required_tools; для Blue освоение = победа + required_tools.
  R6/B6 — победа = освоение; прогресс хранится в localStorage rvb.campaign.v1.
* **Сюжетные события:** первое применение каждой из 23 утилит, закрытие
  required-шагов и GainAccess дают реплики куратора в RedConsole/SIEM.
* **Фоновая рутина:** у каждого сценария (включая обычный Iron Harbor) — 2
  собственных правила фонового трафика (netflow, cron, nginx, backup,
  healthcheck…), INFO, без IP атакующего; Blue AI игнорирует. В SIEM — бейдж
  ФОН, приглушение, счётчик и кнопка «Скрыть фон»; в RedConsole — INFO-строки.
  Около 22–29 событий на сторону за матч — реалистично и не топит журнал.
* **Man-страницы:** в терминале nmap help, nmap man, man nmap, help nmap,
  nmap --help / -h — синтаксис, все флаги и параметры, значения по умолчанию,
  пример, статус в текущем матче. Строятся из BuilderSpec; не submit, не
  засчитываются как применение и не обходят гейт. Закрытая утилита показывает
  документацию с пометкой tool_not_unlocked.
* **Черновики Конструктора:** значения полей и последняя утилита сохраняются
  локально per-match; закрыли модалку/окно или перезагрузили WebView — при
  повторном открытии утилита и команда на месте; новый матч чистый.
* **Автопрокрутка SIEM:** хронологический порядок (старое сверху, новое снизу),
  автоматическое следование вниз, пауза пока курсор в окне логов и
  возобновление при уходе курсора; ручной чекбокс и индикатор состояния.

## Итерация 8 — разбор полётов, отмена задач, аварийный air-gap

* **Post-Mortem & Cyber Kill Chain:** после финала в <code>GameView.report</code>
  приходит <code>MatchReport</code> (только после <code>result</code>; в сети —
  в финальном Snapshot). Это единая хронология Red и Blue с актёрами, каналами,
  тегами БЛЕФ/DROP/HONEYPOT/EXFIL/AIR-GAP/ОТМЕНА и скрытыми Forensic-записями,
  раскрытые главная и отвлекающие цели Red (для Blue — снятие тумана войны),
  SVG-график целостности по времени и оценка оператора S/A/B/C. Red оценивается
  по времени (45%) и шуму (55%), Blue — Split Rating 55% resilience (net-потеря от атаки) + 25% discipline (self-inflicted SLA) + 20% survival (Stage 12); поражение ограничивает оценку C. В экране итогов —
  кнопка **«Разбор полётов»** с бейджем оценки; экран поддерживает фильтры
  Все/Red/Blue, показ фона, скрытие forensic и возврат по Esc. Подробности —
  [STAGE-8.md](docs/STAGE-8.md).
* **Отмена задач:** в «Операции → Очередь задач» у активной задачи есть кнопка
  «Отменить»; в терминале Ctrl+C при пустой строке отменяет последнюю активную
  задачу (сначала Running, иначе Queued), а при набранной строке по-прежнему
  очищает её. Очередная задача отменяется без следа и без траты ресурсов;
  запущенная — мгновенно освобождает CPU/RAM/канал, не применяет завершающий
  эффект и оставляет след: SIEM Warning при шуме ≥ 35 (атакующий IP попадает в
  known_attackers) либо скрытый Forensic-пакет для tcpdump при тихом запуске.
  Следующая задача очереди запускается сразу; restore прервать нельзя
  (JobNotCancellable). Работает в solo/кампании/сети через один RPC
  CancelJobRequest/Response.
* **Emergency Air-Gap:** Blue в «Карте сети → детали узла» для Online/Compromised
  узла нажимает «Перерезать кабель · AIR-GAP» и подтверждает. Узел мгновенно
  становится Isolated: вес узла сразу вычитается из целостности, все активные и
  ожидающие задачи обеих сторон по этому узлу отменяются без завершающих
  эффектов (эксфильтрация не проходит), Red access и pivot через узел
  разрываются, новые атаки и обычные Blue-действия по узлу запрещены. Возврат —
  только через restore (45 с, Restoring → Online; без --clean-backdoors
  выжившие закладки могут вернуть Red доступ). Повторный air-gap отклоняется.
  В сети — RPC AirgapRequest/Response; Blue AI кнопкой не пользуется. UI
  показывает блок «Узел изолирован» с подсказкой restore.
* Подробный отчёт, формулы, ограничения и результаты проверки — [STAGE-8.md](docs/STAGE-8.md).

## Итерация 9 — Honey-Creds: фейковый дамп и учётка-приманка

* **Что делает Blue:** в Конструкторе у honeypot появился режим **--canary ·
  Honey-Creds** (или команда <code>honeypot --canary --node web-public</code> /
  <code>mail-relay</code>). На выбранном узле появляется фейковый дамп
  базы <code>clients_dump_fake.sql</code> (Confidential, 2.4 МБ) с учётной
  записью-приманкой <code>admin_backup : Winter2026!</code>, нацеленной на вход
  <code>db-internal</code>. В «Карте сети» Blue видит бейдж CANARY, логин/пароль
  и статус приманки; Red в своём view видит обычный файл — метаданные canary
  вырезаются из team-filtered проекции.
* **Что делает Red (ловушка):** <code>linpeas --node &lt;узел&gt;</code>
  показывает путь; <code>exfil --node &lt;узел&gt; --file &lt;путь&gt;</code>
  выгружает дамп и печатает в RedConsole его содержимое:
  <code>admin_backup : Winter2026!</code> и подсказку проверить
  <code>hydra -l admin_backup ... db-internal</code>. Сам exfil Blue-алерта не
  поднимает.
* **Срабатывание:** любая hydra-попытка с логином <code>admin_backup</code> на
  <code>db-internal</code> (SSH/22) не даёт доступа и не создаёт reverse shell;
  в SIEM — Critical-алерт **«Попытка входа по скомпрометированной приманке»**
  (source canary, с логином, IP атакующего и путём приманки), а для origin
  мгновенно ставится точечный DROP (все TCP) на узел-источник и db-internal,
  отзываются Red access/pivot на обоих, активные Red-задачи по источнику
  отменяются, ресурсы освобождаются. Файл помечается «СРАБОТАЛА»; Red получает
  «ВХОД ОТКЛОНЁН… трафик заблокирован межсетевым экраном Blue». SLA не
  затрагивается. На других узлах логин admin_backup просто неверен (без
  алерта/бана/trigger); обычный hydra с другим логином работает как раньше.
* **Находки:** Blue-наставник предлагает Honey-Creds, когда все CVE закрыты и
  honeypot доступен; man-страница honeypot описывает оба режима; Post-Mortem
  получает теги ПРИМАНКА/БАН. В кампании режим доступен с открытия honeypot
  (B4–B6); число утилит — 23 (13 Red + 10 Blue).
* Подробности, ограничения (фиксированные креды; ловушка ловит логин, а не пароль),
  тесты и проверка — [STAGE-9.md](docs/STAGE-9.md).

## Итерация 10 — «Синий туман» (Evidence → NodeBelief, FogMode)

* **FogMode:** в новых матчах с человеком-Blue — <code>Standard</code>; галочка
  «Режим тренировки · открытая карта» в SOLO (Blue) и КАМПАНИИ (Blue-ветка)
  возвращает прежнюю прозрачную карту. HOST/JOIN — всегда <code>Standard</code>
  без переключателя. Blue AI пока остаётся в <code>Training</code>.
* **Улики → оценка:** в <code>GameState</code> копятся <code>Evidence</code>
  (SIEM warning/critical от Red, honeypot, canary, <code>ps</code>,
  <code>tcpdump</code>; вес, log_ids, actor_ip, is_redacted). Из них
  детерминированно собирается <code>NodeBelief</code>: <code>no_data</code> /
  <code>suspected { confidence, evidence_ids }</code> / <code>confirmed</code>
  (порог 80 или прямая улика ps/tcpdump/honeypot/canary).
* **Что видит Blue в Standard:** скрытый Compromised маскируется под Online, а
  процессы/backdoors пусты, пока узел не Confirmed. В карте сети — тон
  «НЕТ ДАННЫХ / ПОДОЗРЕНИЕ N% / ПОДТВЕРЖДЁН», в drawer — секция «ОЦЕНКА BLUE ·
  STANDARD FOG» с confidence, уликами E# и пояснением; после Confirmed
  раскрывается истинный статус и процессы.
* **Fog-safe команды:** <code>kill</code> в Standard не проверяет PID на этапе
  планирования (принимается, тратит время/ресурсы, при отсутствии — нейтральный
  отчёт «подходящая сессия не найдена»); <code>ps</code>-preview не показывает
  процессы; <code>restore</code> по Online разрешён как холостой откат —
  <code>self_inflicted_sla +10</code>, улики по узлу <code>is_redacted</code>,
  связанные логи скрываются из live Blue-view, <code>known_attackers</code>
  пересчитываются. Restore реального Compromised тоже затирает улики, но без
  idle-штрафа.
* **Наставник:** в Standard Blue-подсказки основаны на belief: подозрение →
  tcpdump/ps (не слепой restore!), Confirmed → kill/restore; NoData → активная
  разведка/ловушки. В Training — старые подсказки.
* Подробности, веса улик, тесты и ограничения (это только Stage 10: инциденты,
  containment, ScenarioBlueprint, 23 утилиты и BotProfile — дальше) —
  [STAGE-10.md](docs/STAGE-10.md).

## Итерация 11 — потоковые инциденты и плановый скан подрядчика

* **Milestone-телеметрия (Standard fog):** у Running-задач появляются
  <code>emitted_milestones</code> (25/50/75%). Шумный Red-джоб пишет SIEM
  Warning source <code>progress</code> + Evidence <code>Telemetry</code> вес 5;
  тихий — Forensic (раскрывает tcpdump); Blue-джоб — SIEM Info. Training
  сохраняет прежний пакетный поток. После завершения — ровно три milestone-лога,
  без дублей.
* **Инциденты:** <code>Incident</code> с <code>status</code> (new →
  investigating → closed / false_positive), <code>kind</code>, узлом/IP,
  <code>count</code> ×N и <code>evidence_ids</code>. Улики/алерты одного
  узла+IP схлопываются в одну карточку; FalsePositive ретрактит улики
  (<code>is_retracted</code>), убирает их из NodeBelief и known_attackers;
  снятие FP возвращает. В Training карточки строятся по SIEM-алертам без
  Evidence. RPC <code>update_incident_status(team, id, status)</code> — только
  Blue, без CPU/времени, работает в solo/host/client (WebSocket
  <code>UpdateIncidentStatusRequest/Response</code>) и через Tauri.
* **UI:** в SIEM над потоком — лента <code>IncidentCards</code> (×N, узел, IP,
  интервал, E#, статус-бейдж) с кнопками «Взять в работу», «Закрыть»,
  «FalsePositive», «Переоткрыть». После FP belief узла — NoData; карточка
  остаётся с FALSE POSITIVE.
* **Inject «Плановый скан подрядчика»:** в <code>iron-harbor.json</code> —
  198.51.100.23 → web-public, 04:00, 20 с. В Standard: в 0:00 SIEM Info
  contractor-schedule (контракт, окно, «FalsePositive, не блокировать IP»); в
  240 с — Warning-скан, похожий на обычный алерт, Evidence
  <code>ContractorScan</code> 25 и Alert-инцидент; в 260 с — info-завершение и
  count+1. FalsePositive бесплатен. Первое iptables/ufw DROP/REJECT на IP
  подрядчика → <code>self_inflicted_sla +15</code> (integrity 100→85), лог
  SELF-INFLICTED SLA; повторно за тот же IP не штрафует. Training инжект не
  исполняет.
* Подробности, RPC, тесты (321) и ограничения — [STAGE-11.md](docs/STAGE-11.md).

## Итерация 12 — containment-победа, IntegrityLedger и split rating

* **ContainmentState:** <code>first_confirmed_at</code> (первый Confirmed-узел,
  ps/tcpdump/canary/honeypot или Critical-алерт), <code>threat_seen</code>
  (реальный доступ/Compromised), <code>clean_since</code>, окно
  <code>window_secs = 40</code>. После подтверждённой угрозы и 40 секунд
  «чистоты» (нет Compromised/Restoring, <code>red.access</code> пуст, нет
  активных Red-задач) Blue побеждает с
  <code>VictoryReason::ThreatContained</code>. Голый шумный скан без
  компрометации победы не даёт. Работает только в Standard fog; Training
  сохраняет прежние исходы. В TopBar — живой чип
  «УДЕРЖАНИЕ · УГРОЗА АКТИВНА» / «УДЕРЖАНИЕ Nс».
* **IntegrityLedger:** каждое движение целостности атрибутировано:
  <code>AttackerOutage</code> (простой Down/Restoring/Isolated, включая
  air-gap/restore), <code>AttackerRecovery</code> (возврат узлов в Online),
  <code>SelfInflictedSla</code> (idle-откат 10, бан подрядчика 15, SLA-дренаж
  firewall). Идёт в <code>GameState</code>/<code>GameView</code> и
  <code>MatchReport</code>; идентичность 100 − outage + recovery − self
  выполняется до clamp; записи с временем/очками/причиной.
* **Split rating:** <code>RatingSplit</code> и Blue-рейтинг 55% resilience
  (net-потеря от атаки) + 25% discipline (self-inflicted SLA) + 20% survival
  вместо единого SLA-штрафа; Red-рейтинг прежний. В отчёте — metrics
  attacker_outage/attacker_recovery/self_inflicted/resilience/discipline и
  секция PostMortem «INTEGRITYLEDGER · АТРИБУЦИЯ ЦЕЛОСТНОСТИ» с формулой,
  тремя карточками, split-строкой и журналом записей.
* Тесты: **326** (core 153, live 124, net 27, desktop 22), включая 5 новых
  Stage 12: ThreatContained ровно через 40 с, рестарт clean при новой
  Red-задаче, Critical-алерт без реальной угрозы, ledger-атрибуция air-gap/
  restore/idle и split-рейтинг, Training-совместимость. CDP: active/clean чип
  и PostMortem ledger-панель. Подробности — [STAGE-12.md](docs/STAGE-12.md).

## Итерация 13 — ScenarioBlueprint: архетипы смены, EngineModifiers, seeded-инъекты

* **ScenarioBlueprint** (<code>model/blueprint.rs</code>):
  <code>ScenarioBlueprint::new(archetype, seed).compile()</code> через
  <code>StdRng::seed_from_u64(seed)</code> даёт байт-идентичный
  <code>ScenarioDefinition</code>; <code>BlueprintInfo</code> идёт в
  GameState/GameView. 4 архетипа смены поверх Iron Harbor: <b>Периметр</b>
  (базовые тайминги), <b>Ночная смена</b> (telemetry delay 1.2–3.2 с, фон
  урезан), <b>Старый бэкап</b> (restore 60–90 с, data loss SLA 5–15,
  require_live_backup), <b>День подрядчика</b> (два seeded-скана подрядчика).
  Seed сдвигает окна инъектов; канонический iron-harbor.json не изменён.
* **EngineModifiers** <code>{telemetry_delay_ms, restore_duration_sec,
  restore_data_loss_sla, require_live_backup}</code>, default <code>{0,45,0,false}</code>:
  * telemetry delay сдвигает due-время milestone-логов/Telemetry-улик;
  * restore_duration_sec задаёт длительность restore в планировщике и логах;
  * restore_data_loss_sla — разовый self-inflicted штраф при завершении
    Blue-restore (в ledger SelfInflictedSla);
  * require_live_backup — restore невозможен с
    <code>BackupVaultUnavailable</code>, пока <code>backup-vault</code> не
    Online; backup-vault восстанавливается автономно через
    restore_duration_sec (Down/Compromised/Isolated), очищая backdoors/доступ
    Red; Restoring не прерывается.
* **UI/IPC:** в Solo-лобби — select архетипа (по умолчанию «Канон») + seed;
  <code>start_solo(..., blueprint?)</code> → <code>start_solo_blueprint</code>;
  TopBar-чип «BLUEPRINT · СТАРЫЙ БЭКАП · 777» с data-атрибутами и подсказкой
  модификаторов. Blueprint — только Solo; host/join/кампания — канон.
* Тесты: **336** (core 158, live 128, net 27, desktop 23), включая seeded
  детерминизм всех архетипов, restore duration/data loss, live-backup gate +
  автономный vault, telemetry delay, blueprint start в Tauri. CDP: выбор
  «Старый бэкап»/777, view.blueprint/modifiers и chip; air-gap backup-vault →
  preview restore вернул backup_vault_unavailable. Подробности —
  [STAGE-13.md](docs/STAGE-13.md).

## Итерация 14 — spoof-log, BotProfile-паспорта, 23 инструмента, бонус «Личность»

* **BotProfile (Variant A):** <code>BotProfile { team, difficulty, name,
  summary, noise_tolerance, bluff_probability, persistence_priority,
  paranoia_threshold, tool_weights }</code>; шесть паспортов: Red
  Script-Bot v4 / LockBit-Sim / APT-41, Blue Дежурный L1 / Параноик /
  Threat Hunter. <code>GameView.opponent_profile</code> отдаётся в Solo/Campaign;
  в Solo-лобби блок «Паспорт противника» показывает имя, summary и живые
  коэффициенты. Числа управляют behavior-деревьями RedAi/BlueAi (Stage 24:
  темп/шум, блеф, настойчивость, паранойя, tool_weights; сырые числа скрыты,
  summary описывает реальные действия).
* **Anti-forensics spoof-log:** <code>shred ... --spoof-ip &lt;internal-ip&gt;</code>
  (только внутренний IP узла; нужен foothold User) переписывает свежие
  (≤120 с) Red-логи узла: <code>actor_ip</code> и текст → fake-IP, и создаёт
  ложное Warning Evidence (Alert 25, is_spoofed, не сериализуется) на
  внутренний узел; belief → Suspected 25, containment не стартует.
  <code>tcpdump</code> (fake-узел/host fake-IP/раскрытые forensic/без фильтра)
  ретрактит подмену и создаёт <code>Evidence::CounterProof</code> (actor
  real origin, weight 0) → confidence fake-IP = 0. DROP/REJECT fake-IP до
  опровержения → <code>self_inflicted_sla +15</code> (SPOOF_FALSE_BAN_SELF_SLA,
  один раз на IP); после tcpdump — штрафа нет. Добавлено
  <code>LogEntry.actor_ip</code>.
* **exfil_bytes_per_sec:** новый <code>EngineModifiers.exfil_bytes_per_sec</code>
  (default 18 432): duration = ceil(size / rate), clamp 1..=600; main-файл
  184 320 Б остаётся 10 с; при 36 864 Б/с — 5 с. Валидация 256..=10 000 000;
  TopBar/summary показывают отклонение от default.
* **23 инструмента — sessions / revoke (Blue, семейство «Личность»):**
  <code>ToolId::ALL = 23</code>. <code>sessions [--node &lt;id&gt;]</code>
  перечисляет активные/подозрительные сессии и backdoors; Warning по узлу
  (source sessions) даёт ProcessSeen 85 → Confirmed/Incident ProcessSeen;
  чистый узел — Info без улик. <code>revoke --node &lt;id&gt; --session &lt;pid&gt;</code>
  завершает подозрительную сессию; reverse shell без Root/backdoor снимает
  Red access/pivots и возвращает Online; неизвестный PID — нейтрально; на ID
  backdoor — Warning с подсказкой restore --clean-backdoors. sessions помечает
  каждый backdoor той же подсказкой. Стандартные режимы открывают все 23;
  базовая кампания учит 21 (B6/R6 — 21, прогресс 21/21), бонус «Личность» добавляет sessions/revoke → всего 23 (13 Red + 10 Blue).
* **Бонусный модуль «Личность»:** отдельные 3 миссии — Red «перехват сессии»,
  Blue «аномалии входа», Blue Apt «Перехват сессий» (telemetry_delay 1000).
  <code>bonus_missions()/bonus_scenario()</code>, Tauri
  <code>get_bonus_catalog/start_bonus_mission</code> (Blue → Standard, Red →
  Training). В лобби-вкладке «Кампания» — отдельная секция
  <code>data-bonus-module</code>; прогресс модуля — отдельно
  <code>rvb.bonus.identity.v1</code> (не rvb.campaign.v1), бейдж «ОСВОЕНО n/3 ·
  +2 · sessions / revoke», после 3/3 — «МАСТЕР · +2 · sessions / revoke»;
  карточки «ОСВОЕНО»/«Повторить». <code>campaign_catalog</code> остаётся 12,
  <code>unlocks=[Sessions,Revoke]</code>.
* **Полировочный спринт:** backdoor-подсказки в sessions/revoke; CounterProof
  автоматически переводит связанный Incident в FalsePositive с заметкой
  «Опровергнуто: CounterProof (истинный источник <real_ip>)» (IncidentCards +
  блок «Контрдоказательство · CounterProof» в drawer узла); CommandBuilder —
  карточки sessions/revoke в группе «Идентичность / Реагирование»; убран
  дубль tcpdump в весах и лишний enable_ai в start_solo_blueprint.
* Тесты: **348** (core 161, live 136, net 27, desktop 24): stage14_spoof (5),
  stage14_tools (3), core stage14_identity (3), Tauri bonus-persona-тест,
  обновлённые campaign/stage2_commands под 23 утилиты (базовые 21 + бонусные 2). CDP:
  паспорта «Параноик»/«LockBit-Sim»; карточка «Личность» с 3 миссиями; старт
  bonus-persona-blue → view/sessions/revoke preview (tool sessions/revoke,
  dur 2), fog standard, campaign null. Подробности — [STAGE-14.md](docs/STAGE-14.md).
* **Осталось:** полноценная модель
  учёток/MFA/lockout, новые топологические архетипы, «Окно изменений»,
  «Тихий четверг», PvP-сиды, ветвление кампании, Post-Mortem 2.0.

## Итерация 15 — иммерсивный fullscreen и досрочная победа Blue-кампании

* **Полный экран без рамок по умолчанию:** <code>tauri.conf.json</code>
  <code>fullscreen:true</code> + <code>decorations:false</code>; setup
  дополнительно применяет <code>set_fullscreen(true)</code>/
  <code>set_decorations(false)</code>. В HUD — кнопка
  <code>data-fullscreen-toggle</code> и <b>F11</b> (нативные команды
  <code>toggle_fullscreen/get_fullscreen</code>; в браузере — DOM fallback).
  HUD-шапка — <code>data-tauri-drag-region</code> для windowed-режима; в футере
  лобби — <b>«Выйти из приложения»</b> (<code>quit_app</code>, т.к. нативной
  рамки/крестика нет). Проверено CDP+Win32: 1707×960 = экран, style
  0x14000000 без caption/thickframe, rect (0,0)–(1707,960); F11 переключает
  true ↔ false (1440×900); quit завершает процесс.
* **Blue-кампания завершается сразу по выполнении чек-листа:** новый
  <code>VictoryReason::BlueObjectivesCompleted</code>; в
  <code>finish_if_needed</code> при branch=Blue, непустых
  <code>required_tools</code> и <code>required_tools_done()</code> — немедленная
  победа Blue вместо ожидания 780 с. B6 (пустой чек-лист, финальный экзамен)
  не автопобеждает на t=0; solo/бонус/сеть/Red-кампания не затронуты. UI:
  <code>VICTORY_REASON_TEXT.blue_objectives_completed</code> и пояснение в
  ResultOverlay. B1-тест теперь проверяет немедленный <code>is_finished()</code>
  и <code>BlueObjectivesCompleted</code>; B6-тест — <code>!is_finished()</code>
  на старте. Все 8 campaign-тестов и 348 тестов проходят.
* Артефакт: exe <b>22 099 456 Б</b>, 21.12.2026 15:29:56, SHA-256
  <b>16F3B1F93B6A7DAAD67D252C799431F96BF8299A07447497EB8AED4B0B8F35EF</b>;
  UI 62 модуля, JS 841.3/230.6 КБ gzip, CSS 68.5/14.2; smoke 24/24.
  Подробности — [STAGE-15.md](docs/STAGE-15.md).

## Итерация 16 — «Передняя дверь» (P0 из ENTRY-AUDIT)

* **Цель всегда видна:** при старте нового матча автооткрываются «Цели»;
  под TopBar — закреплённая <code>GoalStrip</code> («Цель: … · Текущий шаг:
  …») для Red (обязательные шаги/recon/доступ/файл) и Blue (чек-лист →
  удержание 40 с / инциденты / подозрения). В ObjectivesWindow Red-главная
  цель выше брифинга; Blue получил блок «Условия победы» (containment 40 с,
  таймер, чек-лист, целостность 0%); Standard-fog сводка «Подтверждено /
  Подозрение / Нет данных» вместо «Затронуто: 0».
* **R1 — передняя дверь:** пустой прогресс → сразу вкладка «Кампания»; R1 с
  бейджем «РЕКОМЕНДУЕТСЯ ДЛЯ СТАРТА»; прогресс «Освоено N/12 · следующая…»;
  бонус «Личность» — свёрнутый аккордеон; CampaignPanel: сводка → fog →
  CTA → брифинг, CTA видна на 1366×768 без скролла (bottom 665).
* **Solo чистый:** сторона, сложность, одна строка сводки, CTA; паспорт (без
  сырых чисел, честный passive-портрет), Archetype+Seed и тренировка — под
  «Дополнительные параметры смены». Подпись Training честная.
* **Рематч и следование:** gameStore хранит полный <code>matchConfig</code>
  (mode/team/difficulty/fog/blueprint/scenarioId/isBonus/missionId);
  rematch повторяет те же условия; в кампании — primary «Следующая миссия →
  B2»; веса рейтинга 55/25/20, ledger (холостой 10, подрядчик 15, spoof 15,
  data loss 5–15), report survival по reason, toolManual 23, restore с
  модификаторами/Online-откатом, «оценка по уликам» вместо «полной карты».
* **Наставник в 2 клика:** «Вставить пример в терминал» (sendToTerminal, Enter
  у игрока) + автосворачивание в чип после первой принятой команды;
  hintSignature включает belief/evidence/incidents/containment.
* **SIEM:** вкладки «Инциденты (N)» / «Поток логов»; локализованные статусы
  Новый/В работе/Закрыт/Ложное срабатывание; легенда FP; ПОДРЯДЧИК; счётчик
  отозванных улик; убран «status RPC…»; кнопки 26 px.
* Проверка: 348 тестов, fmt/clippy чисты; smoke 24/24 (после перезапуска);
  CDP — fresh default campaign/R1/CTA 1366×768, Solo spoiler, R1 auto-goals +
  GoalStrip, Blue B1 victory conditions + belief summary, SIEM tabs, mentor
  insert+Enter+collapse, B1 early win → next B2 / Blue Standard rematch.
  Сборка: exe 22 105 600 Б, 21.12.2026 16:29:31, SHA-256
  <b>4B59F3B68B35372BE1B2EFFFD23B428ACDE9E2628B8C1E500C3E2E3A8D6EAC60</b>;
  UI 63 модуля, JS 855.2/234.5 КБ gzip, CSS 68.7/14.2. Подробности —
  [STAGE-16.md](docs/STAGE-16.md).
* **Не входило:** «Дебютная смена»/onboarding-фаннел, preview-последствия
  restore, UI-масштаб, карточки первого контакта, Полигон (Stage 21), PostMortem 2.0; behavior-деревья BotProfile реализованы в Stage 24.

## Итерация 17 — P1/P2-спринт ENTRY-AUDIT: наставник, разбор, доступность, FP-Undo

* **P1 первый матч:** чек-лист «Цели открыты → Команда принята → Разбор
  открыт» (data-onboarding-checklist) с «Пропустить» → rvb.onboarding.v1;
  наставник — «Док слева/справа» (data-mentor-dock-toggle, rvb.mentor.dock.v1);
  первый Blue fog-хинт — «цель + 3 шага»; reportViewed из PostMortem.
* **P1 restore preview:** для restore показаны фактические секунды из
  modifiers, data loss SLA, судьба backdoors, затирание улик/known_attackers,
  риск холостого Online-отката −10 и require_live_backup. Training-подписи
  честные.
* **P1 после матча:** primary — «Следующая миссия →» (кампания-победа),
  «Разбор полётов» (поражение/первый матч/финал ветки), иначе rematch;
  PostMortem сверху — «Короткий разбор» (3 ключевых момента + 1 урок),
  ledger свёрнут в «Подробнее». 
* **P1 доступность:** eyebrow 10px, chip 10px, text-mist/55–70 → /85,
  кнопки инцидентов 28px; масштаб UI 100/115/130% (Компактный/115/Крупный,
  rvb.uiScale.v1, CSS zoom с компенсацией viewport); 115%/130% проверены
  скриншотом, CTA 1366×768 остаётся видимой.
* **FP:** inline-подтверждение «Ложное срабатывание», Undo «Отменить FP → В
  работе», отозванные E# списком; ручной FP больше не переоткрывается новым
  шумом (новое событие = новый инцидент; contractor-поведение сохранено).
* **P2:** offline/error открывает лобби с диагностикой и не закрывается
  X/Esc/фоном. В online-idle X/Esc/клик по фону закрывают меню (возврат —
  кнопка «МЕНЮ» в HUD); исправлено в Stage 25.
* Проверка: 348 тестов, fmt/clippy; smoke 24/24 (повтор после разового
  таймаута); CDP — onboarding 1→2, restore preview, Blue B1 win → короткий
  разбор, FP sticky → Undo → evidence restored, idle Esc, 115/130% scale.
  Сборка: exe 22 109 184 Б, 21.12.2026 17:02:31, SHA-256
  6BDDC82BE001695BCC21E6021C7B3C1253290795C72B5EFC06E6368F9FFAF850; UI 64
  модуля, JS 865.7/237.5 КБ gzip, CSS 69.3/14.3. Подробности —
  [STAGE-17.md](docs/STAGE-17.md).
* **Осталось (вне таблицы):** «Дебютная смена», Полигон (реализован в Stage 21), F1-устав/first-contact
  карточки, доковый ментор, типографический проход, PostMortem 2.0, PvP-сиды, воронка (behavior-деревья BotProfile реализованы в Stage 24).

## Итерация 18 — подготовительное время 20 с перед каждым матчем

* **Движок:** <code>MATCH_PREPARATION_SECS=20</code>,
  <code>GameState.preparation_remaining_ms</code> (serde default 0) и
  <code>GameView.preparation_remaining_ms</code>; <code>arm_preparation</code> +
  <code>advance</code>: countdown идёт первым, мир/часы/задачи/AI/фон
  заморожены, остаток delta переносится в первый тик. <code>plan_parsed</code>
  (preview/submit), <code>cancel_job</code>, <code>emergency_airgap</code>,
  <code>update_incident_status</code> отклоняют ввод «Подготовка к матчу:
  осталось N с…». Tauri-команды start_solo/start_campaign/
  start_bonus_mission/host_game/reset_game вызывают
  <code>AppState::arm_preparation</code> (host — в Lobby до входа клиента;
  клиент получает countdown через view).
* **UI:** полноэкранный <code>PreparationOverlay</code> (z-1500,
  data-preparation-overlay, countdown 00:20) показывает цели Red (главная +
  диверсии), Blue (директива + условия победы/containment), кампанию
  (обязательные шаги/новые утилиты) и условия смены (туман, длительность,
  целостность, модификаторы, blueprint). Перехватывает клавиатуру (кроме F11),
  удерживает фокус, блокирует глобальные Alt+1..7/Ctrl+\`; после нуля исчезает
  — автооткрытые «Цели» и GoalStrip уже на экране.
* **Проверка:** 351 тест (core 161, live 138, net 27, desktop 25) — новые
  stage18_preparation (2) и Tauri arm_preparation; fmt/clippy чисты. CDP R1:
  overlay/remaining 20/цели/условия, preview+submit → match_not_running
  «Подготовка к матчу: осталось 16 с…», elapsed=0/logs=0, countdown 15,
  затем overlay закрыт, elapsed≈1000, preview OK. Smoke PASS с новым шагом
  2b (overlay у обоих окон, фокус, таймер стоит; ждём countdown).
  Exe 22 117 888 Б, 21.12.2026 18:30:41, SHA-256
  069EA2508D547CFA91D46F834AA0AA871C0075191E035B68D329E850899A393D; UI 65
  модулей, JS 876.2/240.1 КБ gzip, CSS 69.6/14.4. Подробности —
  [STAGE-18.md](docs/STAGE-18.md).

## Итерация 19 — багфиксы аудита: ветка, чек-лист, Training, крайние случаи, подготовка

* **Кампания:** next/recommended теперь по активной ветке; строка «ВЕТКА N:
  освоено X/6 · всего Y/12 · следующая …»; бейдж «Рекомендуется для старта»
  только у первой миссии ветки (после R1 не переезжает на R2; Blue → B1).
* **Чек-лист первого матча:** шаг 3 закрывается результатом/итогами
  (reportViewed || result); при результате или смене match_id чек-лист
  автоскрывается и пишет dismissed — во второй матч не тянется.
* **Blue Training:** GoalStrip — «Удержать инфраструктуру до конца таймера»;
  подготовка и ObjectivesWindow не показывают условие 40 с/containment,
  только таймер/чек-лист/целостность и честную пометку тренировки.
* **После матча:** урок PostMortem зависит от стороны оператора; «Следующая
  миссия →» только после победы; у сетевого клиента rematch скрыт (хост
  владеет комнатой); closed-инцидент — «Переоткрыть → В работе», FP —
  «Отменить FP → В работе»; исправлена фраза resilience в report.rs.
* **Термины/фичи:** убраны containment/known_attackers/Standard fog/
  preview_command/get_* из UI-текстов; shred --spoof-ip добавлен в Builder и
  man; наставник предлагает sessions→revoke (backdoor→restore); EFFECT_LABELS
  + spoof_log/list_sessions/revoke_session.
* **Типографика:** все inline text-[Npx] <10 → 10px (320 замен, 18 файлов;
  теперь 0 объявлений <10); CTA 1366×768 видна (650–690).
* **Подготовка:** кнопка «Пропустить подготовку» (skip_preparation в
  engine/host/AppState/Tauri/IPC/store; у клиента — решает хост); overlay
  сокращён: краткая цель, «Как победить», одна строка кампании/условий,
  диверсии/модификаторы/архетип/зерно — в свёрнутом details; сырые термины
  убраны. CDP: skip → overlay закрыт <600 мс, elapsed=600, Objectives видны.
* **Проверка:** 352 теста (core 161, live 139, net 27, desktop 25), fmt/clippy;
  smoke PASS; CDP — ветка R1→R2/Blue B1, Training без 40 с, checklist
  dismissed, prep skip, CTA. Exe 22 125 568 Б, 21.12.2026 18:57:43, SHA-256
  C2210CA11A49609BC33E609AA11BF3A4E692A101FB43AF2725B1161641CA57C9; UI 65
  модулей, JS 880.7/240.7 КБ gzip, CSS 69.4/14.3. Подробности —
  [STAGE-19.md](docs/STAGE-19.md).

## Итерация 20 — согласованность логов exploit (блокировка во время задачи)

* **Причина:** plan_exploit прогнозирует успех и кураторскую историю ещё на
  постановке; если Blue за время задачи ставит DROP/патч/air-gap,
  effect_exploit завершается отказом, но finish_job публиковал сначала
  оптимистичные plan.logs, затем фактический отказ и всё равно засчитывал
  инструмент/чек-лист R2 (куратор «CVE сработала. Foothold получен»).
* **Фикс (finish_job):** при plan.tool == Exploit без фактической строки
  «успешно эксплуатирована» в result_logs все plan.logs подавляются (нет
  «получен foothold», payload, RAW/SIEM-прогноза), остаётся только фактический
  отказ/алерт ловушки; record_campaign_progress не вызывается; requested_tools
  очищается. Успешный exploit и hydra-canary работают как раньше.
* **Тесты:** stage20_exploit_consistency (2) — blocked exploit mid-job: только
  отказ, нет доступа/forensic; R2 failed required exploit: has_used(Exploit)
  false, used_tools без изменений, нет «CVE сработала», матч не завершён.
  Старый R2 gate-тест переведён на engine без Blue AI (раньше он проходил
  именно из-за ложного засчитывания заблокированного exploit). 354 теста
  (core 161, live 141, net 27, desktop 25), fmt/clippy, smoke PASS.
* **Сборка:** exe 22 126 080 Б, 21.12.2026 19:21:12, SHA-256
  78E911602DF97B5DC61499E92986CDB0BE3ABEF937C67AB88AE8614936A059FC;
  runtime совпадает. Подробности — [STAGE-20.md](docs/STAGE-20.md).

## Итерация 21 — Полигон (Песочница): конструктор сети и живой мир Red ⇄ Blue

* **Вход:** вкладка «Полигон» в меню матча → SandboxPanel. Три пресета:
  «Базовый периметр» (4 узла), «Двухсегментная сеть с пивотингом» (6 узлов,
  SSH/chisel-связи), «Укреплённый узел с ловушками» (5 узлов, DROP 22 на
  gateway и DROP 443 на web-public, honeypot 8080/8443 на web-public).
* **Конструктор:** 1–8 узлов (id, hostname, IP, роль, критичность, порты:
  номер/сервис/версия/состояние/business; CVE из каталога 6 уязвимостей с
  авто-добавлением нужного порта; файлы путь+размер; связи с requires_pivot;
  начальные правила DROP/REJECT источник/порт; honeypot-приманки).
  Схемы сохраняются в localStorage rvb.sandbox.v1 (до 12) и
  восстанавливаются после перезагрузки; «Мои сохранённые схемы» — загрузка/
  удаление. Закреплённый верхний старт (data-sandbox-quick-start-button)
  виден всегда; старт стартует за Red или Blue и **без 20-сек подготовки**.
* **Backend:** rvb-core/model/sandbox.rs (SandboxConfig, compile_sandbox,
  sandbox_presets, sandbox_cve_catalog, validate_sandbox); GameMode::Sandbox
  + GameState::is_sandbox; ScenarioDefinition::validate_sandbox (1–8 узлов,
  один gateway, вес 100, связность); AppState::start_sandbox: стартовые
  FirewallState::install + seed_honeypot, AI не включается, campaign=None
  (все 23 ToolId::ALL открыты). finish_if_needed для sandbox всегда false:
  ни 0% целостности, ни таймер, ни completed objective не завершают матч;
  result=None. Внутренний clock идёт для механик, UI таймер скрыт.
* **Red ⇄ Blue:** обе стороны разрешены в view_for/preview/submit/cancel/
  airgap/incident; switch_sandbox_team(team) меняет активную сторону, тот же
  match_id/мир. SandboxBar.tsx под HUD: «ПОЛИГОН · ПЕСОЧНИЦА», Red·атака /
  Blue·защита (data-sandbox-switch), «Сбросить стенд» (data-sandbox-reset),
  «без таймера · без поражения · ИИ выкл · 23/23 утилиты». TopBar:
  «ПОЛИГОН», «∞ без таймера», без containment/mentor; GoalStrip,
  FirstMatchChecklist, PreparationOverlay, TutorialAssistant скрыты;
  ObjectivesWindow показывает песочный гайд и видимую картину без целей.
* **История:** TerminalWindow хранит runtime-бандлы по match_id:team
  (history, buffer, cursor, draft), при переключении сохраняет/восстанавливает
  и переигрывает видимые логи стороны; CommandBuilder уже scoped по
  match_id:team. CDP: Blue draft «nmap -sS -sV » → Red → отправлен nmap →
  Red draft «hydra » → Blue draft восстановлен → Red draft и ↑-история
  восстановлены.
* **Сброс:** reset_sandbox() — новый match_id, engine из seed.initial_state,
  firewall/honeypots заново; активная сторона сохраняется; терминал
  перезапускается. CDP: новый id, jobs0/logs0/access{}, потом Blue видит
  2 правила; Rust-тест проверяет 2 honeypot.
* **Проверка:** 359 тестов (core 163, live 143, net 27, desktop 26) —
  stage21_sandbox (2) и AppState sandbox (1); fmt/clippy; smoke PASS.
  CDP: пресеты/конструктор, добавление 5-го узла и CVE-2023-44487 (порт 443
  авто), сохранение «Мой тестовый стенд» → reload → загрузка → запуск (Blue
  видит 5 узлов/CVE/правило), quick start 1366×768 (top 217/bottom 249),
  переключение и сброс, JS-ошибок нет, text-[Npx]<10 = 0 (620 объявлений).
  Exe 22 540 288 Б, 21.12.2026 20:22:35, SHA-256
  B3AC493BD0D3FC38D1DB3EDA6CA63542D2B0B2D6FE42A4140CEFF915C695CFE0; UI 67
  модулей, JS 914.2/248.6 КБ gzip, CSS 71.5/14.6. Подробности —
  [STAGE-21.md](docs/STAGE-21.md).

## Итерация 22 — терминал: вставка из конструктора в историю, структурированный вывод, итог задач

* **Вставка из Конструктора:** terminalDraft-эффект сразу добавляет строку в
  rt.history (дедуп подряд), очищает draft, рисует обычный prompt+buffer
  через redrawInput (и повторно после fitTab), не выполняет команду без
  Enter. История хранится в runtime стороны → переживает переключение
  Red ⇄ Blue, доступна стрелками ↑/↓. CDP: «В ТЕРМИНАЛ» → prompt как при
  ручном вводе → Backspace до пустого → ↑ вернул вставленную команду → Enter.
* **Структурированный вывод:** src/lib/terminalStructured.ts + интеграция в
  writeLogBatch и replayVisibleLogs. Таблицы: NMAP (ПОРТ/СЕРВИС/ВЕРСИЯ +
  CVE/СЕРВИС/ПОРТ/УРОВЕНЬ), PS AUX (PID/ПРОЦЕСС/ВЛАДЕЛЕЦ/ТИП/CPU + команды
  ↳), SESSIONS (PID/ПРОЦЕСС/ВЛАДЕЛЕЦ, backdoors, revoke, «ЧИСТО»),
  LINPEAS (ФАЙЛ/ВЛАДЕЛЕЦ/РАЗМЕР), SQLMAP (ЦЕЛЬ/LEVEL/RISK/НАХОДКИ),
  TCPDUMP (РАСКРЫТО/ОБЛАСТЬ/ИСТОЧНИКИ). Остальные утилиты — карточки с
  заголовком, бейджем УСПЕХ/ПРОВАЛ и пунктами; прогресс/фон/куратор/ids
  остаются линейными. Ширина по term.cols; ANSI-заголовки не обрезаются.
  CDP: nmap-таблицы, ps-таблица, sessions «ЧИСТО» в реальном терминале.
* **Итог задач (backend + UI):** JobOutcome { Success, Error, Failed },
  GameJob.outcome: Option; classify_job_outcome по result_logs и
  exploit_failed (ошибка = не выполнено предусловие; провал = контр-
  действие/блокировка/ловушка/патч/неверные учётки/отмена; успех = иначе,
  включая пустой результат «файлов не найдено»); отменённые → Failed.
  OperationsWindow: бейдж УСПЕХ/ОШИБКА/ПРОВАЛ (data-job-outcome-badge),
  цвета/текст «завершено · успех/ошибка/провал», «отменено · провал»,
  сводка «ИТОГИ ЗАВЕРШЁННЫХ: успех N · ошибка N · провал N».
  CDP: 3 success → сводка 3/0/0; отмена Blue tcpdump → 3/0/1, бейдж ПРОВАЛ.
* **Тесты/сборка:** 361 (core 163, live 145 — +1 stage21, +1 engine unit;
  net 27, desktop 26); fmt/clippy; smoke PASS. UI 68 модулей, JS
  924.3/252.5 КБ gzip, CSS 71.6/14.6; text<10px = 0 (622). Exe 22 564 352 Б,
  21.12.2026 21:14:45, SHA-256
  DEB47941E8B80B5ACBC043569D207D0965B0AC79B94AD7D08A7129CF0F24275B.
  Подробности — [STAGE-22.md](docs/STAGE-22.md).

## Итерация 23 — документальная разведка: exfil → Заметки, Zero Auto-Map, слепой удар по IP

* **FileIntel / типы документов:** VirtualFile.intel: Option<FileIntel> (kind:
  target / intel_valid / intel_outdated / decoy_routine; document_date;
  content_snippet); canary остаётся отдельным VirtualFile.canary. В
  iron-harbor.json на web-public, mail-relay и jump-01 добавлено 11
  нецелевых файлов: актуальные схемы/ansible/передача смены с реальными IP,
  портами, CVE и расписанием подрядчика; устаревшие 2023/2024 с пометками
  ЧЕРНОВИК/УСТАРЕЛО, старыми IP 192.168.19.x, sshd :2222, CVE-2021-41773;
  пустышки (меню, драйверы, старый access.log, лицензия). ScenarioBlueprint
  для NightShift/OldBackup/ContractorDay добавляет seed-стабильные
  shift_handover_<seed>.md (с summary_ru() текущих модификаторов) и
  network_map_<year>_seed<seed>.old; Perimeter — только канонические.
* **Zero Auto-Map и Заметки:** успешный exfil кладёт ExfilIntel в
  GameState.exfil_intel → GameView.exfil_intel только Red; KnowledgeBase
  (known_nodes/ports/vulnerabilities/files) не меняется; file.intel вырезан
  из Red NodeView. gameStore.maybeAppendExfilNotes дописывает в Notes блок
  EXFIL · <file> / Узел-источник / Дата документа / текст, сохраняя
  пользовательские записи; дедуп match_id+file_name в localStorage
  rvb.notes.exfil.v1. Canary-файлы в Notes не пишутся (срабатывает Canary
  Alert). CDP: заметка пользователя сохранена, блок 464 символа, после
  poll/reload дубля нет; терминал показывает EXFIL-карточку и «разведсводка
  ... записана в Заметки Red».
* **Blind Targeting:** GameState.red_contact_reachable_nodes (BFS по топологии
  с active pivot; без KnowledgeBase-фильтра) + resolve_red_target_blind для
  hydra/exploit/sqlmap/ssh/chisel: точный IP существующего скрытого узла
  достижимого напрямую или через активный pivot → plan разрешён; alias,
  несуществующий IP, недостижимый сегмент → TargetNotDiscovered; известный
  недостижимый → TargetUnreachable. exploit для blind-цели не требует CVE в
  KB (проверяет реальную CVE/сервис/доступ/patched); для known-узла по
  точному IP разрешает CVE, упомянутую в exfil-заметке. Preview чист; submit
  добавляет в known_nodes ТОЛЬКО цель контакта — порты/CVE/файлы остаются
  под туманом. CDP: db-internal (192.168.1.50) скрыт до submit, после submit
  появился с 0 портов/CVE/файлов; job success → User; порты всё ещё 0;
  устаревший 192.168.19.123 отклонён; known web-public с CVE из Notes —
  разрешён. В SIEM нет предварительного nmap-алерта.
* **Полигон:** SandboxFileConfig.intel_kind/content_snippet/document_date;
  в конструкторе файла — селект 4 типов, дата, textarea и кнопка «Шаблон»
  (valid — реальные узлы/порты; outdated — 14.05.2023 + 192.168.19.123 +
  sshd :2222; decoy — меню; target — текст цели). Базовый пресет содержит
  valid/outdated/decoy на web-public. CDP: 12 файловых строк, все контролы;
  шаблоны и переключение типов работают.
* **Тесты/сборка:** 368 (core 166, live 149, net 27, desktop 26), 0 failed;
  fmt/clippy; smoke PASS. Новые stage23_intel (3) и
  stage23_documentary_intel (4); старые ожидания «скрытый IP →
  TargetNotDiscovered» обновлены под новое правило. UI 68 модулей, JS
  928.9/254.2 КБ gzip, CSS 71.7/14.7; text<10px = 0 (626). Exe 22 693 376 Б,
  21.12.2026 21:54:26, SHA-256
  6A0C6553068A8C1FB3E591B1CFCDD3EBCBF3E1A984239A2B86802D3922EBCBB6.
  Подробности — [STAGE-23.md](docs/STAGE-23.md).

## Финальный релиз — Stage 24: behavior-деревья BotProfile, сверка документации, новый логотип

* **BotProfile стал исполняемым:** RedAi/BlueAi получают паспорт профиля
  (BotProfile::for_difficulty) и используют его поля в решениях, а не как
  подпись. noise_tolerance задаёт темп сканов (-T4/-T3/-T2) и потоки hydra
  (64/16/2); persistence_priority — переход на --payload persistence после
  потери foothold (Intern — никогда; Specialist/Apt — да); bluff_probability
  и tool_weights — shred --spoof-ip у APT-41, dd/forkbomb у LockBit-Sim,
  exfil документальной разведки и Blind Targeting из Заметок.
* **Red-профили:**
  * **Script-Bot v4 (Intern):** шумный T4, hydra -t 64, без бэкдоров, без
    саботажа и без ложных следов; остаётся прямолинейным новичком.
  * **LockBit-Sim (Specialist):** T3/hydra-16, persistence после kill, а при
    наличии доступа к второстепенному DMZ-узлу вне главного пути — dd или
    forkbomb по весу tool_weights (dd 80 > forkbomb 70), не бросая main.
  * **APT-41 (Apt):** тихий T2/hydra-2, persistence и выжидание restore;
    linpeas + shred --spoof-ip (высокий bluff) для ложного следа; при
    Root на DMZ выгружает актуальные документы в Заметки и бьёт по точным
    IP/CVE из них без шумного nmap; корневой exfil включается после
    сопротивления Blue.
* **Blue-профили:**
  * **Дежурный L1 (Intern):** высокий paranoia_threshold (85) — только
    Critical-алерт, явный атакующий или видимый бэкдор; Warning-подмена и
    скан подрядчика игнорируются; tcpdump, sessions, revoke, honeypot
    отсутствуют в tool_weights; патчит только атакованный узел.
  * **Параноик (Specialist):** низкий порог (15) — немедленный iptables DROP
    по первому Warning/улике, включая поддельный внутренний IP и скан
    подрядчика, без предварительного tcpdump; прямое kill и обычный restore.
  * **Threat Hunter (Apt):** сбалансированный порог (50), высокие веса
    форензики: внутреннее подозрение сначала проверяется tcpdump --node
    (CounterProof ретрактит spoof-log — фейковый IP не банится); sessions →
    revoke → restore --clean-backdoors; при затяжной атаке (>60 с) ставит
    honeypot на свободный порт DMZ; скан подрядчика распознаёт и не банит.
* **Тесты:** 378 (core 166, live 159 — +10 stage24_bot_profiles, net 27,
  desktop 26); fmt/clippy чисты. Новые тесты покрывают все характерные
  действия профилей: spoof-log и blind strike APT-41, dd-саботаж LockBit-Sim,
  отказ Intern от persistence, реакцию Параноика на Warning/spoof, tcpdump →
  CounterProof и honeypot у Threat Hunter, sessions/revoke→restore.
* **Логотип:** новый знак RED//BLUE (1254×1254) заменил прежний split-chevron:
  src-tauri/app-icon.png и весь набор src-tauri/icons (icon.ico/icns/png,
  Windows tiles, iOS/Android) перегенерированы tauri icon; BrandMark
  (HUD/лобби/таскбар) использует src/assets/red-blue-logo.png, favicon —
  /red-blue-logo.png; добавлен docs/screenshots/red-blue-logo.png.
* **Документация:** README приведён к релизу: 23 утилиты (13 Red + 10 Blue),
  кампания 12 + бонус «Личность» (3), Solo/Blueprint, Полигон, Host/Join,
  Stage 10–16 механики, Split Rating 55/25/20 и живые паспорта BotProfile.
  Добавлено оглавление, обновлены
  [STAGE-16.md](docs/STAGE-16.md) и [CAMPAIGN.md](docs/CAMPAIGN.md); отчёт —
  [STAGE-24.md](docs/STAGE-24.md). Всего 33 md-файла (README + 32 в docs/).
* **Сборка:** 69 модулей; eager JS 929.2 КБ / 254.5 КБ gzip (index 380.69/104.08,
  react 219.76/68.63, state 0.35/0.25, xterm 328.41/81.52), CSS 71.7/14.7,
  PNG логотипа 50.75 КБ; text-[Npx] <10 = 0 (626). Exe 22 943 232 Б,
  21.12.2026 22:30:55, SHA-256
  87007E2B455ACEA0010973A29308039A979343849B49F4E9CE489475C945C303; runtime-копия
  совпадает, npm run smoke:network — PASS. CDP: 3 BrandMark-изображения
  256×256 загружены, favicon /red-blue-logo.png, старые формулировки в лобби
  отсутствуют.

### Stage 25 — Хардкор / Bare Terminal и хотфикс меню режимов

* Чекбокс **«Режим хардкора (без конструктора и подсказок)»** в Solo (внутри
  «Дополнительные параметры смены») и Host; клиент наследует настройку комнаты.
  В матче отключаются Конструктор (окно, иконка, Alt+2, кнопки «Открыть в
  конструкторе»), наставник, чек-лист и авто-добавление exfil в Заметки;
  терминал xterm.js (Tab, история, man), карта, SIEM, цели и ручной блокнот
  остаются. Бейдж `HARDCORE · BARE TERMINAL`, у клиента — «Режим комнаты:
  Хардкор», плашка в ResultOverlay/PostMortem, `report.hardcore`, rematch
  сохраняет флаг через `matchConfig`.
* **Тесты:** 382 (core 167, live 159, net 28, desktop 28) — добавлены проверки
  `GameView`/`MatchReport`, `tutorial_hint → None`, наследования флага клиентом.
  fmt/clippy чисты; `npm run smoke:network` на новом release — PASS.
* **CDP/UI:** hardcore Solo и hardcore Host+Join (бейджи, скрытые Конструктор/
  наставник/чек-лист, Alt+2 и «Пуск» без Конструктора, `man nmap`, Tab → `nmap`,
  закрытие ранее открытого Конструктора), X/Esc/фон закрывают online-idle меню,
  «МЕНЮ» возвращает его. JS-исключений нет. Автозаполнение Заметок и плашки
  разбора привязаны к `view.hardcore`/`report.hardcore`; полный финал матча в
  CDP не гонялся (см. ограничения в STAGE-25.md).
* **Сборка:** 69 модулей; JS 935.0/255.8 КБ gzip, CSS 71.9/14.7 КБ. Installer
  **3 961 139 Б**, SHA-256 `6D70DBAE…A1F0F`; portable exe **6 281 216 Б**,
  SHA-256 `CD8C2E78…B9293`; debug exe **22 966 784 Б**, SHA-256 `DFBA0357…1F329`.
  Подробности — [STAGE-25.md](docs/STAGE-25.md).

### Текущие ограничения

* В AI-vs-AI активный Blue (Specialist/Apt, а также Intern после alert) обычно
  удерживает матч до `TimeExpired`; Apt Red побеждает только Intern Blue, а
  пассивного Blue — на всех сложностях. Solo доступен за обе стороны.
* **Профили ИИ (Stage 24):** Script-Bot v4 — шумный T4/hydra-64, без бэкдоров,
  саботажа и ложных следов; LockBit-Sim — dd/forkbomb по доступному
  второстепенному DMZ-узлу вне главного пути; APT-41 — тихий T2, persistence
  после потери foothold, выжидание restore, `shred --spoof-ip`, exfil
  документальной разведки и Blind Targeting по IP/CVE из Заметок (корневой
  exfil — при сопротивлении Blue). Blue: Дежурный L1 — только Critical/явный
  атакующий/видимый бэкдор, без tcpdump/sessions/revoke/honeypot; Параноик —
  немедленный DROP по Warning/улике (включая spoof-log и скан подрядчика) без
  tcpdump; Threat Hunter — tcpdump→CounterProof для внутренних подозрений,
  sessions→revoke→restore --clean-backdoors и honeypot при затяжной атаке.
  AI по-прежнему не использует `sqlmap`, emergency air-gap и canary; детали —
  [STAGE-24.md](docs/STAGE-24.md).
* **Кампания:** доступны все 12 миссий + бонус «Личность» (3 миссии) и все 23/23 утилиты (13 Red + 10 Blue); последовательной
  блокировки миссий (R2 только после освоения R1) пока нет — все открыты сразу,
  копится только отметка «ОСВОЕНО». R6 против Apt Blue — сложный финальный
  экзамен: его конфигурация проверена тестами, но лёгкая победа не гарантируется.
  Подсказки, фон и man-страницы работают во всех миссиях. Подробности —
  [CAMPAIGN.md](docs/CAMPAIGN.md), [STAGE-6.md](docs/STAGE-6.md).
* Нет сериализации runtime-состояния движка (сериализуется
  `GameState`/`GameView`). WebSocket работает по `ws://` на localhost без
  TLS/аккаунтов; это LAN/P2P-режим для доверенной сети. Отменить можно только
  свою задачу; restore идёт до конца. Emergency Air-Gap — ручной инструмент
  Blue (AI его не применяет), узел после него возвращается только через
  restore. Оценка оператора — игровая эвристика для реиграбельности.
* Honey-Creds: учётные данные фиксированные (admin_backup / Winter2026!),
  приманка ловит hydra-логин admin_backup (не отдельный пароль) и только на
  db-internal; Critical-алерт и авто-DROP срабатывают один раз, снять авто-DROP
  командой нельзя. Инструмент ручной для Blue (AI canary не ставит).
* **Синий туман / Stage 11–12:** Standard fog — только у человека-Blue; Blue AI
  остаётся в Training. Milestone-стрим, контрактный скан и containment-победа
  работают только в Standard; Training — прежний пакетный поток без инжектов.
  Есть ScenarioBlueprint/модификаторы (Stage 13), 23 утилиты и
  require_live_backup (Stage 14). Улики Stage 10–11: SIEM warning/critical,
  honeypot, canary, ps, tcpdump, Telemetry, ContractorScan. Слепой restore по
  Online/неподтверждённому узлу допустим, но затирает улики и known_attackers;
  холостой откат стоит 10 self-inflicted SLA, бан подрядчика — 15. Инциденты
  агрегируются по (узел, IP) без временных окон; инжект пока один и встроен в
  iron-harbor. Containment требует first_confirmed_at + threat_seen; clean не
  требует закрывать инциденты и игнорирует устаревшие pivots без доступа.
  Ledger относит air-gap/restore простой к AttackerOutage, SLA-политику — к
  SelfInflictedSla; identity точна до clamp на 0. Blue-рейтинг 55/25/20,
  Red-рейтинг прежний.
* **ScenarioBlueprint / Stage 13:** топология-архетип пока одна — Iron Harbor;
  Blueprint меняет смену (4 архетипа), а не генерирует новую сеть. Blueprint
  доступен только Solo; host/join/кампания — канон. telemetry_delay_ms влияет
  только на milestone-события Standard fog; restore_data_loss_sla применяется
  к Blue-restore (не к автономному восстановлению backup-vault); автономный
  vault не создаёт job и не прерывает уже идущий Restoring. Blueprint-сиды
  в PvP и «Окно изменений»/«Тихий четверг» остаются дальнейшими идеями.
  Behavior-деревья BotProfile реализованы в Stage 24: живые коэффициенты шума/
  блефа/настойчивости/паранойи и tool_weights управляют RedAi/BlueAi (см.
  [STAGE-24.md](docs/STAGE-24.md)); также есть spoof-log с CounterProof/ложным
  баном, exfil_bytes_per_sec, sessions/revoke и бонусный модуль «Личность»
  (3 миссии вне базовой кампании); всего 23 утилиты (13 Red + 10 Blue).
  См. [STAGE-14.md](docs/STAGE-14.md).
* В Этапе 1 (исторический отчёт — [STAGE-1.md](docs/STAGE-1.md)) описаны только
  модели, `nmap`/`iptables` и диагностический стенд; актуальные возможности —
  в [STAGE-2.md](docs/STAGE-2.md) и [STAGE-3.md](docs/STAGE-3.md).

---

## Дисклеймер

Это учебная киберпанк-симуляция. Приложение не отправляет реальный сетевой
трафик, не читает реальные логи, не запускает shell-команды и не является
средством пентеста. Все IP, CVE, учётные данные и события — модельные.
