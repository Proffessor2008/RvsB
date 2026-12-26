# Stage 16 — Спринт «Передняя дверь» (P0 из ENTRY-AUDIT)

> **Исторический снимок.** Отчёт об этапе 16 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

Итерация 23 (21.12.2026). Закрыт сфокусированный P0-спринт по аудиту входа:
цель всегда на экране, R1 как рекомендованная дверь, чистый Solo, точный
rematch/следующая миссия, наставник «в 2 клика», SIEM с вкладками и
локализацией, синхронизация противоречивых текстов. Полный перечень
оставшихся P1/P2-идей — в конце документа.

## 1. Цель всегда перед глазами

* <b>Автооткрытие «Целей»:</b> <code>fetchViewNow</code> при первом снимке
  нового running-матча вызывает <code>openWindow("objectives")</code>, если
  окно закрыто/свёрнуто. Работает для Solo, кампании, бонуса и сети.
* <b>Закреплённая строка наряда</b> <code>GoalStrip.tsx</code> под TopBar
  (<code>data-goal-strip</code>, <code>data-goal-text</code>,
  <code>data-goal-step</code>):
  * Red — главная цель (<code>objectives.red_main.title</code>) и текущий шаг:
    обязательные утилиты кампании → <code>recon_targets</code> (узлы/шум) →
    access/Root/файл;
  * Blue — «удержать инфраструктуру…» и шаг: чек-лист кампании → чистое окно
    удержания (остаток секунд) → подтверждённая угроза → открытые инциденты →
    подозрения/подтверждённые узлы → подсказка про tcpdump/ps/sessions;
  * кнопка «Цели» открывает окно; при результате — «Матч завершён».
* <b>ObjectivesWindow:</b> у Red главная цель (<code>ObjectiveCard main</code>)
  теперь выше CampaignBlock/брифинга. Для Blue добавлен блок
  <code>data-blue-victory</code> «Условия победы Blue»: удержание 40 с чистоты
  (подтверждённая угроза + нет Compromised/Restoring, Red-доступа/pivots и
  активных Red-задач), таймер, чек-лист кампании, целостность 0% → Red; в
  Training — явная пометка, что containment/инъекции отключены.
* В Standard fog вместо «Затронуто: 0» — <code>data-blue-belief-summary</code>:
  <b>Подтверждено / Подозрение / Нет данных</b> по NodeBelief (data-belief-count
  confirmed/suspected/no_data) + пояснение, что это оценка по уликам;
  «Затронуто» остаётся только в Training/открытой карте.

## 2. R1 как главная дверь + чистка Лобби

* <b>Первый запуск:</b> при пустых <code>campaignCompleted</code> и
  <code>bonusCompleted</code> лобби открывается на вкладке <b>«Кампания»</b>
  (<code>data-lobby-default-tab="campaign"</code>); иначе — Solo, как раньше.
* <b>R1 recommended:</b> на первой неосвоенной миссии ветки — бейдж
  «РЕКОМЕНДУЕТСЯ ДЛЯ СТАРТА» (<code>data-recommended-badge</code>), карточка
  получает <code>data-recommended="true"</code>; при первом запуске это R1.
* <b>Прогресс:</b> строка <code>data-campaign-progress</code> «Освоено N/12 ·
  следующая R1 · Внешний контур»; при всех 12 — «курс пройден». Селектор
  миссии по умолчанию — первая неосвоенная.
* <b>CTA над сгибом:</b> CampaignPanel переставлен: сводка выбранной миссии
  → компактный переключатель тренировки (Blue) → CTA «Начать миссию · R1» →
  подсказка → брифинг/чипы ниже. Бонус «Личность» — <b>свёрнутый аккордеон</b>
  по умолчанию (<code>data-bonus-toggle</code>, <code>data-bonus-open</code>,
  <code>aria-expanded</code>): заголовок + бейдж прогресса; содержимое
  (3 карточки/описание) раскрывается кликом. Замер CDP 1366×768: CTA
  top=625/bottom=665 при viewport 768 — <b>видна без скролла</b>; бонус
  свёрнут. После раскрытия — 3 карточки.
