# Stage 18 — Подготовительное время перед каждым матчем (20 с, мир заморожен)

> **Исторический снимок.** Отчёт об этапе 18 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

Итерация 25 (21.12.2026). Перед стартом любого реального матча теперь идёт
20-секундное окно подготовки: игрок изучает цели, задачи и условия, а ввод,
изменения и использование любых механик заблокированы. Мир, таймер, AI,
задачи и фоновый трафик в это время не двигаются.

## 1. Модель и движок

* <code>MATCH_PREPARATION_SECS = 20</code> (<code>rvb-core/model/state.rs</code>);
  <code>GameState.preparation_remaining_ms: u64</code> (serde default 0 —
  старые состояния/тесты без подготовки работают как раньше);
  <code>GameState::is_preparing()</code>, <code>preparation_seconds_left()</code>.
  <code>GameView.preparation_remaining_ms</code> отдаётся обоим клиентам.
* <code>MatchEngine::arm_preparation(secs)</code> — можно вызвать в Lobby (хост
  ждёт клиента) или после start_match; <code>advance(delta)</code> сначала
  списывает <code>preparation_remaining_ms</code> и только потом накапливает
  обычные 100-мс тики. Пока идёт подготовка: <code>clock.elapsed_ms == 0</code>,
  нет тиков мира (фоновый трафик, инъекции, SLA, AI, задачи не идут).
  Остаток delta после нуля переносится в первый настоящий тик (тест: 2050 мс
  подготовки → остаток 50 мс → следующий тик даёт elapsed=100).
* <b>Блокировка ввода на бэкенде:</b>
  * <code>plan_parsed</code> (preview и submit) возвращает
    <code>MatchNotRunning</code> с сообщением «Подготовка к матчу: осталось N с.
    Команды и изменения недоступны до старта.» + hint;
  * <code>cancel_job</code>, <code>emergency_airgap</code>,
    <code>update_incident_status</code> — тот же preparation_error();
  * поэтому даже в обход UI команда/изменение не проходят.
* <b>Включение для реальных запусков:</b> Tauri-команды
  <code>start_solo</code>, <code>start_bonus_mission</code>,
  <code>start_campaign</code>, <code>host_game</code>, <code>reset_game</code>
  после успешного старта вызывают <code>AppState::arm_preparation(...)</code>.
  Для Solo/Campaign/Bonus — движок текущей сессии; для Host — подготовка
  вооружается в Lobby и начинает идти с момента входа клиента
  (<code>HostSession::arm_preparation</code> → <code>MatchEngine</code>).
  Клиент получает countdown через обычный GameView хоста. Прямые вызовы
  <code>AppState::start_*</code> в юнит-тестах подготовки не получают (0 мс)
  — это сохраняет 348 старых тестов; для новых есть <code>arm_preparation</code>
  и отдельные тесты.

## 2. UI: полноэкранное окно подготовки

<code>PreparationOverlay.tsx</code> (монтируется в App над всеми окнами,
<code>fixed inset-0 z-[1500]</code>, <code>data-preparation-overlay</code>,
<code>role="dialog" aria-modal="true"</code>) показывается, пока
<code>view.phase === "running" && preparation_remaining_ms > 0</code>:

* шапка: «ПОДГОТОВКА К МАТЧУ · НИЧЕГО НЕ ВВОДИТСЯ», название сценария,
  сторона, режим тумана, сложность AI, имя паспорта противника;
* крупный обратный отсчёт <code>data-prep-countdown</code> (00:20 … 00:01;
  <code>data-prep-remaining</code>) и «матч начнётся автоматически»;
* <b>Red:</b> <code>data-prep-goal="red"</code> — карточка главной цели
  (<code>data-prep-objective="main"</code>: тип, узел, extra, название,
  описание) и дополнительные задачи-диверсии;
* <b>Blue:</b> <code>data-prep-goal="blue"</code> — директива SOC и
  «Условия победы Blue»: удержание 40 с чистоты, таймер, чек-лист кампании,
  целостность 0% → Red; для Training — честная пометка об отключённом
  containment;
