# Stage 21 — Полигон (Песочница): конструктор сети, живой мир Red ⇄ Blue, без таймера и поражения

> **Исторический снимок.** Отчёт об этапе 21 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

Итерация 28 (21.12.2026). В меню матча появилась вкладка **«Полигон»** —
свободный тренировочный стенд без таймера, обязательных целей, давления ИИ
и поражения. Один живой мир, обе стороны доступны мгновенно, все 23 утилиты
открыты, а собранную сеть можно сохранить и вернуться к ней позже.

## 1. Вход и сборка инфраструктуры

* Вкладка **«Полигон»** (data-lobby-tab="sandbox") в LobbyModal → SandboxPanel.tsx.
* **3 готовых пресета** (rvb-core::sandbox_presets, Tauri get_sandbox_presets):
  1. **«Базовый периметр»** — gateway, web-public, web-shop, db-internal
     (4 узла): разведка, CVE-2024-6387 / CVE-2021-23017 / CVE-2023-44487 /
     CVE-2023-5868, файлы, без пивота.
  2. **«Двухсегментная сеть с пивотингом»** — gateway, web-public, jump-01,
     db-internal, backup-vault, dc-01 (6 узлов), связи requires_pivot за
     jump-01, Samba CVE-2021-44142, файлы/бэкапы.
  3. **«Укреплённый узел с ловушками»** — gateway (DROP 22), web-public
     (DROP 443), app-01, db-internal, backup-vault (5 узлов), две заранее
     развёрнутые honeypot-приманки web-public:8080/http и :8443/https;
     доступна HTTP-уязвимость CVE-2021-23017 на 80.
* **Конструктор своей сети** в том же окне:
  * название, описание, режим тумана (стандартный / открытая карта);
  * **узлы** 1–8: id, hostname, IP, роль (7 ролей), критичность; порты
    (номер, сервис, версия, open/closed/filtered, business_critical),
    удаление/добавление портов;
  * **CVE**: каталог из 6 уязвимостей (get_sandbox_catalog); выбор CVE
    автоматически добавляет/открывает нужный порт-сервис (порт 443/https для
    CVE-2023-44487 и т.п.);
  * **файлы**: путь и размер в байтах; пустой список → компилятор добавит
    /etc/hostname;
  * **связи** between nodes с флагом «нужен pivot (SSH/chisel)»;
  * **начальные правила фаервола**: узел, DROP/REJECT, источник (пусто =
    203.0.113.42 Red), порт или любой;
  * **приманки-honeypot**: узел, порт, fake_service;
  * удаление узла чистит его связи/правила/приманки; при смене роли
    «Шлюз» старый шлюз автоматически становится веб-сервером; новый узел
    автоматически связывается со шлюзом.
* **Сохранение схем**: «Сохранить схему» → rvb.sandbox.v1 в localStorage
  (до 12 схем); после перезагрузки WebView список «Мои сохранённые схемы»
  доступен, загрузка возвращает конфиг в конструктор; удаление — там же.
  Проверено CDP: добавили 5-й узел, выбрали CVE-2023-44487 (появился порт
  443/https), добавили правило и honeypot, сохранили «Мой тестовый стенд»,
  перезагрузили страницу → схема загрузилась (5 узлов, 1 правило, 1
  приманка), запустили → Blue видит 5 узлов, CVE и правило.
* **Запуск**: верхняя закреплённая панель «Запустить полигон →»
  (data-sandbox-quick-start-button) всегда видна, плюс нижняя кнопка
  data-sandbox-start; выбор стартовой стороны Red/Blue. Подготовка 20 с
  не применяется — старт мгновенный.

## 2. Backend: одна песочница, а не отдельный движок

* Новый модуль rvb-core/src/model/sandbox.rs:
  SandboxConfig (schema_version, name, description, fog_mode, nodes, links,
  firewall, honeypots), SandboxNodeConfig, SandboxPortConfig,
  SandboxLinkConfig, SandboxFirewallConfig, SandboxHoneypotConfig,
  SandboxPresetInfo, SandboxCveInfo, compile_sandbox,
  validate_sandbox_config, sandbox_presets(), sandbox_cve_catalog().
