# Stage 15 — Полноэкранная оболочка по умолчанию и досрочное завершение Blue-кампании

> **Исторический снимок.** Отчёт об этапе 15 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

Итерация 22 (21.12.2026): иммерсивный режим «полный экран без рамок» включён по
умолчанию, добавлен выход/переключение F11 и кнопка выхода из приложения;
исправлен баг Blue-кампании, где матч ждал таймер после выполнения всех
обязательных задач.

## 1. Полноэкранный режим без рамок (по умолчанию)

* <code>src-tauri/tauri.conf.json</code>: окно <code>main</code> —
  <code>"fullscreen": true</code>, <code>"decorations": false</code>
  (сохранены <code>resizable</code>, fallback-размер 1440×900, center,
  <code>backgroundColor #05070a</code>).
* <code>src-tauri/src/lib.rs</code> setup дополнительно применяет
  <code>set_decorations(false)</code> и <code>set_fullscreen(true)</code> к
  главному окну при старте — даже если платформа проигнорирует config-хинт.
* <b>F11 / кнопка в HUD:</b> в <code>TopBar</code> добавлена кнопка
  <code>data-fullscreen-toggle</code> с состоянием <code>data-fullscreen</code>
  и обработчик <code>keydown F11</code>. Tauri-команды
  <code>toggle_fullscreen</code>, <code>get_fullscreen</code> (через
  <code>WebviewWindow::is_fullscreen/set_fullscreen</code>) и IPC-обёртки
  <code>toggleFullscreen/getFullscreen</code>. В браузере — fallback на
  <code>document.fullscreenElement</code>/<code>requestFullscreen</code>.
  После F11 в окне — 1440×900 borderless; состояние кнопки синхронизируется.
* <b>Без рамок, но управляемо:</b> <code>data-tauri-drag-region</code> на
  header HUD и блоке бренда позволяет перетаскивать окно в windowed-режиме;
  внизу лобби добавлена кнопка <b>«Выйти из приложения»</b>
  (<code>data-quit-app</code>, Tauri <code>quit_app → app.exit(0)</code>) —
  окно без нативной рамки больше не «запирает» игрока; подсказка про F11
  добавлена в футер лобби.
* <b>Проверка (CDP + Win32):</b> после запуска
  <code>get_fullscreen=true</code>, <code>innerWidth×innerHeight = 1707×960 =
  screen.width×screen.height</code>, <code>outer = inner</code>; Win32
  <code>GetWindowLong</code>: style <code>0x14000000</code>,
  <code>hasCaption=False</code>, <code>hasThickFrame=False</code>;
  <code>GetWindowRect = (0,0)–(1707,960)</code>. F11 → false, 1440×900,
  кнопка <code>data-fullscreen=false</code>, title «Полный экран · F11»; ещё
  F11 → снова true/1707×960. Кнопка «Выйти из приложения» завершила процесс
  (код выхода через <code>quit_app</code>).
* Ограничения: проверено на Windows/WebView2; состояние «вышел из fullscreen»
  не запоминается — каждый запуск снова стартует в полном экране (по
  умолчанию). В windowed-режиме рамки нет, перетаскивание — за HUD-шапку.

## 2. Blue-кампания: победа сразу после выполнения всех обязательных задач

* <b>Причина:</b> <code>MatchEngine::finish_if_needed</code> завершал матч
  только по Red main / integrity 0 / containment (Standard) / таймеру;
  <code>CampaignState::required_tools_done()</code> для Blue проверялся только
  как факт в UI и не приводил к победе. Blue-миссии B1–B5 после выполнения
  чек-листа ждали 780 с.
* <b>Исправление:</b> новый <code>VictoryReason::BlueObjectivesCompleted</code>
  (serde <code>blue_objectives_completed</code>). В
  <code>finish_if_needed</code> после Red main/integrity и до containment:
  если <code>campaign.meta.branch == Blue</code>, <code>required_tools</code>
  непуст и <code>required_tools_done()</code> — немедленно
  <code>finish(Team::Blue, BlueObjectivesCompleted, now)</code>.
  * <b>B6-финал</b> имеет пустой <code>required_tools</code> (финальный экзамен
    без чек-листа) и <b>не</b> автопобеждает на t=0 — для него остаются
    таймер/containment; условие <code>!required_tools.is_empty()</code>
    защищает это.
  * Стандартные solo/бонус/сетевые матчи (<code>campaign=None</code>) и
    Red-кампания не затронуты; priority: Red main → integrity 0 → Blue
    objectives → containment → timer.
  * В <code>finish</code> текст SIEM/RedConsole: «все обязательные задачи Blue
    выполнены — миссия завершена досрочно».
* <b>UI:</b> <code>VICTORY_REASON_TEXT.blue_objectives_completed</code> =
  «Все обязательные задачи Blue выполнены — миссия завершена досрочно»;
  <code>ResultOverlay</code> показывает пояснение «Все обязательные задачи
  Blue выполнены — куратор закрыл миссию досрочно, ждать таймер не нужно»;
  PostMortem использует тот же словарь; TS <code>VictoryReason</code>
  расширен.
* <b>Тесты:</b> <code>b1_only_lists_firewall_tools_and_uses_ufw_alias_for_mastery</code>
  теперь после iptables+ufw проверяет <code>engine.is_finished()</code> сразу,
  <code>winner=Blue</code>, <code>reason=BlueObjectivesCompleted</code>,
  <code>finished_at_ms &lt; 700_000</code> (без advance до таймера). В
  <code>final_exam_missions_open_the_whole_arsenal_and_have_no_required_checklist</code>
  добавлена проверка <code>!engine.is_finished()</code> на t=0 для B6/R6 —
  пустой чек-лист не должен давать мгновенную победу. Все 8 campaign-тестов
  проходят.

## 3. Проверка и артефакты

* Rust: <b>348</b> тестов (core 161, live 136, net 27, desktop 24) — все
  проходят; <code>cargo fmt --check</code>, <code>clippy --workspace
  --all-targets -- -D warnings</code> чистые.
* <code>npm run build</code>: 62 модуля; UI JS 841.3 КБ / 230.6 КБ gzip eager
  (index 292.78/80.23, react 219.76/68.63, state 0.35/0.25, xterm 328.41/81.52);
  CSS 68.5 КБ / 14.2 КБ gzip.
* <code>npm run smoke:network</code> — 24/24 PASS (после fullscreen-сборки).
* Сборка: Tauri debug exe <b>22 099 456 Б</b>, 21.12.2026 15:29:56,
  SHA-256 <b>16F3B1F93B6A7DAAD67D252C799431F96BF8299A07447497EB8AED4B0B8F35EF</b>;
  runtime-копия обновлена и совпадает.
* Документы: этот файл, README и ARCHITECTURE обновлены; STAGE-14 — полировка
  и 23 инструмента/бонус остаются в силе.

## 4. Что осталось

* Behavior-деревья BotProfile, модель учёток/MFA/lockout, новые топологии,
  «Окно изменений»/«Тихий четверг», PvP-сиды, ветвление кампании,
  Post-Mortem 2.0 — будущие идеи, не входят в этот спринт.
* Полноэкранный режим проверен на Windows/WebView2; запоминание выбранного
  режима между запусками не делалось (по умолчанию — fullscreen).
* Blue-победа по чек-листу относится только к кампанийным B1–B5; B6 — экзамен
  без чек-листа (таймер/containment).