* <b>Кампания:</b> <code>data-prep-campaign</code> — код/операция/куратор,
  обязательные шаги и новые утилиты;
* <b>Условия смены:</b> длительность, туман, стартовая целостность,
  модификаторы (telemetry delay / restore duration / data loss / live backup /
  exfil), blueprint archetype+seed;
* напоминание: во время подготовки команды, preview, отмена задач, air-gap и
  изменение инцидентов отклоняются, таймер и мир заморожены.
* <b>Фокус и ввод:</b> overlay при монтировании забирает фокус (tabIndex=-1) и
  каждые 500 мс удерживает его; capture-keydown перехватывает все клавиши,
  кроме F11; глобальные Alt+1..7/Ctrl+\` в App отключены при preparation.
  Указатель перекрыт overlay. По истечении countdown overlay исчезает,
  Windows «Цели» (автооткрытые) и GoalStrip уже видны; ввод открывается.
* <code>FirstMatchChecklist</code> и <code>GoalStrip</code> остаются под
  overlay и появляются сразу после старта.

## 3. Проверка

* Rust: <b>351</b> тест (core 161, live 138, net 27, desktop 25):
  * <code>stage18_preparation.rs</code> — 2: полный цикл (arm 3 с → preview/
    submit/cancel/airgap/incident отклонены с текстом «Подготовка к матчу…»;
    advance 2999 → prep=1, elapsed=0, logs не изменились; advance 1 → prep=0,
    still elapsed 0, preview разрешён; advance 100 → elapsed=100) и перенос
    остатка 2050→50→100 мс;
  * Tauri: <code>arm_preparation_sets_visible_countdown_for_solo_launches</code>
    (view.preparation_remaining_ms 15–20 с; preview заблокирован).
* CDP (R1, fresh profile): overlay появился с remaining=20, цель «Разведка
  контура», цели/диверсии/кампания/условия и подсказка о блокировке; фокус на
  overlay; preview_command и submit_command вернули
  <code>match_not_running</code> «Подготовка к матчу: осталось 16 с…»;
  elapsed=0, jobs=0, logs=0; через 1.2 с elapsed всё ещё 0, countdown 15;
  после отсчёта overlay закрыт, elapsed≈1000, preview OK, Objectives открыты,
  GoalStrip показывает текущий шаг.
* <code>npm run smoke:network</code> — PASS с новым шагом 2b: у обоих окон
  появляется overlay, фокус удерживается, таймер не идёт; smoke ждёт 20 с,
  затем обычные шаги 3–7 выполняются. Проверка lobby-диалогов обновлена
  (prep overlay — тоже role=dialog, но не lobby-диалог).
* UI: <b>65</b> модулей; JS eager 876.2 КБ / 240.1 КБ gzip (index
  327.65/89.66, react 219.76/68.63, state 0.35/0.25, xterm 328.41/81.52);
  CSS 69.6 КБ / 14.4 КБ gzip (65.47/13.30 + 4.13/1.05).
* Сборка: Tauri debug exe <b>22 117 888 Б</b>, 21.12.2026 18:30:41,
  SHA-256 <b>069EA2508D547CFA91D46F834AA0AA871C0075191E035B68D329E850899A393D</b>;
  runtime-копия обновлена и совпадает.
* Документы: этот файл, README, ARCHITECTURE; 25 md-файлов.

## 4. Границы

* Длительность фиксирована 20 с; кнопки «пропустить подготовку» нет по
  требованию «нельзя ничего вводить/менять» (при необходимости позже можно
  сделать настройку длительности).
* Подготовка не применяется к прямым вызовам <code>MatchEngine</code>/
  <code>AppState::start_*</code> в тестах и self-play без UI; все реальные
  запуски (solo, campaign, bonus, host/join, reset) её получают.
* Таймер матча стартует с 00:00 после подготовки; оставшееся время матча
  отсчитывается от <code>duration_secs</code> (в подготовке оно не убывает).
* Все прочие ограничения Stage 16–17 (векторные пункты ENTRY-AUDIT) остаются
  в силе.
