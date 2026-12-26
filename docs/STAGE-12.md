# Stage 12 — containment-победа и IntegrityLedger / split rating

> **Исторический снимок.** Отчёт об этапе 12 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

Итерация 18 (21.12.2026). Первый этап, где Blue может выиграть не только по
таймеру: подтверждённая угроза, снятый доступ Red и 40 секунд «чистоты» дают
<code>VictoryReason::ThreatContained</code>. Каждое движение целостности теперь
атрибутировано в <code>IntegrityLedger</code>, а рейтинг Blue разделён на
устойчивость к атаке и дисциплину (split rating).

## 1. ContainmentState и победа ThreatContained

Новый модуль <code>model/containment.rs</code>:

<code>ContainmentState { first_confirmed_at?, clean_since?, window_secs = 40,
threat_seen }</code> (<code>GameState.containment</code>; в GameView — только
Blue в Standard fog).

* <b>first_confirmed_at</b> — первый жёсткий сигнал: Confirmed-узел по
  NodeBelief, прямая улика (ps/tcpdump/canary/honeypot), либо Critical-алерт
  (вес ≥ 60). Ставится в <code>record_evidence</code>; обычные Warning/Telemetry
  сами по себе его не ставят.
* <b>threat_seen</b> — дополнительный флаг Stage 12: Red реально держал
  доступ (<code>red.access</code> непуст) или был узел в статусе
  <code>Compromised</code>. Нужен, чтобы один громкий скан (Critical-алерт без
  компрометации) не мог дать победу по containment.
* <b>«Чисто» (clean)</b> одновременно:
  * нет узлов в <code>Compromised</code> и <code>Restoring</code>;
  * <code>red.access</code> пуст;
  * нет Red-задач в <code>Queued</code>/<code>Running</code>.
  * Down/Isolated разрешены: containment может быть достигнут air-gap'ом или
    разрывом доступа; <code>Restoring</code> приостанавливает таймер.
  * Устаревшие <code>pivots</code> без какого-либо доступа Red не считаются
    живой угрозой (иначе тестовый <code>open_reach</code> и остаточные туннели
    мешали бы «чистоте»); новая Red-задача/доступ/улика снова ломают clean.
* <b>Таймер:</b> при <code>first_confirmed_at.is_some() && threat_seen</code>
  и чистом состоянии <code>clean_since</code> ставится в текущий тик; спустя
  <code>window_secs * 1000 = 40 000 мс</code> <code>finish_if_needed</code>
  вызывает <code>finish(Team::Blue, VictoryReason::ThreatContained, now)</code>.
  Если состояние перестало быть чистым — <code>clean_since = None</code>.
  Новая не-контрактная улика в <code>record_evidence</code> также сбрасывает
  <code>clean_since</code> (контрактный скан — нет).
* <b>Порядок исходов</b> в <code>finish_if_needed</code>: Red main objective →
  integrity 0 (Red) → ThreatContained (Blue) → TimeExpired (Blue). Проверка
  containment идёт только в <code>FogMode::Standard</code>; Training сохраняет
  прежние исходы (containment-состояние остаётся пустым/None в GameView).
* <b>VictoryReason::ThreatContained</b> добавлен в Rust/TS/labels; ResultOverlay
  объясняет: «Blue подтвердила угрозу, сняла доступ Red и удержала
  инфраструктуру чистой 40 секунд подряд». В <code>finish</code> —
  «угроза локализована: 40 с без активной компрометации».
* В <code>GameView.containment</code> Blue Standard видит:
  <code>first_confirmed_at</code>, <code>clean_since</code>,
  <code>window_secs</code>, <code>threat_seen</code>; Red и Training — None.
* <b>HUD:</b> в TopBar появился чип <code>data-containment="active|clean"</code>:
  при подтверждённой угрозе и грязном состоянии — «УДЕРЖАНИЕ · УГРОЗА АКТИВНА»
  (amber); при чистом окне — «УДЕРЖАНИЕ Nс» (green), где N — оставшиеся
  секунды 40-секундного окна. Чип скрыт, пока нет first_confirmed + threat_seen.

## 2. IntegrityLedger

Новый модуль <code>model/ledger.rs</code>:

<code>IntegrityLedgerKind { AttackerOutage, AttackerRecovery,
SelfInflictedSla }</code>; <code>IntegrityLedgerEntry { at_ms, kind, points,
node_id?, reason }</code>; <code>IntegrityLedger { attacker_outage,
attacker_recovery, self_inflicted_sla, entries }</code>.

