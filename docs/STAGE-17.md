# Stage 17 — Спринты P1/P2 из ENTRY-AUDIT: наставник, разбор, доступность, FP-Undo

> **Исторический снимок.** Отчёт об этапе 17 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

Итерация 24 (21.12.2026). После P0-спринта («Передняя дверь», Stage 16)
продолжены P1/P2-пункты таблицы ENTRY-AUDIT: чек-лист первого матча,
последствия restore в preview, приоритеты после матча и короткий разбор,
читаемость + масштаб UI, подтверждение/Undo ложного срабатывания и защита
idle-лобби от Esc/offline.

## P1: первый матч и наставник

* <b>Чек-лист первого матча</b> (<code>FirstMatchChecklist.tsx</code>,
  <code>data-onboarding-checklist</code>) под GoalStrip:
  <b>1) Цели открыты → 2) Команда принята → 3) Разбор открыт</b>.
  Шаги считаются по реальному состоянию (окно целей / acceptedCommandSeq /
  reportViewed), а не по кликам. Кнопка «Пропустить» и завершение пишут
  <code>rvb.onboarding.v1 = {dismissed:true}</code>; новый матч снова
  показывает чек-лист, пока он не пройден/не пропущен.
  CDP: после старта R1 — шаг 1 done/2 pending; вставка примера + Enter →
  шаг 2 done и наставник свернулся в .mentor-pill; «Пропустить» скрыл
  чек-лист и записал localStorage.
* <b>Blue-подсказка первым шагом:</b> <code>blue_fog_hint</code> переписана
  как «цель + 3 шага» (найти улику → подтвердить → удержать 40 с/таймер) с
  упоминанием Standard fog и proactive-ловушек; body в карточке отображается
  с переносами строк.
* <b>reportViewed</b> в store выставляется при открытии PostMortem — шаг 3
  чек-листа и приоритет разбора используют один источник правды.
* <b>Mentor dock:</b> кнопка «Док слева/справа» (<code>data-mentor-dock-toggle</code>)
  переносит карточку/чип на левый край, освобождая SIEM; выбор хранится в
  <code>rvb.mentor.dock.v1</code> (<code>data-mentor-dock</code>).
* <b>Restore preview</b> (PreviewCard): при эффекте <code>start_restore</code>
  показывается <code>data-restore-consequences</code>: фактическая
  длительность <code>plan.duration_secs</code> (из
  <code>modifiers.restore_duration_sec</code>, default 45), data loss
  <code>restore_data_loss_sla</code>, возврат Online, судьба backdoors
  (clean/не clean), затирание улик и known_attackers, риск холостого Online-
  отката −10 в Standard, require_live_backup. CDP (Blue Standard solo):
  <code>restore --node web-public</code> → «Длительность: 45 с — из
  модификаторов… data loss SLA −0 … Риск холостого отката: узел Online в
  Standard fog — self-inflicted SLA −10…».
* <b>Training:</b> подписи в Solo и кампании честные — «Тренировка: открытая
  карта, без containment и инъекций». UI-логика не изменилась (Training —
  упрощённый поток), но теперь это сказано до запуска.

## P1: после матча — приоритет и короткий разбор

* <b>ResultOverlay:</b> primary-кнопка выбирается по ситуации:
  * кампания и победа + есть следующая → **«Следующая миссия → B2»**;
  * поражение, первый матч (пустой прогресс кампании/бонусов) или последняя
    миссия ветки → **«Разбор полётов»**;
  * иначе → «Повторить матч/миссию» (rematch сохраняет точные условия из
    matchConfig). Все кнопки получили data-атрибуты
    (<code>data-next-mission</code>, <code>data-rematch</code>,
    <code>data-report-open</code>), focus идёт на primary.
* <b>PostMortem:</b> сверху <code>data-debrief-summary</code> «Короткий
  разбор»: итог, <b>3 ключевых момента</b> (<code>data-key-moments</code> из
  не-фоновых событий: первый warning/critical, первое действие оператора,
  финальное событие + добор) и <b>1 урок</b> (<code>data-lesson</code>) —
  правило зависит от reason (BlueObjectivesCompleted / ThreatContained /
  MainObjectiveCompleted / TimeExpired / поражение). Ledger целостности
  свёрнут в <code>&lt;details data-ledger-details&gt;</code> «Подробнее ·
  ledger целостности…»; IntegrityChart и раскрытые цели остаются.
  CDP B1 win: после клика «Разбор полётов» — 3 момента, урок про чек-лист
  Blue, ledger details закрыт.

## P1: читаемость, масштаб UI, FP confirmation/Undo

* <b>Читаемость:</b> <code>.eyebrow</code> 8.5→10 px, <code>.chip</code>
  9→10 px; в TSX массово подняты <code>text-mist/55–70</code> до
  <code>text-mist/85</code> (10 файлов); кнопки инцидентов 22→28 px
  (<code>h-7</code>).