* **GameMode::Sandbox** (новый вариант; TS {type:"sandbox"}):
  GameState::is_sandbox(); ScenarioDefinition::validate_sandbox() — 1–8
  узлов, ровно один Gateway, вес 100, связность, валидные узлы/порты/CVE/
  файлы; без обязательных 2 диверсий и mission-целей. Обычные матчи идут
  прежней строгой валидацией.
* Компилятор создаёт полноценный ScenarioDefinition (trusted_networks,
  baseline-процессы, файлы, веса, CVE из каталога, нейтральная заглушка цели
  «Свободная практика» — UI её не показывает), FirewallRuleSpec для стартовых
  правил и honeypot-конфиг.
* AppState::start_sandbox: from_scenario(..., GameMode::Sandbox), установка
  fog_mode, установка стартовых правил через FirewallState::install,
  seed_honeypot(...) для приманок; AI **не включается**;
  start_local_vs_ai(..., sandbox=Some(seed)). SoloRuntime.sandbox хранит
  начальный GameState и honeypots.
* **Нет поражения:** MatchEngine::finish_if_needed сразу возвращает false
  для sandbox (после recompute_integrity): ни MainObjectiveCompleted, ни
  IntegrityDepleted (0%), ни TimeExpired, ни containment не завершают матч;
  result остаётся None. Внутренний clock.elapsed_ms тикает для механик
  (кулдауны/restore/логи), но duration = 30 суток и UI таймер не показывает.
  AI = None (оба бота выключены); все ToolId::ALL проходят is_tool_unlocked
  для обеих сторон (campaign=None).
* **Обе стороны:** AppState::view_for, preview/submit/cancel/airgap/
  update_incident_status в sandbox не требуют совпадения team с
  runtime.human (обычные режимы сохраняют ensure_team).
  switch_sandbox_team(team) меняет активную сторону SoloRuntime.human и
  возвращает SessionInfo; клики не перезапускают движок.
* **Сброс:** reset_sandbox() берёт seed.initial_state, назначает новый
  match_id (новый ключ терминала/черновиков), создаёт новый MatchEngine и
  заново сеет honeypots; заменяет движок в том же Arc (tick-thread жив).
  Возвращаются исходные узлы, логи, задачи, правила и приманки; активная
  сторона сохраняется.
* Новые Tauri-команды: get_sandbox_presets, get_sandbox_catalog,
  start_sandbox, switch_sandbox_team, reset_sandbox; SessionMode::Sandbox +
  TS; IPC/store: getSandboxPresets/getSandboxCatalog/startSandbox/
  switchSandboxTeam/resetSandbox, store actions startSandbox/
  switchSandboxTeam/resetSandbox.

## 3. UI живого переключения и сброса

* SandboxBar.tsx под HUD (z-30): «ПОЛИГОН · ПЕСОЧНИЦА», название стенда,
  «без таймера · без поражения · ИИ выкл · 23/23 утилиты», кнопки
  **Red · атака / Blue · защита** (data-sandbox-switch), **«Сбросить
  стенд»** (data-sandbox-reset), напоминание об истории/черновиках;
  атрибуты data-sandbox-bar, data-sandbox-team, data-sandbox-timer="off".
* **TopBar:** sandbox → phase «ПОЛИГОН», вместо отсчёта «ТАЙМЕР · ∞ без
  таймера · свободная практика» (data-topbar-sandbox-timer="off");
  containment-чип скрыт; кнопка наставника скрыта; session summary
  «ПОЛИГОН · RED · БЕЗ ТАЙМЕРА». В остальных режимах всё по-прежнему.
* **Цели:** GoalStrip, FirstMatchChecklist, PreparationOverlay,
  TutorialAssistant в sandbox не показываются. ObjectivesWindow вместо
  контракта показывает «ПОЛИГОН · СВОБОДНАЯ ПРАКТИКА / целей нет · таймера
  нет · поражения нет»: как устроен полигон, видимую картину, fog-пояснение,
  с чего начать (nmap → exploit → переключиться на Blue → tcpdump/sessions/
  iptables/honeypot/restore/revoke → назад к Red). Целостность показывается
  с пометкой «не влияет на исход».
