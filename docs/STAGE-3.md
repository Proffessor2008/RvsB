# Этап 3 — рабочий стол оператора

> **Исторический снимок.** Отчёт об этапе 3 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

**Статус:** завершён и проверен. Дата среза: 20.12.2026. UI полностью заменил
диагностический стенд Этапа 1; backend-контракт — [STAGE-2.md](STAGE-2.md).
Оптимизация производительности и доработки итерации 4 — [STAGE-4.md](STAGE-4.md).

## 1. Что реализовано

`src/` (25 файлов) — desktop OS в духе Hacknet / SOC-монитора:

| Компонент | Возможности |
|---|---|
| **Window Manager** (`WindowManager`, `layout.ts`) | Перетаскивание за titlebar, resize, z-index/фокус, minimize, maximize (кнопка/двойной клик), close → reopen из taskbar; клавиатурное перемещение окон (стрелки 16px, Shift 48px, Enter); layout сохраняется в localStorage `rvb.layout.v2` и масштабируется/clamp при ресайзе. Окна не размонтируются при закрытии — вывод xterm сохраняется. |
| **HUD + Taskbar** (`TopBar`, `Taskbar`) | Бренд, сценарий/фаза, таймер из `view.remaining_secs`, сессия и сложность, сторона, Blue integrity, Red access/pivots, Blue attackers, CPU/RAM/канал из `PlayerState.resources`, IPC-статус, тумблер наставника, «Меню», «Итоги»; ПУСК-попап, 7 приложений, tray со сбросом раскладки/ассистентом, часы. |
| **Терминал xterm.js** (`TerminalWindow`) | 3 вкладки (ОСНОВНОЙ / РАЗВЕДКА / ОПЕРАТОР-2) с независимыми buffer и историей; Enter → `submit_command`; ack job#/status/канон; ошибки `{code,message,argument?,hint?}`; свои логи печатаются один раз (RedConsole для Red, SIEM + revealed Forensic для Blue), ANSI-цвета; Tab-дополнение утилит/флагов/значений/узлов/CVE/файлов/wordlists/attackers; ↑↓-история; курсорное редактирование строки ←/→, Home/End, Delete, Ctrl+A/E/K, вставка/Backspace в середине; Ctrl+L/Ctrl+U/Ctrl+C; локальные `help`/`clear`; resize через ResizeObserver. |
| **Конструктор команд** (`CommandBuilder`, `builderSpecs.ts`) | Все 21 утилита (13 Red / 8 Blue, `ufw`-алиас), поиск/фильтры; модалка с синтаксисом, примером (не подставляется), полями в каноническом порядке (radio/toggle/number/text, `showIf` для `ssh/chisel -D/-L`, `rm -rf`), live-командой, «В терминал» (только заполняет input), «Проверить» (`preview_command` → длительность, шум, ресурсы, цели, логи, эффекты, SLA) и «Выполнить» (`submit_command`). Datalist-подсказки только из своего `GameView` + общие пути; аргументы/цели не подставляются автоматически. |
| **Карта сети** (`NetworkGraph`) | SVG-граф layered BFS, drag узлов, wheel-zoom к курсору, pan, ±/100%/Сброс; Red fog только из `view.nodes/links`, Blue — полная карта; цвета green/amber/red/blue по статусу + свежим warning/critical; узлы Red с access/pivot; пунктирные pivot-рёбра; drawer: паспорт, restore countdown, порты/сервисы/бизнес-критичность, CVE+патч, файлы, Blue процессы/бэкдоры, свежие алерты. |
| **SIEM · живые логи** (`SiemLogsWindow`) | Поток из `view.logs`, фильтры уровень/узел/канал, новые-сверху/старые-сверху, автопрокрутка, подсветка новых/CRIT, mm:ss из `at_ms`, source/visibility/node, счётчики, empty states. |
| **Операции, Цели, Заметки** | Очередь задач (статус, канон, прогресс/ETA по `started_at_ms`/`completes_at_ms`/elapsed, ресурсы, шум); firewall (Blue правила + trusted/SLA, Red — пояснение); активы; Red main+диверсии, Blue директива/SLA/trusted/integrity/known_attackers; заметки ↔ localStorage `rvb.notes.v1` с индикатором сохранения. |
| **Ассистент-наставник** (`TutorialAssistant`) | `get_tutorial_hint(team)` с request-seq/epoch, обновление по сигнатуре view; step/title/body/example/tool; «Открыть в конструкторе» подсвечивает и прокручивает нужную утилиту; выключен — не запрашивается и не рендерится; аргументы не подставляет. |
| **Лобби и результат** (`LobbyModal`, `ResultOverlay`) | SOLO Red/Blue + Intern/Specialist/Apt → `start_solo`; HOST → `host_game`, код комнаты, endpoint, ожидание/подключён/автозакрытие; JOIN → `join_game(url,code)` с ошибками; polling `get_session_info` 450 мс + `get_game_view` 400 мс, in-flight guard, epoch; result overlay (winner/reason/статы, новый матч/меню/журнал), `leave_game`. |