* <b>AttackerOutage</b> — брутто-потеря целостности от простоя узлов
  (Down/Restoring/Isolated), включая ответные air-gap и восстановление.
  Это «стоимость инцидента/реакции», а не только прямой вред Red.
* <b>AttackerRecovery</b> — брутто-очки, возвращённые при возврате узлов в
  Online (окончание restore, снятие air-gap и т. п.).
* <b>SelfInflictedSla</b> — накопленные штрафы Blue: существующий
  <code>sla_damage</code> от SLA-политики firewall + <code>self_inflicted_sla</code>
  (холостой откат 10, бан подрядчика 15).
* Как считается: в <code>recompute_integrity</code> движок хранит два курсора
  (<code>ledger_outage_seen</code>, <code>ledger_self_seen</code>):
  * потеря простоя <code>100 − outage_integrity</code> выросла → запись
    AttackerOutage на дельту; уменьшилась → AttackerRecovery на дельту;
  * <code>sla_damage + self_inflicted_sla</code> выросла → запись
    SelfInflictedSla на дельту.
  Каждая запись пополняет соответствующий итог и <code>entries</code>.
* <b>Идентичность</b> (до clamp на нуле):
  <code>100 − attacker_outage + attacker_recovery − self_inflicted_sla =
  current_pct</code>; helper <code>projected_integrity()</code> и
  <code>attacker_net_loss()</code>. В обычных сценариях и в idle-restore
  тест проверяет точное равенство (например, 100−35+35−10 = 90).
* <b>GameState.integrity_ledger</code>, <code>GameView.integrity_ledger</code>
  (только Blue; доступно и в Training для отчётности),
  <code>MatchReport.integrity_ledger</code>.
* Ledger ведётся во всех режимах (Stage 12 не ломает старые отчёты), а
  containment — только Standard.

## 3. Split rating

В <code>MatchReport</code> добавлены:

<code>RatingSplit { attacker_outage, attacker_recovery, self_inflicted_sla,
attacker_net_loss, resilience_score, discipline_score, summary }</code>.

* <b>resilience_score</b> = loss_score(net attacker loss) где
  net = attacker_outage − attacker_recovery; шкала 0→100, ≤5→92, ≤10→82,
  ≤20→68, ≤35→50, ≤50→30, иначе 10.
* <b>discipline_score</b> = та же шкала для накопленного self-inflicted SLA.
* <b>Blue rating</b> теперь: 55% resilience + 25% discipline + 20% survival
  (было 75% общий SLA-loss + 25% survival). Поражение по-прежнему ограничивает
  оценку C. То есть ущерб, нанесённый атакой/вынужденным простоем, и собственные
  ошибки Blue оцениваются раздельно.
* Red rating (время/шум) не изменён; в его metrics и в metrics Blue добавлены
  ключи <code>attacker_outage</code>, <code>attacker_recovery</code>,
  <code>self_inflicted</code>; у Blue также <code>resilience</code> и
  <code>discipline</code>. Старые ключи <code>sla</code>, <code>integrity</code>,
  <code>survival</code> сохранены (совместимость Stage 8 тестов).
* <code>MatchReport.split</code> доступен в обоих отчётах (Red/Blue).
* <b>PostMortem UI</b>: новая секция <code>LedgerPanel</code> —
  «IntegrityLedger · атрибуция целостности»: формула 100−outage+recovery−self =
  projected vs финал, три карточки AttackerOutage/AttackerRecovery/
  SelfInflictedSla, строка SPLIT RATING (resilience/discipline/survival),
  последние 8 записей ledger с временем, знаком, очками и причиной.
* В rating metrics PostMortem автоматически показывает новые показатели.

## 4. Тесты и проверка

* Rust: <b>326</b> тестов (core 153, live 124, net 27, desktop 22) — все
  проходят; <code>cargo fmt --all</code>, <code>clippy --workspace
  --all-targets -- -D warnings</code> — чисто.
