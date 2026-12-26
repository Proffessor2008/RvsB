# Stage 19 — Исправления аудита: ветка кампании, чек-лист, Training, крайние случаи и доработка подготовки

> **Исторический снимок.** Отчёт об этапе 19 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

Итерация 26 (21.12.2026). Закрыты конкретные недочёты, найденные после Stage 18:
ветко-зависимый прогресс, застревание чек-листа, противоречия Blue Training,
ошибки после матча, ярлыки инцидентов, остатки сырых терминов, пробелы
Builder/man/hints, мелкая типографика и перегруженная подготовка без
возможности пропуска.

## 1. Кампания: ветка, «следующая», рекомендация

* <code>CampaignPanel</code>: <code>nextMission</code> теперь ищется только
  среди <code>missions = catalog.filter(branch === active)</code>.
  Прогресс-строка показывает и ветку, и общий итог:
  <code>ВЕТКА BLUE: ОСВОЕНО 0/6 · всего 1/12 · следующая: B1 · Периметр под
  огнём</code> (<code>data-campaign-branch</code>,
  <code>data-campaign-branch-progress</code>, <code>data-campaign-next</code>).
* Бейдж «РЕКОМЕНДУЕТСЯ ДЛЯ СТАРТА» (<code>data-recommended-badge</code>)
  остаётся только на <b>первой миссии ветки</b> (<code>mission_number === 1</code>,
  не освоена): после R1 он не переезжает на R2; при переходе на Blue —
  B1. Селект по умолчанию — recommended → branch next → первая миссия.
* CDP: <code>rvb.campaign.v1</code> с R1 → Red 1/6, next R2, бейджей нет;
  Blue 0/6, next B1, recommended/badge = B1.

## 2. Чек-лист первого матча больше не застревает

* <code>FirstMatchChecklist</code>: шаг 3 = <code>reportViewed || result</code>
  («Разбор/итоги открыты»); при появлении результата/итогов чек-лист
  автоматически закрывается и пишет <code>rvb.onboarding.v1 =
  {dismissed:true}</code>, даже если игрок нажал primary «Следующая миссия →»
  и не открывал PostMortem.
* Дополнительно: смена <code>match_id</code> (переход в новый матч) также
  автоматически скрывает незакрытый чек-лист; после первого результата/нового
  матча «Первый матч: 3 шага» не появляется.
* CDP: B1 → победа → overlay результата: <code>data-onboarding-checklist</code>
  отсутствует, localStorage dismissed=true.

## 3. Blue Training без противоречий

* <code>GoalStrip</code>: для Blue в Training цель — «Удержать инфраструктуру
  до конца таймера» (без «подтвердить угрозу и 40 с чистоты»); в Standard —
  прежняя цель с containment. Кампанийная цель — «выполнить задачи и удержать
  инфраструктуру».
* <code>PreparationOverlay</code> Blue: в Training не выводит условие
  удержания/40 с; показывает таймер, чек-лист (если есть), целостность 0% →
  Red и пометку «Тренировка: открытая карта, без удержания и инъекций».
  В Standard условие удержания показывается.
* <code>ObjectivesWindow</code> «Условия победы»: строка удержания 40 с —
  только в Standard; Training-пометка без «40 с» и containment.
* CDP Blue B1 Training: prep не содержит «Удержание»/«40 с»; после skip
  GoalStrip: цель «выполнить задачи и удержать инфраструктуру», шаг
  «iptables, ufw», без 40 с/containment.

## 4. Краевые ошибки после матча

* <b>Урок PostMortem</b> теперь зависит от стороны оператора и исхода:
  Red-победа не объясняет «что надо было делать Blue»; для Red/Blue,
  победы/поражения и каждого reason (MainObjectiveCompleted, ThreatContained,
  BlueObjectivesCompleted, TimeExpired, IntegrityDepleted) — свой текст.
* <b>«Следующая миссия →»</b> показывается только после победы
  (<code>showNext = nextMission && won</code>); после поражения primary —
  «Разбор полётов».
* <b>Сетевой клиент:</b> <code>session.mode === "client"</code> → кнопка
  «Повторить матч» скрыта (хост владеет комнатой); primary — разбор, остаётся
  «В меню». Хост-rematch не затронут.
* <b>Ярлыки инцидентов:</b> для <code>closed</code> —
  «Переоткрыть → В работе»; для <code>false_positive</code> —
  «Отменить FP → В работе».
* <b>report.rs:</b> фраза resilience заменена на «55% рейтинга Blue:
  устойчивость к net-потере от атаки (outage − recovery = N очк.); чем меньше
  net-потеря, тем выше балл» — без противоречия «не наказывает за ущерб Red».

## 5. Сырые термины, Builder/man, наставник, EFFECT_LABELS

* В UI-текстах убраны: «победа по containment» → «победа по удержанию»,
  <code>known_attackers</code> → «список известных атакующих»,
  <code>Standard fog</code> → «стандартный туман», <code>Training</code> →
  «Тренировка», <code>preview_command</code>/<code>submit_command</code> →
  «проверка команды»/«отправить команду», <code>get_session_info</code>/
  <code>get_game_view</code>/<code>get_tutorial_hint</code>/
  <code>get_campaign_catalog</code> — заменены на «состояние/снимок матча/
  подсказка/каталог миссий». Обновлены LobbyModal. CommandBuilder,
  SiemLogsWindow, TutorialAssistant, TerminalWindow, App, NetworkGraph,
  OperationsWindow, ObjectivesWindow, IncidentCards, PostMortem, hints.rs.
* <b>shred --spoof-ip:</b> добавлено поле Builder (IPv4-валидация, compose);
  строка syntax/example/description; man-страница строится из BuilderSpec и
  автоматически показывает флаг, предупреждение о tcpdump/CounterProof и
  штрафе за бан подставного IP.