* <b>Solo cleanup:</b> на первом экране — Сторона, Сложность, одна строка
  сводки (<code>data-solo-summary</code> «СОЛО · RED vs AI · Специалист ·
  тренировка… · канон Iron Harbor»), CTA (<code>data-solo-start</code>).
  Паспорт противника, Archetype+Seed и тренировка убраны в
  <code>&lt;details data-solo-advanced&gt;</code> «Дополнительные параметры
  смены». Сырые <code>noise_tolerance/bluff_probability/…</code> и
  <code>StdRng</code> из лобби удалены; в спойлере — имя, honest-summary и
  пометка «живой паспорт поведения: коэффициенты шума, блефа, настойчивости и
  паранойи реально управляют behavior-деревьями AI; сырые числа скрыты»
  (актуализировано Stage 24; ранее было «пассивный портрет»). Замер 1366×768:
  CTA bottom=470, spoiler закрыт, скролл 490. BOT_PASSPORT/BotProfile.summary
  синхронизированы с реальными действиями профилей и не обещают canary/изоляцию.
  Подпись тренировки честная: «открытая карта, без containment и инъекций».

## 3. rematch(), «Следующая миссия →» и синхронизация текстов

* В gameStore добавлен <code>matchConfig: MatchConfig</code> (mode: solo /
  campaign / bonus / host / client, team, difficulty, fogMode, blueprint,
  scenarioId, missionId, isBonus) — заполняется при каждом успешном старте
  (startSolo/startCampaign/startBonusMission/hostGame/joinGame).
* <code>rematch()</code> теперь повторяет <b>ровно те же условия</b>:
  campaign → startCampaign(scenarioId, fogMode); bonus → startBonusMission
  (missionId); solo → startSolo(team, difficulty, fogMode, blueprint); host →
  hostGame(team). Fallback для старых сессий использует view.fog_mode,
  view.blueprint, а не дефолты. Исправлено: Blue-кампания не уходит молча в
  Training, blueprint и бонус не теряются.
* <code>nextCampaignMission()</code>: следующая миссия той же ветки по
  mission_number (R1→R2…, B1→B2…, R5→R6, B5→B6); в ResultOverlay — primary
  кнопка <b>«Следующая миссия → B2»</b> (<code>data-next-mission</code>), а
  rematch становится вторичной «Повторить миссию». Для не-кампании —
  «Повторить матч»/primary; title описывает сохранение условий.
* Тексты:
  * PostMortem rating: «Blue: 55% устойчивость (resilience) + 25% дисциплина +
    20% выживание/удержание»; Ledger SelfInflictedSla включает холостой 10,
    бан подрядчика 15, ложный бан spoof 15, data loss restore 5–15, SLA;
  * report.rs: survival value/детали по фактическому reason (TimeExpired →
    «до конца таймера», ThreatContained → «удержание 40 с»,
    BlueObjectivesCompleted → «цели Blue выполнены»), detail «Вклад 20%»;
    self-inflicted detail дополнен data loss/spoof; summary «Blue победила…»;
  * toolManual: 21 → 23 утилиты;
  * restore: Builder/hints/NetworkGraph — длительность из
    <code>modifiers.restore_duration_sec</code> (default 45, OldBackup 60–90),
    data loss 5–15, холостой Online-откат −10 и затирание улик,
    require_live_backup; air-gap/restore подписи больше не «всегда 45»;
  * «полная карта Blue» в OperationsWindow/NetworkGraph заменена на «оценка
    по уликам» для Standard и «открытая карта» для Training; лобби Blue
    упоминает 40 с containment.

## 4. Наставник «в 2 клика» + разгрузка SIEM

* <b>Вставить пример:</b> в карточке наставника (при hint.example) —
  кнопка <code>data-mentor-insert-example</code> «Вставить пример в
  терминал»: вызывает <code>sendToTerminal(example, "main")</code>, открывает
  терминал и кладёт команду в draft; игрок сам нажимает Enter. Кнопка
  «Открыть в конструкторе» сохранена.
