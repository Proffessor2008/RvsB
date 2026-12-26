# Stage 25 — «Хардкор / Чистый терминал (Bare Terminal)» + хотфикс меню режимов

> **Исторический снимок.** Отчёт об этапе 25 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

Статус: реализовано и проверено 22.12.2026. Надстройка над финальным релизом
Stage 24; движок матча не переписывался.

## 1. Что добавлено

Опциональный режим для **Solo** и **Host/Join** (в Кампании и Полигоне переключателя
нет). В матче игрок остаётся с терминалом xterm.js (3 вкладки, Tab, ↑/↓, man),
Картой сети, SIEM (Blue), Целями и Блокнотом для ручных записей.

### Backend

* `GameState.hardcore: bool` и `GameView.hardcore: bool` (`#[serde(default)]`) —
  флаг едет в каждом снимке обеих сторон; старые JSON без поля читаются как `false`.
* `MatchReport.hardcore: bool` (`#[serde(default)]`) — заполняется из `state.hardcore`
  в `build_match_report`, сохраняется в разборе полётов.
* `MatchEngine::set_hardcore(bool)` / `hardcore()` — установка флага на этапе
  создания solo-матча и host-комнаты.
* `rvb-net`: `LobbyInfo.hardcore` и `LobbyState.hardcore` (`#[serde(default)]`);
  хост кладёт флаг в `LobbyState`, клиент сохраняет его в `ClientShared` и получает
  в `ClientSession::info()`, `AppState::info()` → `SessionInfo.hardcore`. Клиент
  автоматически наследует режим комнаты и видит его в снимке `GameView`.
* `AppState::start_solo_blueprint(..., hardcore: Option<bool>)` и
  `AppState::host_game(team, hardcore: Option<bool>)`; Tauri-команды `start_solo` и
  `host_game` принимают `hardcore: Option<bool>` (по умолчанию `false`).
* `AppState::tutorial_hint` → `Option<TutorialHint>`: при `hardcore` сразу `None`
  (проверка на уровне сессии — работает и у хоста, пока клиент ещё не подключён).
  Tauri `get_tutorial_hint` возвращает `null`, фронтенд это принимает.
* `SessionInfo.hardcore` — для лобби хоста/клиента и индикатора режима комнаты.
* `rematch`: `matchConfig.hardcore` заполняется в `startSolo`/`hostGame`/`joinGame`;
  `rematch()` передаёт `cfg.hardcore` обратно в `startSolo`/`hostGame`, fallback берёт
  `view.hardcore`. Кампания/бонус/Полигон остаются без хардкора.

### UI

* `LobbyModal`: чекбокс **«Режим хардкора (без конструктора и подсказок)»** в Solo
  (внутри `<details data-solo-advanced>`, `data-hardcore-toggle="solo"`) и в Host
  (`data-hardcore-toggle="host"`). Общий флаг передаётся в `startSolo(..., hardcore)`
  / `hostGame(team, hardcore)`; строка Solo-сводки получает `· HARDCORE`.
* `TopBar`: бейдж **`HARDCORE · BARE TERMINAL`** (`data-hardcore-badge`); у клиента —
  `Режим комнаты: Хардкор` (`data-room-hardcore`). В лобби индикатор показывают
  HostWaitingPanel, ожидание клиента и карточка активной сессии.
* `Taskbar`/`WindowManager`: кнопка Конструктора убрана из панели задач и «Пуска»;
  окно `builder` не рендерится и закрывается при входе в hardcore (включая
  сохранённую раскладку); Alt+2 заблокирован в `App`, `openWindow`/`focusWindow`/
  `sendToTerminal`/`focusBuilderTool` дополнительно защищены в store.
* Скрыты `TutorialAssistant`, `FirstMatchChecklist`, переключатели наставника в
  TopBar/Taskbar; `CommandBuilder` недоступен ни из одного окна.
* `maybeAppendExfilNotes`: при `view.hardcore` exfil не дописывается в Заметки;
  `NotesWindow` показывает пометку «хардкор · автозаметки отключены» и подсказку
  вести конспект вручную. Существующие рукописные записи не стираются.
* `ResultOverlay` и `PostMortem`: при `report.hardcore` — плашка
  **`ПРОЙДЕНО В РЕЖИМЕ ХАРДКОР (БЕЗ КОНСТРУКТОРА И ПОДСКАЗОК)`** (`data-hardcore-plaque`).
* Хотфикс меню режимов: `close()` теперь закрывает online-idle при X/Esc/клике по
  фону (раньше `session.mode === "idle"` блокировал закрытие, хотя кнопка «МЕНЮ»
  в HUD возвращает меню). Offline/error-диагностика остаётся закреплённой, X в ней
  disabled. Tooltip: «Закрыть (Esc). Вернуться можно через кнопку «Меню» в HUD».

## 2. Проверка