**Только реальный Tauri IPC.** В браузере без Tauri `isTauriRuntime()` → IPC не
вызывается, показывается offline-баннер; моков `GameView`/целей/узлов в коде нет.

## 2. Горячие клавиши и управление

* `Ctrl+\`` — открыть/сфокусировать терминал; `Alt+1…7` — Терминал, Конструктор,
  Сеть, SIEM, Операции, Цели, Заметки.
* Терминал: `Enter`, `Tab` (дополнение/цикл), `↑↓` история, `←/→`, Home/End,
  Delete, `Ctrl+A/E/K/L/U/C`, `help`, `clear`; `Ctrl+Shift+C/V` — copy/paste xterm.
* Окна: drag titlebar, resize за угол, double-click — maximize; titlebar с
  клавиатуры (Tab → стрелки, Shift+стрелки, Enter); кнопки min/max/close.
* Taskbar: клик по активному — свернуть, по неактивному — сфокусировать, по
  закрытому — открыть; ПУСК — launcher и сброс раскладки.
* Builder: `Esc`/backdrop — закрыть; Lobby: `Esc` — закрыть, Enter в поле кода —
  join; Result: `Esc` — скрыть, «Итоги» — вернуть.

## 3. Проверка

### Сборка

* `npm run build` (`tsc -b && vite build`) — exit 0; 58 модулей. После оптимизации
  итерации 4: eager JS **749 894 B / 206 626 B gzip** (было 1 406 109 / 284 632),
  CSS **60 706 B / 13 001 B gzip**; ленивые `Objectives/Operations/Notes` —
  26 265 B / 8 888 B gzip, грузятся при первом открытии; все чанки —
  836 865 B / 228 515 B gzip. Детали — [STAGE-4.md](STAGE-4.md).
* `npx tauri build --debug --no-bundle` — exit 0; embedded exe **19 761 152 B**
  (21:45:00, AI 2.0 + оптимизированный UI), включает финальные `dist` и Rust-код.
* `npm run demo -- -Rebuild` проверен: сборка + ASCII-launcher открывают окно.
* **Стабильность сборки:** `minify: "terser"` (JS не идёт через проблемный
  `esbuild-transpile`), vendor-split `vendor-xterm`/`vendor-react`/`vendor-state`,
  `React.lazy` для стартующих закрытыми вторичных окон, `target: "esnext"`,
  `modulePreload.polyfill: false`. 9 последовательных `npm run build` после
  включения terser/ленивых окон — без FAIL; `cssMinify: esbuild` остался, но
  CSS-чанки маленькие и флейков не дали. Terser добавляет ~5–6 с к сборке.

### Реальный embedded CDP-smoke

Запуск финального exe из ASCII-копии с чистым `WEBVIEW2_USER_DATA_FOLDER` и
`--remote-debugging-port` (CUA-доступ к окну не был выдан — `APP_ACCESS_TIMED_OUT`;
альтернативный путь — WebView2 CDP). Проверено на реальном Tauri IPC:

1. **Idle → лобби:** `get_session_info` = `idle`, IPC ONLINE, offline-моков нет;
   «МЕНЮ» открывает выбор SOLO/HOST/JOIN, стороны и сложности.
2. **Solo RED vs AI Specialist:** клик «НАЧАТЬ СОЛО-МАТЧ» → `mode=solo`,
   `team=red`, `match_ready=true`; `get_game_view` → 1 узел `gateway`, 780 с →
   таймер тикает; CPU/RAM/канал обновляются при активной задаче.
3. **Терминал xterm.js:** реальный ввод `nmap -sS -T1 -p 22,443 10.0.0.1` через
   CDP Input → `✓ ПРИНЯТО job #3 · выполняется`, канон
   `nmap -sS -p 22,443 -T1 10.0.0.1`; через 10 с job `completed`, в
   `view.nodes[gateway].ports` появились 22 и 443, в терминале — `[00:17] INFO`
   строка и в SIEM — RedConsole-запись. CPU/RAM/канал вернулись к 0.