* <b>Автосворачивание:</b> в store — <code>acceptedCommandSeq</code>
  (увеличивается при успешном submitLine, сбрасывается стартом матча).
  TutorialAssistant после первого принятого командного сабмита сворачивает
  карточку в компактный <code>.mentor-pill</code>; новый матч снова раскрывает.
* <b>Свежесть подсказки:</b> hintSignature включает belief-состояния узлов,
  evidence (id/kind/is_retracted/actor_ip), incidents (id/status/
  resolution_note) и containment (first_confirmed_at/threat_seen/clean_since)
  — после FalsePositive/CounterProof наставник обновляется, а не 12 с держит
  устаревший совет.
* <b>SIEM:</b> у Blue — вкладки <code>data-siem-tabs</code>:
  «Инциденты (N)» (<code>data-siem-tab="incidents"</code>, IncidentCards
  embedded, <code>data-incidents-embedded</code>) и «Поток логов»
  (<code>data-siem-tab="stream"</code>, фильтры+лента+футер). Инциденты больше
  не отнимают высоту у ленты. У Red вкладок нет — сразу поток.
* IncidentCards: статусы локализованы — <b>Новый / В работе / Закрыт / Ложное
  срабатывание</b>; действия — «Взять в работу», «Закрыть», «Ложное
  срабатывание»; удалён текст «status RPC без затрат CPU/времени»; добавлена
  однострочная <code>data-fp-legend</code> («…отзывает улики, убирает IP из
  known_attackers и переводит оценку узла в Нет данных; Закрыть — только
  ярлык; CounterProof закрывает спуфинг автоматически»); чип ПОДРЯДЧИК вместо
  title; для FP — «отозвано улик: X из Y»; кнопки 26 px.
* <b>CDP-проверка:</b> у B1 появились вкладки «Инциденты (1)»/«Поток логов»;
  embedded-вид с легендой и локализованными статусами; переключение на поток
  возвращает ленту; старого RPC-текста нет. Кнопка insert вставила
  <code>iptables … --node web-public</code> в терминал; Enter → job принят,
  goal-step сменился на ufw, наставник свернулся в <code>.mentor-pill</code>.

## 5. Проверка и артефакт

* Rust: <b>348</b> тестов (core 161, live 136, net 27, desktop 24) — все
  проходят; <code>cargo fmt --check</code>, <code>clippy -D warnings</code>
  чисты. (Изменения этого спринта — UI/store; Rust-тексты report/hints
  проверены полным прогоном.)
* <code>npm run build</code>: 63 модуля (новый GoalStrip); JS eager 855.2 КБ /
  234.5 КБ gzip (index 306.68/84.11, react 219.76/68.63, state 0.35/0.25,
  xterm 328.41/81.52); CSS 68.7 КБ / 14.2 КБ gzip (64.57/13.16 + 4.13/1.05).
* <code>npm run smoke:network</code> — 24/24 PASS (после перезапуска; первый
  прогон дал разовый флейк).
* <b>CDP-сценарии:</b>
  * fresh profile → default tab campaign, progress 0/12 + next R1,
    recommended R1 badge, bonus collapsed; 1366×768 CTA visible (625–665),
    bonus opens to 3 cards;
  * Solo → summary, CTA visible (bottom 470), spoiler closed; raw numeric
    parameters and StdRng absent; details shows passport without numbers;
  * R1 CTA → GoalStrip «Цель: Разведать внешний контур · Текущий шаг:
    Применить обязательные шаги: nmap», Objectives window auto-opened
    (data-window="objectives"), «Главная цель» before briefing;
  * Blue B1 (Standard) → GoalStrip «…iptables, ufw», data-blue-victory,
    belief summary 0/0/7, no visible «Затронуто» counter;
  * B1 won at 9 s (reason blue_objectives_completed) → ResultOverlay
    «Следующая миссия → B2» + «Повторить миссию»; rematch B1 → same Blue
    Standard; repeat win → next mission → B2 Standard running;
  * R1 rematch also verified (R1 Red Training, store-launched config);
  * SIEM tabs/локализация/легенда as above; mentor insert + Enter.