* <b>UI scale 100 / 115 / 130%</b>: пресеты в футере лобби
  (<code>data-ui-scale</code>, «Компактный 100%», «115%», «Крупный 130%»);
  хранится <code>rvb.uiScale.v1</code>; App применяет CSS-переменную
  <code>--rvb-ui-scale</code>, <code>#root { zoom; width/height: calc(100% /
  scale) }</code>. CDP: 115% → zoom 1.15, корень 1188×668 → визуально
  1366×768; 130% → zoom 1.3, 1051×591; скриншот 130% показал корректный
  лобби без обрезания; 1366×768 при 100% CTA кампании видна (626–666).
  <b>Stage 26:</b> эта проверка была неполной — на 115/130% лобби обрезалось,
  модалка не масштабировалась, окна обгоняли курсор; исправлено в
  <a href="STAGE-26.md">STAGE-26.md</a>.
* <b>FP:</b> [IncidentCards] действие «Ложное срабатывание» теперь требует
  inline-подтверждения (<code>data-fp-confirm</code>, «Да, ложное» /
  «Отмена»); для <code>false_positive</code> — «Отменить FP → В работе»
  (reopen), отозванные улики перечислены как <code>E#5, E#6…</code>
  (<code>data-retracted-evidence</code>), а не только числом.
  <b>Движок:</b> ручной FalsePositive больше не переоткрывается новым шумом:
  <code>record_incident_event</code> не переиспользует FP-инцидент
  (для is_contractor сохранено прежнее поведение), новое событие создаёт
  свежий инцидент. Проверено CDP: confirm → status false_positive остаётся
  спустя 4 с нового шума, инцидент #3 создан отдельно, улики E#5–7
  отозваны; «Отменить FP» → investigating, улики снова не retracted.
  Старые incident-тесты (включая contractor) проходят.

## P2: Esc в idle и offline-лобби

* <code>initBridge</code> при offline (нет Tauri IPC) и при ошибке соединения
  выставляет <code>lobbyOpen:true</code> — вместо пустого стола с баннером
  сразу показывается лобби с диагностикой.
* В idle-лобби Esc и клик по фону больше не закрывают его
  (<code>close()</code> не срабатывает при session.mode===idle/offline;
  Esc-обработчик и X используют ту же защиту). На активном матче поведение
  прежнее. CDP: leave_game → lobby (campaign) → Esc → лобби осталось открытым.
* **Обновление Stage 25:** защиту для online-idle сняли — X, Esc и клик по фону
  закрывают меню (кнопка «МЕНЮ» в HUD возвращает его). Offline/error-диагностика
  остаётся закреплённой, X в ней disabled. См. [STAGE-25.md](STAGE-25.md).

## Осталось (за рамками таблицы P0/P1/P2)

* Векторы ENTRY-AUDIT, не входившие в таблицу приоритетов: полноценная
  «Дебютная смена» на 5 шагов, «Полигон», F1-полевой устав и «?» в каждом
  окне, first-contact терминные карточки, доковый/перетаскиваемый наставник,
  PostMortem 2.0 с полной переработкой, behavior-деревья BotProfile,
  PvP-сиды, измерение воронки.
* Типографика: базовые eyebrow/chip и прозрачность подняты, но в разметке
  остаётся много inline <code>text-[8–9px]</code>; полный типографический
  проход и контрастная тема — отдельная задача.
* Blue-хинты: первый fog-хинт разбит на шаги; остальные сюжетные подсказки
  по-прежнему абзацами.

## Проверка и артефакт

* Rust: <b>348</b> тестов (core 161, live 136, net 27, desktop 24) — все
  проходят; fmt/clippy -D warnings чисты.
* UI: <b>64</b> модуля (FirstMatchChecklist + GoalStrip); JS eager 865.0 КБ /
  237.2 КБ gzip (index 317.19/87.05, react 219.76/68.63, state 0.35/0.25,
  xterm 328.41/81.52); CSS 69.3 КБ / 14.3 КБ gzip (65.17/13.25 + 4.13/1.05).
* <code>npm run smoke:network</code> — 24/24 PASS (повтор после единичного
  первого таймаута; см. «Осталось» по стабильности smoke).
* Сборка: Tauri debug exe <b>22 109 184 Б</b>, 21.12.2026 17:02:31,
  SHA-256 <b>6BDDC82BE001695BCC21E6021C7B3C1253290795C72B5EFC06E6368F9FFAF850</b>;
  runtime-копия совпадает.
* CDP (финальная сборка, fresh profile): R1 onboarding checklist 1→2 через
  mentor insert + Enter, skip в localStorage; restore preview consequences;
  Blue B1 win → PostMortem short debrief (3 moments + lesson + collapsed
  ledger); FP confirm → sticky false_positive + retracted E# → Undo →
  investigating; idle Esc stays in lobby; 1366×768 CTA, 115%/130% UI scale.
* Документы: этот файл, README, ARCHITECTURE, ENTRY-AUDIT (статус), всего
  24 md-файла.