* <b>sessions/revoke у наставника:</b> новый <code>blue_session_hint</code>
  вызывается первым в обоих Blue-путях: при видимых подозрительных
  процессах/backdoor — <code>sessions --node &lt;id&gt;</code> (Warning
  подтверждает компрометацию); после записи sessions — конкретный
  <code>revoke --node &lt;id&gt; --session &lt;PID&gt;</code>; для backdoor —
  явная отсылка к <code>restore --clean-backdoors</code>.
* <b>EFFECT_LABELS:</b> добавлены <code>spoof_log</code> — «подмена логов
  (spoof-log)», <code>list_sessions</code> — «список сессий»,
  <code>revoke_session</code> — «отзыв сессии»; TS-тип EffectIntent дополнен
  вариантами spoof_log/list_sessions/revoke_session.

## 6. Типографика

* Все inline-объявления <code>text-[Npx]</code> с N &lt; 10 в TSX подняты до
  <code>text-[10px]</code>: было 320 (из 543 после правок), стало <b>0</b>
  объявлений &lt;10 px; 18 файлов. Базовые .eyebrow/.chip — 10 px (Stage 17).
* Проверка 1366×768 после увеличения: CTA кампании «Начать миссию · R1»
  по-прежнему видна без скролла (top 650 / bottom 690); панель 724 px.
  UI-scale 100/115/130 сохранён.

## 7. Окно подготовки: короче и с пропуском

* <b>Пропустить подготовку:</b> кнопка <code>data-prep-skip</code> в overlay
  (скрыта только у сетевого клиента — «подготовку пропускает хост»).
  Backend: <code>MatchEngine::skip_preparation</code> (0 → prep, следующий
  advance тикает), <code>HostSession::skip_preparation</code>,
  <code>AppState::skip_preparation</code>, Tauri <code>skip_preparation</code>,
  IPC <code>skipPreparation</code>, store <code>skipPreparation</code>.
  Работает и на первом матче, и на рематче. CDP: клик → overlay закрыт в
  пределах 600 мс, remaining=0, elapsed=600, Objectives открыты.
* <b>Меньше текста:</b> overlay теперь показывает заголовок, короткую цель
  (описание main — 2 строки), для Blue — «Как победить» (2–4 коротких
  пункта), одну строку кампании (обязательные шаги), одну строку условий
  (длительность/целостность), и только затем свёрнутый
  <code>&lt;details data-prep-details&gt;</code> «Подробнее: диверсии,
  особенности смены, архетип». Диверсии, модификаторы, Blueprint/«зерно
  смены» и новые утилиты — только в раскрытом details (по умолчанию закрыт).
* <b>Меньше внутренних терминов:</b> Standard fog → «стандартный туман ·
  оценка по уликам», Training → «Тренировка · открытая карта», containment →
  «удержание», Confirmed/Compromised/Restoring/pivots/Red-задачи — заменены
  на «подтверждённая угроза», «компрометация», «доступ Red». В стандартном
  подготовительном тексте нет <code>containment</code>, <code>Standard fog</code>,
  <code>Training</code>, <code>known_attackers</code>, <code>preview_command</code>,
  <code>get_*</code> (проверено в DOM).
* <b>CDP (Blue B1 Standard):</b> overlay 20 с, 1083 символа (было ~1900+),
  details закрыт, skip присутствует; skip → overlay исчез; победа B1 →
  чек-лист автоскрыт, «Следующая миссия → B2» primary.

## 8. Тесты и артефакт

* Rust: <b>352</b> теста (core 161, live 139, net 27, desktop 25) — все
  проходят; fmt/clippy -D warnings чисты. Новый тест
  <code>explicit_skip_ends_preparation_and_unlocks_commands_immediately</code>;
  в Tauri-тесте arm_preparation добавлен skip → preview снова ok.
* CDP: ветко-зависимый прогресс/recommended (R1→R2 vs Blue B1); Blue Training
  без 40 с в prep/GoalStrip; prep skip; checklist dismissed после результата;
  1366×768 CTA 650–690; <code>text-[&lt;10px]</code> — 0; сырые термины в DOM
  отсутствуют.
* UI: 65 модулей; JS eager 880.7 КБ / 240.7 КБ gzip (index 332.19/90.33,
  react 219.76/68.63, state 0.35/0.25, xterm 328.41/81.52); CSS 69.4 КБ /
  14.3 КБ gzip (65.31/13.29 + 4.13/1.05).
* Сборка: Tauri debug exe <b>22 125 568 Б</b>, 21.12.2026 18:57:43,
  SHA-256 <b>C2210CA11A49609BC33E609AA11BF3A4E692A101FB43AF2725B1161641CA57C9</b>;
  runtime-копия совпадает.
* <code>npm run smoke:network</code> — PASS (включая шаг 2b подготовки).
* Документы: этот файл, README, ARCHITECTURE; 27 md-файлов, 161 внутренняя ссылка, битых нет.

## 9. Границы

* Подготовка по-прежнему 20 с; теперь её можно пропустить (кроме сетевого
  клиента — решает хост). Прямые вызовы движка/AppState в тестах без
  arm_preparation остаются без подготовки; все Tauri-запуски её получают.
* Типографика поднята минимально до 10px; часть служебных технических
  подписей (Tauri IPC, коды состояний, названия полей в restore-подсказках)
  остаётся технической по смыслу; это не игровые термины-требования.
* Векторные пункты ENTRY-AUDIT (Дебютная смена, Полигон, F1-устав, карточки
  первого контакта, PostMortem 2.0, BotProfile behavior) остаются вне объёма.