* Новый <code>crates/rvb-live/tests/stage12_containment.rs</code> — 5:
  1. <i>confirmed_compromise_cleared_then_40_clean_seconds_wins_threat_contained</i>:
     hydra → Suspected (first_confirmed_at=None) → ps Confirmed (set) → kill
     reverse shell → clean_since; 39 с — не победа, +1.1 с — победа Blue
     <code>ThreatContained</code> ровно через 40 000 мс после clean_since;
     отчёт/рейтинг S, split 100/100, ledger identity, game-лог.
  2. <i>ledger_attributes_airgap_outage_recovery_and_idle_restore_then_split_rating</i>:
     air-gap gateway → AttackerOutage=weight; restore → AttackerRecovery;
     idle restore web-public → outage/recovery + SelfInflictedSla 10,
     integrity 90, identity; затем TimeExpired, split resilience 100,
     discipline 82, score 96/S, metrics и ledger-поля отчёта.
  3. <i>critical_alert_alone_starts_confirmation_but_never_containment_without_real_threat</i>:
     шумный nmap -T4 → first_confirmed_at есть, threat_seen=false, clean_since
     None; +50 с — матч не завершён; scan без компрометации не даёт победы.
  4. <i>clean_clock_restarts_on_new_red_job_and_finishes_40s_after_new_clean</i>:
     после kill и 20 с чистоты новая тихая Red-задача обнуляет clean_since;
     после её завершения окно стартует заново; старый дедлайн не считается;
     победа ровно через 40 с от нового clean.
  5. <i>training_keeps_legacy_outcomes_and_hides_containment_state</i>:
     Training: containment=None в GameView, first_confirmed_at/clean_since не
     ведутся, kill+50 с не завершают матч; ledger при этом есть.
* 321 прежний тест (Stage 1–11, включая network smoke и отчёты) проходит без
  регрессий; VictoryReason::ThreatContained добавлен во все match-армы.
* <b>CDP-проверка</b> (Blue Standard solo, Iron Harbor):
  * после подтверждения gateway (ps) и kill reverse-shell TopBar показал
    <code>data-containment="active"</code> «УДЕРЖАНИЕ · УГРОЗА АКТИВНА»,
    containment: first_confirmed_at=64000, threat_seen=true, clean_since=null;
  * после снятия Red-доступа/задач (серия air-gap) чип перешёл в
    <code>data-containment="clean"</code> «УДЕРЖАНИЕ 40с»; при этом Red-атака
    продолжалась и clean сбрасывался — видно, что таймер живой;
  * матч затем завершён IntegrityDepleted (air-gap всех узлов), открыт
    PostMortem: секция «INTEGRITYLEDGER · АТРИБУЦИЯ ЦЕЛОСТНОСТИ» отрисована
    (100 − 100 + 0 − 0 = 0% · финал 0%; AttackerOutage −100; SPLIT RATING
    resilience 10/100, discipline 100/100, строки ledger с причинами);
  * полный 40-секундный live-путь до ThreatContained в UI не доводился
    (Red AI продолжал атаки; для этого есть движковый тест и сборка
    ResultOverlay/лейблов; clean-чип и PostMortem проверены вживую).
* Сборка: Tauri debug exe <b>21 683 200 Б</b>, 21.12.2026 12:46:24,
  SHA-256 <b>EEF27F47D123B7F5DC7D46D357E16FCE478636EA5321C165FE05605F4A8898AB</b>;
  runtime-копия обновлена и совпадает.
* UI: 62 модуля; eager JS 823.7 КБ / 225.9 КБ gzip (index 275.14/75.47,
  react 219.76/68.63, state 0.35/0.25, xterm 328.41/81.52); CSS 68.0 КБ /
  14.1 КБ gzip (index 63.87/13.04 + xterm 4.13/1.05).
* <code>npm run smoke:network</code> — 24/24 PASS.

## 5. Ограничения / что дальше

* Containment-победа работает только в Standard fog; Training сохраняет
  легаси-исходы. <code>first_confirmed_at</code> ставится и Critical-алертом,
  но победа требует <code>threat_seen</code> (реальный доступ/Compromised),
  поэтому голый шумный скан не завершает матч.
* «Чистота» не требует закрыть инциденты вручную; она объективно следует из
  отсутствия Compromised/Restoring, Red-доступа и активных Red-задач. Если Red
  продолжает новые атаки, clean сбрасывается (задача/улика/доступ).
* Ledger агрегирует записи без per-node <code>node_id</code> (None), кроме
  будущего расширения; временно́е окно одной записи = момент recompute.
* AttackerOutage включает ущерб от air-gap/restore (стоимость ответных мер),
  SelfInflictedSla включает SLA-политику firewall, а не только idle-откат/бан
  подрядчика; Identity точна до clamp на 0.
* Split rating меняет формулу Blue (55/25/20) — старые пороги grade сохранены;
  Red-рейтинг прежний. В Stage 8 тестах проверяются только совместимые ключи.
* Нет ScenarioBlueprint/архетипов/модификаторов и выбора inject в лобби
  (Stage 13); нет 23 утилит (sessions/revoke, бонусный модуль), exfil_bytes_per_sec,
  require_live_backup (Stage 14); нет BotProfile-паспортов и spoof-log/
  CounterProof.