* **Терминал — история и черновики каждой стороны:** TerminalWindow хранит
  сохранённые runtime-бандлы по ключу match_id:team. При переключении
  Red → Blue старое состояние (command history, текущий ввод, cursor, draft)
  сохраняется; терминал перерисовывает баннер/видимые логи Blue и его prompt;
  при возврате Red восстанавливает его историю (↑), черновик и ввод,
  переигрывая видимые логи Red. IPC-ответ, пришедший после смены стороны, не
  пишется в чужой терминал. Проверено CDP: Blue draft «nmap -sS -sV » → Red
  → отправлен «nmap -sS -T1 10.0.0.1» → Red draft «hydra » → Blue: виден
  Blue draft → Red: виден Red draft; ↑ подставляет «nmap -sS -T1 10.0.0.1».
* **Конструктор команд** уже хранит черновики по scope match_id:team; при
  смене стороны BuilderModal remount-ится с ключом scope, поэтому у Red и
  Blue свои черновики; история терминала отдельная.
* Проверено CDP: Red view basic — 1 известный узел (Standard fog), Blue — 4
  узла; один и тот же match_id и elapsed; после сброса — новый match_id,
  jobs 0, logs 0, access {}, Red-team сохраняет активную сторону, терминал
  перезапущен; после fortified — Blue видит 2 правила фаервола, движок — 2
  honeypot; кастомный стенд — 5 узлов, CVE и правило.

## 4. Тесты, сборка и проверка

* Rust: **359** тестов — core 163 (+2 sandbox unit: 3 пресета компилируются,
  pivot-связи/firewall/honeypots; кастомный конфиг с авто-CVE и ошибкой
  связности), live 143 (+2 stage21_sandbox: 0% целостность + исчерпанный
  clock + Completed objective не завершают sandbox, все 23 инструмента
  обеим сторонам; fortified presets содержат 2 правила и 2 honeypot,
  pivot-ссылки, campaign=None), net 27, desktop 26 (+1: AppState — start без
  подготовки, обе стороны, switch, reset нового match_id, восстановление 2
  firewall-правил и 2 honeypot, активная сторона).
* cargo fmt --check, cargo clippy --workspace --all-targets -- -D warnings —
  чисты. npm run smoke:network — PASS (обычный solo/host flow не затронут).
* CDP-проверки перечислены выше; дополнительно: text-[Npx] с N<10 = 0
  (620 inline-объявлений, все ≥10), JS-ошибок нет. 1366×768: вкладка
  «Полигон» открывается, закреплённый старт виден (top 217 / bottom 249).
* UI: **67** модулей; JS eager **914.2 КБ / 248.6 КБ gzip** (index 365.64/
  98.22, react 219.76/68.63, state 0.35/0.25, xterm 328.41/81.52); CSS
  **71.5 КБ / 14.6 КБ gzip** (67.34/13.58 + 4.13/1.05). Ленивые
  ObjectivesWindow 28.20/7.10, OperationsWindow 14.15/4.66, NotesWindow
  2.68/1.35.
* Сборка: Tauri debug exe **22 540 288 Б**, 21.12.2026 20:22:35, SHA-256
  **B3AC493BD0D3FC38D1DB3EDA6CA63542D2B0B2D6FE42A4140CEFF915C695CFE0**;
  runtime-копия совпадает. Документы: этот файл, README, ARCHITECTURE,
  ENTRY-AUDIT; 29 md-файлов.
* Прежние режимы (solo/campaign/bonus/host/join, подготовка 20 с, рематч,
  кампанейский прогресс) не менялись; smoke и все тесты проходят.

## 5. Границы

* Схемы сохраняются локально в этом приложении (localStorage rvb.sandbox.v1),
  не в облако и не отдельным файлом.
* Кастомная сеть: 1–8 узлов, TCP-порты, CVE только из встроенного каталога
  из 6 уязвимостей; стартовые процессы — минимальный baseline systemd;
  honeypot-приманки — только предустановка honeypot (canary Blue может
  поставить командой во время тренировки).
* Полигон — локальный однопользовательский режим (без сетевого co-op/
  клиента); «история терминала» при возврате на сторону восстанавливает
  command history/draft/input и переигрывает видимые логи из текущего
  GameView, а не побайтовый скроллбэк произвольных локальных команд; полный
  сетевой PvP и короткие упражнения остаются вне объёма.
* Внутренний clock.elapsed_ms продолжает идти (нужен для restore/задач/логов),
  но duration 30 суток, UI показывает «∞ без таймера», а finish_if_needed в
  sandbox не завершает матч ни по какому условию; поэтому «нет таймера/
  поражения» — гарантия движка.