* Сборка: Tauri debug exe <b>22 105 600 Б</b>, 21.12.2026 16:29:31,
  SHA-256 <b>4B59F3B68B35372BE1B2EFFFD23B428ACDE9E2628B8C1E500C3E2E3A8D6EAC60</b>;
  runtime-копия обновлена и совпадает.
* Документы: этот файл, README и ARCHITECTURE; 23 md-файла, 128 внутренних ссылок, битых нет.

## 6. Не входило в этот P0-спринт (из ENTRY-AUDIT)

* Гид «Дебютная смена» (5 шагов, <code>rvb.onboarding.v1</code>), чек-лист
  1–2–3 первого матча, отдельный «Полигон», UI-масштаб 100/115/130% и
  «Компактный/Крупный» пресет, доковый/перетаскиваемый наставник.
* Предпросмотр последствий restore прямо в Constructeur preview (холостой −10,
  data loss, потеря улик) — сейчас эти последствия объяснены в описании
  restore/hints, но не вычисляются в preview.
* Разделение Training на «прозрачную карту» и «упрощённые правила» — сделана
  только честная подпись.
* Карточки «первого контакта» для терминов, «?» в каждом окне, F1-устав.
* ~~BotProfile → реальные behavior-деревья~~ — реализовано в Stage 24
  ([STAGE-24.md](STAGE-24.md)): параметры паспортов управляют RedAi/BlueAi;
  политика PvP-сидов, PostMortem 2.0 (3 ключевых момента/урок сверху),
  полноценный onboarding-фаннел — вне P0-спринта.
* Ответы/подтверждения undo для ложного срабатывания и показ отозванных E#
  в drawer — добавлены легенда, счётчик отозванных улик и авто-FP
  CounterProof; отдельный undo не делался.

## 7. Финальный релиз Stage 24 — актуализация STAGE-16

* **BotProfile больше не описательный.** RedAi/BlueAi получают паспорт
  (BotProfile::for_difficulty) и используют noise_tolerance (T4/T3/T2,
  hydra 64/16/2), bluff_probability (spoof-log APT-41), persistence_priority
  (persistence после kill; Intern — нет), paranoia_threshold (реакция Blue:
  L1 только Critical/явный атакующий, Параноик — DROP по Warning без tcpdump,
  Threat Hunter — tcpdump→CounterProof, sessions/revoke→restore, honeypot) и
  tool_weights (dd/forkbomb LockBit-Sim, exfil/Blind Targeting APT-41, форензика
  Threat Hunter). Подробный отчёт и тесты — [STAGE-24.md](STAGE-24.md).
* **Лобби:** подсказка спойлера заменена на «живой паспорт поведения…»;
  BOT_PASSPORT/BotProfile.summary обновлены под реальные действия; сырые
  числа по-прежнему скрыты. Пункты этого отчёта про «пассивный портрет»
  относятся к состоянию Stage 16 и заменены финальным релизом.
* **Документация:** README получил оглавление и актуальные счётчики (23
  утилиты = 13 Red + 10 Blue; кампания 12 миссий + бонус «Личность» 3; Solo /
  Полигон / Host-Join; Split Rating 55/25/20); CAMPAIGN.md и ARCHITECTURE.md
  синхронизированы. Новый логотип RED//BLUE заменил прежний split-chevron
  (BrandMark, favicon, app-icon и весь icon set).
* **Проверка финального релиза:** cargo test --workspace — 378 тестов (0
  failed), fmt/clippy чисты; npm run build — 69 модулей; npm run smoke:network
  — PASS; exe 22 943 232 Б, SHA-256
  87007E2B455ACEA0010973A29308039A979343849B49F4E9CE489475C945C303.