* **Rust-тесты: 382, 0 failed** — core 167 (+1 `hardcore_flag_is_projected_and_recorded_in_postmortem_report`),
  live 159, net 28 (+1 `hardcore_room_setting_is_inherited_by_client_and_views`),
  desktop 28 (+2: `hardcore_solo_projects_flag_and_blocks_mentor_hints`,
  `hardcore_host_flag_is_inherited_by_joining_client_and_blocked_hints`).
  Проверены `GameView.hardcore` для обеих сторон, `MatchReport.hardcore`, serde-
  совместимость старых снимков, наследование флага клиентом, `None` от
  `tutorial_hint`, обычный solo без хардкора по-прежнему получает подсказки.
* `cargo fmt --all -- --check` и `cargo clippy --workspace --all-targets -- -D warnings` чисты.
* `npm run build` — 69 модулей: JS 935.0 КБ / 255.8 КБ gzip (index 386.50/105.42,
  react 219.76/68.63, state 0.35/0.25, xterm 328.41/81.52), CSS 71.9/14.7 КБ;
  lazy Notes 2.98/1.49, Operations 15.55/4.97, Objectives 28.20/7.10 КБ.
* **CDP/UI, hardcore Solo:** чекбокс внутри `<details>`; старт с `hardcore:true`;
  в DOM бейдж `HARDCORE · BARE TERMINAL`; окна/иконки `builder` нет (в т.ч. после
  открытого до старта Конструктора), Alt+2 не открывает, в «Пуске» 6 приложений
  без Конструктора, наставника/чек-листа нет; `man nmap` печатает страницу,
  `nm` + Tab дополняется до `nmap `; JS-исключений нет.
* **CDP/UI, hardcore Host + Join:** хост включает чекбокс, создаёт комнату
  (`get_session_info.hardcore=true`), клиент входит по коду → `SessionInfo.hardcore=true`,
  оба получают бейдж, клиент — «Режим комнаты: Хардкор», Конструктора/наставника
  нет ни у кого; JS-исключений нет.
* **CDP/UI, меню режимов:** X закрывает online-idle, «МЕНЮ» в HUD открывает снова;
  Esc и клик по фону также закрывают; `data-hardcore-badge`/`data-room-hardcore`.
  Автоматический `/S`-тест установщика по-прежнему останавливает системный SmartScreen
  (установщик без подписи); release exe проверен smoke-тестом.
* `npm run smoke:network -- --exe=release/rvb-desktop.exe` — **PASS**
  (24 проверки, обычный non-hardcore Host/Join, без JS-исключений).
* **Актуальные после Stage 27:** release exe **6 476 800 Б**, SHA-256
  `A1732C7781EC317870B3023430B4137CD0E916083A2E2D0BD3F5830068B524AD`;
  NSIS **3 997 268 Б (3,81 МиБ)**, SHA-256
  `A6448D74274A24E5AA3EF8E6287EF7C2FD6943E4B5D68A78E0965F678A380E08`.
  Debug exe **23 589 376 Б**, SHA-256
  `84A5F3650B85E15DDF2B973F9C09C63D4579CD24BC9CA5C6BC5C59EB013AEA09`; копия в
  `%LOCALAPPDATA%\RvB\runtime\rvb-desktop.exe` обновлена и совпадает.
* Артефакты: `release/RVB-Console_0.1.0_x64-setup.exe`, `release/rvb-desktop.exe`,
  `release/SHA256SUMS.txt`, `release/README.txt` (обновлены).

## 3. Ограничения / что не проверено вживую

* Полный матч до экрана Result/PostMortem в hardcore-режиме не игрался; плашки
  привязаны к `report.hardcore` (backend-тест подтверждает флаг в `MatchReport`),
  компиляция и сборка проходят. `rematch` проверен по цепочке `matchConfig` →
  `startSolo`/`hostGame`; отдельный UI-прогон завершения матча не выполнялся.
* Автозаполнение Заметок отключено guard’ом в `maybeAppendExfilNotes` и
  `sendToTerminal`; полный exfil-сценарий в hardcore через CDP не проигрывался.
* Установщик не подписан; SmartScreen может показать «Неизвестный издатель».

## 4. Изменённые файлы (основное)

`crates/rvb-core/src/{view.rs,model/{state.rs,report.rs}}`,
`crates/rvb-live/src/engine.rs`, `crates/rvb-net/src/{lib.rs,protocol.rs,host.rs,client.rs}`,
`crates/rvb-net/tests/{protocol.rs,timeouts.rs,host_client.rs}`,
`src-tauri/src/{session.rs,commands.rs}`, `src-tauri/src/session.rs` (tests),
`crates/rvb-core/tests/state_and_views.rs`, `src/lib/{types.ts,ipc.ts}`,
`src/store/gameStore.ts`, `src/App.tsx`, `src/components/{LobbyModal,TopBar,Taskbar,WindowManager,NotesWindow,ResultOverlay,PostMortem,FirstMatchChecklist}.tsx`,
`README.md`, `docs/{STAGE-25.md,STAGE-24.md,STAGE-17.md,ARCHITECTURE.md,ENTRY-REAUDIT.md}`.