4. **Tab/история:** `nm` + Tab → `nmap `; `↑` возвращает последнюю команду.
5. **Конструктор:** клик по карточке `hydra` открыл модалку; поля пусты
   (подставлять аргументы нельзя). Ввод `admin`, потоков `8`, порта `22`, цели
   `10.0.0.1` дал live-команду `hydra -l admin -t 8 -s 22 10.0.0.1`;
   «ПРОВЕРИТЬ» → реальный `preview_command`: 17 с, шум 26/100 · СКРЫТНО,
   CPU 22%, RAM 112 МБ, канал 256 кбит/с, цели gateway, логи 2.
6. **Наставник:** после скана `get_tutorial_hint` вернул шаг «Получение
   foothold» с рекомендацией `hydra` и примером `hydra -l admin -P rockyou.txt
   -t 8 -s 22 10.0.0.1`; после исправления выбора цели для Red-подсказка
   показывает gateway, а не повторный скан. В UI видна карточка и подсветка
   `hydra` в Конструкторе.
7. **Консоль:** `Runtime.exceptionThrown` — 0; Tauri-команды отвечают в реальном
   приложении; IPC-ошибки приходят объектом `{code,message,argument?,hint?}`.

Скриншоты (все — реальный embedded-билд, 1440×900 CSS px / DPR 1.5):

* [stage3-lobby.png](screenshots/stage3-lobby.png) — реальный idle-стол и
  модальное лобби (SOLO Red/Blue, выбор сложности, HOST/JOIN) финальной сборки.
* [stage3-solo.png](screenshots/stage3-solo.png) — solo Red, терминал после скана,
  карта с портами, SIEM, наставник «Получение foothold».
* [stage3-builder.png](screenshots/stage3-builder.png) — модалка `hydra`, ручные
  поля, live-команда, preview-план.

### Реальный two-window multiplayer CDP-smoke (host + client)

Запущены **два экземпляра финального embedded exe** с разными чистыми
`WEBVIEW2_USER_DATA_FOLDER` и двумя CDP-портами (9350/9351); никаких инъекций
моста — оба окна используют настоящий Tauri IPC и WebSocket.

1. **Host:** «МЕНЮ» → вкладка HOST → RED TEAM → «СОЗДАТЬ ЛОББИ». Получено:
   `mode=host`, `team=red`, `room_code=VUCKKFJ`, `endpoint=ws://127.0.0.1:59590`,
   `match_ready=false`; в модалке — код, адрес, «Ожидание подключения клиента…».
2. **Client:** «МЕНЮ» → ПОДКЛЮЧЕНИЕ → введены адрес и код → «ПОДКЛЮЧИТЬСЯ К
   ЛОББИ». Получено: `mode=client`, `team=blue`, `match_ready=true`,
   `connected=true`. Оба лобби закрылись автоматически; оба получили один
   `match_id=local-1797789494403-01`, `remaining_secs` синхронны.
3. **Проекции:** host Red — 1 узел (`gateway`) и 0 портов (туман); client Blue —
   7 узлов, 22 порта, `integrity=100`, 0 логов на старте. HUD: «ХОСТ · RED ·
   МАТЧ / КОМНАТА VUCKKFJ» и «КЛИЕНТ · BLUE · МАТЧ / КОМНАТА VUCKKFJ».
4. **Blue-команда из UI клиента:** в xterm введено `iptables -A INPUT -s
   203.0.113.42 --dport 443 -j DROP --node web-public` → «ПРИНЯТО job #1»,
   через ~1 с completed, у Blue `firewall_rules=1`, SIEM Audit-запись,
   канонизированная команда с `-p tcp`. Host Red firewall не видит (0).
5. **Red-команда из UI хоста:** `nmap -sT -T4 -p 22,80,443 10.0.0.1` → job #2
   completed, у Red открыты 22/443, RedConsole-лог. Client Blue получил
   критические SIEM-события: `intrusion_detection` critical «TCP-сканирование»,
   системные входящие соединения, `known_attackers=['203.0.113.42']`; события
   отражены в SIEM и терминале клиента.
6. **Выход и ошибки:** «ПОКИНУТЬ МАТЧ» у клиента → client `idle`; host остаётся
   `host`, `connected=false`, матч продолжает идти (`remaining_secs` уменьшается,
   `phase=running`). Повторный JOIN по тому же коду показывает реальную ошибку UI:
   «хост отклонил подключение (room_closed): Комната закрыта: клиент уже
   отключался от этого матча.». Выход хоста через «ПОКИНУТЬ МАТЧ» → `idle`, лобби
   снова доступно. JS-исключений в обоих окнах — 0.

Скриншоты этого прогона:
[stage3-multiplayer-host.png](screenshots/stage3-multiplayer-host.png) — Red-хост
после скана (туман, RedConsole, наставник);
[stage3-multiplayer-client.png](screenshots/stage3-multiplayer-client.png) —
Blue-клиент (полная карта 7 узлов, SIEM critical, iptables, 4 журнала).
[stage3-1280x800.png](screenshots/stage3-1280x800.png) — реальный embedded-билд
при viewport 1280×800 (лобби; `scrollWidth=1280`, `scrollHeight=800`, диалог
1040×400 @ (120,200) — без переполнения/наложений).

**Автоматизация:** тот же сценарий повторяемо выполняет
`npm run smoke:network` (`scripts/smoke-network.mjs`, Node >= 22, Windows).
Скрипт сам копирует embedded exe в ASCII-temp, поднимает два экземпляра с
изолированными `WEBVIEW2_USER_DATA_FOLDER` и эфемерными CDP-портами, драйвит
HOST/JOIN через DOM, вводит команды в xterm.js через CDP `Input`, проверяет
`get_game_view`/`get_session_info`, ошибку `room_closed`, выходит из матчей,
убивает процессы и удаляет temp-профили. Выполнено: **24/24 проверки**, включая
загрузку ленивых `Operations/Objectives/Notes`-чанков из embedded-ассетов
(открытие из taskbar в реальном матче). Все окна закрыты, процессы/порты/temp не
остались. Требуется собранный `target/debug/rvb-desktop.exe`
(`npx tauri build --debug --no-bundle`).

### Дополнительные проверки ui-dev

* Headless Chrome CDP (offline preview) на **1440×900** и **1280×800**: консоль
  пустая; на 1280×800 устранена инфляция высоты, окна не перекрываются
  (зазор 11 px, баннер 46 px, desktop 1280×621).
* Временный online-харнесс (в `%TEMP%`, не в репозитории) с инъекцией
  Tauri-моста и реалистичными `GameView` из сценария: **26/26 проверок** —
  лобби→solo Red, fog, hint-подсветка, xterm Tab/Enter/ошибки, Builder
  preview/submit/«В терминал» (без автозапуска), граф/drawer, цели, очередь,
  заметки, host waiting→connected→автозакрытие, result overlay→меню, solo Blue
  (7 узлов, 9 логов, 78% integrity), SIEM CRIT-фильтр, Blue drawer. Логи пусты.
  Это тестовый harness; продакшн-код использует только реальные invoke.
* **После оптимизации:** harness — **20/20 PASS**, пустая консоль; проверены
  курсорное редактирование xterm (`←/→`, Home/End, Delete, Ctrl+A/E/K, вставка в
  середину), Tab-цикл, lazy-окна (на старте только eager-чанки; `ObjectivesWindow`
  грузится после открытия), Builder, offline-геометрия 1280×800/1440×900 без
  пересечений. Реальный embedded-smoke и `npm run smoke:network` (24/24) — выше.

### Что не проверено полностью end-to-end

* Мультиплеер проверен на **localhost** (оба окна на одной машине). Подключение
  второго компьютера по LAN, TLS/WSS и межсетевые задержки не тестировались.
* Сетевой UI-сценарий автоматизирован (`npm run smoke:network`), но e2e-автотеста
  на drag/resize реального окна по-прежнему нет; WM проверялся в headless
  (геометрия/состояния) и кодом; в реальном окне проверены загрузка, лобби,
  терминал, Конструктор, наставник, карта/SIEM и network-лобби.

## 4. Известные ограничения

* Редактор строки xterm — однострочный: поддерживает ←/→, Home/End, Delete,
  Ctrl+A/E/K, Backspace/вставку в середине; на очень длинной строке с переносом
  или экзотических wide-символах возможны визуальные неточности (Tab всегда
  завершает слово в конце).
* Карточка наставника — плавающий overlay справа внизу (318 px), может временно
  перекрывать часть SIEM; сворачивается шевроном или отключается тумблером.
* В idle (до старта) лобби показывает статический бренд сценария Iron Harbor —
  метаданных сценария в idle-API нет; это не мок `GameView`.
* Layout/notes/assistant хранятся в localStorage; после очистки профиля WebView
  сбрасываются.
* Сборка использует Terser + vendor-split (eager JS ~750 КБ / 206.6 КБ gzip вместо
  1.41 МБ / 284.6 КБ); Terser добавляет ~5–6 с к сборке. `vendor-xterm` (81.5 КБ
  gzip) остаётся eager, так как терминал открыт по умолчанию; вторичные окна
  ленивые. `cssMinify: esbuild` сохранён — CSS-чанки маленькие, флейков нет.
* Визуальный стиль и горячие клавиши описаны выше; полноценный guided-tour
  (пошаговый onboarding с подсветкой DOM-элементов) не делался — наставник
  контекстный, с карточкой и переходом к нужной утилите.
