# Stage 10 — «Синий туман»: Evidence → NodeBelief, FogMode и fog-safe планировщик

> **Исторический снимок.** Отчёт об этапе 10 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

Итерация 16 (21.12.2026). Первый этап большой инициативы: Blue в Standard fog
больше не получает готовую истину о компрометации и процессах, а видит
детерминированную оценку из улик. Training сохраняет старую прозрачную карту.
Инциденты/стриминг, containment/IntegrityLedger, ScenarioBlueprint, sessions/revoke
и BotProfile — следующие этапы; здесь зафиксирован фундамент Evidence/Belief.

## 1. Модель (rvb-core)

Новый модуль <code>model/evidence.rs</code> (реэкспорт через <code>rvb_core::*</code>):

* <code>FogMode { Training, Standard }</code> (default Training для обратной
  совместимости старых состояний/вызовов).
* <code>Evidence { id, at_ms, node_id?, actor_ip?, kind, weight, log_ids,
  is_redacted }</code>:
  * <code>EvidenceKind</code>: <code>Alert</code> (SIEM warning/critical от Red),
    <code>Honeypot</code>, <code>Canary</code>, <code>ProcessSeen</code> (ps),
    <code>PacketCapture</code> (tcpdump), <code>CounterProof</code> (резерв под
    spoof-log/следующий этап).
  * Вес: Warning-алерт 25, Critical-алерт 60, ps-находка 85, tcpdump-находка 85,
    honeypot/canary 100. Порог <code>BELIEF_CONFIRM_THRESHOLD = 80</code>.
  * <code>log_ids</code> — ссылки на LogEntry.id (alert, ps-предупреждение,
    раскрытые forensic-записи). <code>is_redacted</code> — улика затёрта
    restore/откатом.
* <code>NodeBelief</code> (serde tag <code>state</code>):
  * <code>{"state":"no_data"}</code> — активных улик по узлу нет;
  * <code>{"state":"suspected","confidence":0..100,"evidence_ids":[...]}</code>;
  * <code>{"state":"confirmed","evidence_ids":[...]}</code>.
  * Детерминированно собирается <code>belief_for(evidence, node)</code>:
    суммирует веса активных (не redacted) улик до 100; Confirmed, если есть
    direct-kind (honeypot / canary / process_seen / packet_capture) ИЛИ сумма ≥ 80.
    Список evidence_ids — активные улики узла в порядке добавления.
* <code>GameState</code> получил <code>fog_mode</code>, <code>evidence:
  Vec&lt;Evidence&gt;</code>, <code>next_evidence_id</code> и
  <code>self_inflicted_sla: u32</code> (одиночный аккумулятор до полноценного
  IntegrityLedger этапа 12; вычитается в recompute_integrity).
* <code>GameView</code>: <code>fog_mode</code> (всегда), <code>evidence</code>
  (активные улики; сейчас только Blue Standard, redacted исключаются).
  <code>NodeView.belief: Option&lt;NodeBelief&gt;</code> — только Blue Standard.
* <code>RestoreProgress.idle: bool</code> — внутренний флаг холостого отката,
  <code>#[serde(skip)]</code>: в GameView/JSON не попадает (иначе утёк бы факт,
  что узел был Online).

## 2. Как рождаются улики

Запись идёт в <code>MatchEngine::push_draft</code> после вставки LogEntry (id уже
известен) и в <code>effect_reveal</code>/<code>effect_ps</code>:

* Red-действие → SIEM Warning → <code>Alert</code> 25; Critical → <code>Alert</code>
  60; <code>honeypot</code> Critical → <code>Honeypot</code> 100;
  <code>canary</code> Critical → <code>Canary</code> 100.
* Blue <code>ps</code> находит подозрительный процесс (Warning source ps) →
  <code>ProcessSeen</code> 85 → узел Confirmed; <code>ps</code> без подозрительных
  процессов улику не создаёт.
* Blue <code>tcpdump</code> реально раскрывает forensic-записи по узлу →
  <code>PacketCapture</code> 85 (log_ids = id раскрытых записей) → Confirmed.
* Не создают: ambient-фон, Blue Audit/Info (restore/patch/airgap/tcpdump-план),
  AUTO-BAN/последствия (<code>canary-ban</code>), game/curator, Red Info без
  тревоги.
* В Standard <code>known_attackers</code> теперь evidence-backed: IP учится из
  Red-алерта, который дал улику, либо из сообщения с origin IP; случайный Red
  Info без улики IP не раскрывает. <code>actor_ip</code> улики = origin для
  Red-улик, для ps — origin, если он виден в тексте; tcpdump — origin при
  раскрытых forensic-записях.
* В Training улики не создаются вовсе; поведение/логи/known_attackers старые.

## 3. Проекция Blue в Standard fog

<code>view_for(Blue)</code> при <code>FogMode::Standard</code>:

* <code>status</code>: Compromised маскируется в Online, пока узел не Confirmed;
  наблюдаемая доступность Down/Restoring/Isolated остаётся видимой. У Confirmed
  раскрывается истинный статус.
* <code>processes</code> и <code>backdoors</code> пусты до Confirmed; после
  Confirmed возвращается истинный список (можно kill по PID/видеть backdoors).
* <code>restore</code> прогресс Blue видит (это его действие); <code>idle</code>
  не сериализуется.
* <code>belief</code> есть у каждого Blue-узла; <code>evidence</code> — активные
  улики; <code>fog_mode: "standard"</code>.
* После redaction: улики с is_redacted исключены из <code>evidence</code> и не
  участвуют в belief; <code>log_ids</code> redacted-улик исключаются из live
  Blue-логов (rollback затёр их). В полном GameState и Post-Mortem логи остаются.
* Red-проекция не меняется (никаких улик/belief); Training-Blue — старая полная
  правда, belief=None, evidence=[].

## 4. Fog-safe планировщик и restore

* <code>plan_kill</code> в Standard не ищет процесс в process-table (ошибка
  «процесс не найден» была бы утечкой). Команда принимается, тратит 2 с и
  ресурсы; планировочные логи нейтральны («запрошена остановка PID …; результат
  станет известен после выполнения»). <code>effect_kill</code> при отсутствии
  PID возвращает нейтральный системный отчёт «подходящая сессия не найдена на
  …; состояние узла не изменено» вместо «процесс не найден». В Training
  планировщик по-прежнему валидирует PID.
* <code>plan_ps</code> в Standard возвращает в preview только Audit-запрос — без
  списка процессов/подозрительных/PID. Реальный вывод делает
  <code>effect_ps</code> после завершения; Warning-лог с подозрительными
  процессами создаёт ProcessSeen-улику.
* <code>plan_tcpdump</code> и так возвращал только Audit-запрос; фактическое
  раскрытие делает effect_reveal.
* <code>plan_restore</code> в Standard разрешает <code>Online</code> (в Training
  по-прежнему только Down/Compromised/Isolated). В <code>begin_restore</code>
  Online → Restoring с <code>RestoreProgress.idle = true</code>; по завершении:
  * <code>self_inflicted_sla += IDLE_RESTORE_SELF_SLA (10)</code>, integrity
    пересчитывается (итог 100 − 10 при прочих равных);
  * Evidence по узлу получает <code>is_redacted = true</code> (лог-ids затем
    скрываются из live Blue view); known_attackers удаляются, если IP больше не
    подтверждается активными уликами;
  * Blue Audit: «холостой откат… self_inflicted_sla +10»; узел Online.
  * Restore реального Compromised (подтверждённого или нет) также затирает улики
    по узлу и пересчитывает known_attackers, но НЕ получает idle-штраф; при
    наличии backdoor без --clean-backdoors работает прежняя семантика.
  * Training: Online-restore отклоняется как раньше; улики не ведутся.

## 5. Сессии, Tauri, сеть

* <code>AppState::start_solo_with_fog(team, difficulty, fog_mode:</code>
  <code>Option&lt;FogMode&gt;)</code> и <code>start_campaign_with_fog(id,
  fog_mode)</code>; старые <code>start_solo</code>/<code>start_campaign</code>
  идут с Training (совместимость тестов/старых вызовов). UI всегда передаёт
  выбранный режим.
* Human Red solo/кампания → Blue AI принудительно Training на этом этапе.
  Human Blue: Standard по умолчанию, Training при галочке. Host/Join:
  <code>host_game</code> ставит state.fog_mode = Standard (без переключателя;
  join получает state хоста). 
* Tauri commands <code>start_solo(team, difficulty, fog_mode?)</code>,
  <code>start_campaign(scenario_id, fog_mode?)</code>; TS IPC/Store прокидывают
  <code>fogMode</code> как snake_case-значение (<code>"standard"</code> /
  <code>"training"</code>). Legacy <code>reset_game</code> остаётся Training.
* В лобби: в SOLO для Blue — чекбокс «Режим тренировки · открытая карта»
  (по умолчанию выключен = Standard); для Red — пояснение, что Blue AI в
  Training. В КАМПАНИИ — такой же чекбокс для Blue-ветки; для Red-ветки
  пояснение. В HOST/JOIN — жёсткая плашка «всегда FogMode::Standard».
* Blue AI остаётся Training и в существующих AI-тестах (баланс не менялся).

## 6. UI и наставник

* <code>NetworkGraph</code> в Standard:
  * тон узла: <code>НЕТ ДАННЫХ</code> (neutral), <code>ПОДОЗРЕНИЕ N%</code>
    (amber), <code>ПОДТВЕРЖДЁН</code> / <code>ПОДТВЕРЖДЁН · КОМПРОМЕТАЦИЯ</code>
    (green/red); Down/Restoring/Isolated — как раньше;
  * drawer: секция **ОЦЕНКА BLUE · STANDARD FOG** с состоянием, confidence-баром
    (NoData / Suspected / Confirmed + пояснение), списком улик (E#id, тип, вес,
    log id, время); «Процессы скрыты…» / «Закладки скрыты…» до Confirmed;
  * нижняя подпись: «Standard fog: NodeBelief и улики · истина после Confirmed».
* <code>hints.rs</code>: <code>blue_hint_dispatch</code> → в Standard
  <code>blue_fog_hint</code>: Confirmed Down → restore; Confirmed Compromised →
  kill подозрительного процесса или restore; Suspected → tcpdump/ps и
  предупреждение, что слепой restore — риск холостого отката и потери улик;
  NoData → tcpdump/ps/honeypot-canary. В Training/Blue AI — прежний blue_hint.
* Кампанийные Blue-подсказки куратора работают как раньше (required tools);
  generic-часть уходит в blue_hint_dispatch → fog hint.
* Post-Mortem пока не расширялся: он получает полный timeline/logs; в
  Standard redacted-логи остаются в отчёте (история), но не в live Blue view.

## 7. Тесты и проверка

* Rust: **312** тестов (rvb-core 150, rvb-live 114, rvb-net 26, rvb-desktop 22).
  Новое:
  * <code>crates/rvb-live/tests/stage10_fog.rs</code> — 6:
    Training сохраняет правду и старую валидацию PID;
    Standard скрывает Compromised/processes до Confirmed, ps-preview не течёт,
    hydra t20 даёт Suspected, ps даёт ProcessSeen → Confirmed;
    тихий скан → NoData → tcpdump раскрывает forensic → PacketCapture 85 →
    Confirmed; kill по несуществующему PID принимается и даёт нейтральный
    отчёт; idle restore Online → self_inflicted_sla 10, integrity 90, улики/logs
    redacted, known_attackers очищены, belief NoData; restore реального
    Compromised → redaction без idle-штрафа, integrity 100.
  * <code>src-tauri/src/session.rs</code> +1:
    <code>solo_blue_standard_fog_gets_beliefs_and_fog_hint_training_stays_legacy</code>
    (Standard view/belief/пустые процессы/fog hint; Training — no belief;
    Red solo принудительно Training).
  * Существующие 305 тестов (включая Stage 9) проходят без изменений: новые
    поля serde-дефолтные, Training — прежний путь.
* <code>cargo fmt --all</code>, <code>cargo clippy --workspace --all-targets -- -D
  warnings</code> — чисто; <code>cargo test --workspace</code> — 312/312.
* <code>npm run smoke:network</code> — 24/24 PASS при включённом Standard fog в
  host/client (сетевой smoke проверен после сборки).
* Ручная CDP-проверка Stage 10:
  * лобби → Solo → Blue: чекбокс тренировки виден, по умолчанию выключен;
  * старт из UI → <code>get_game_view</code>: <code>fog_mode:"standard"</code>,
    у всех узлов <code>belief:"no_data"</code>, processes 0, evidence 0;
    tutorial hint — «Синий туман: подтвердить картину» (tcpdump);
  * preview в Standard: <code>kill -9 9999 …</code> принимается (2 с, логи без
    имени процесса), <code>restore --node gateway</code> (Online) принимается
    (45 с), <code>ps</code>-preview содержит только Audit-запрос;
  * через ~22 с Red AI Intern дал Warning-скан: belief gateway =
    Suspected 25%, evidence E#1 (alert, вес 25, log #3), в drawer — confidence
    25%, список улик, «Процессы скрыты», тон узла «ПОДОЗРЕНИЕ 25%»;
  * новый матч через лобби с галочкой тренировки: <code>fog_mode:"training"</code>,
    belief отсутствует, evidence 0, gateway показывает процессы (3) — старая
    карта работает.
* Сборка: Tauri debug exe <code>21 350 400</code> Б, 21.12.2026 12:17:30,
  SHA-256 <code>5FC998C49EB894F33289AD287DBE0E8F177687EC946642A5F0C8B89330A7BB49</code>;
  runtime-копия обновлена и совпадает.
* UI: 61 модуль; eager JS 812.9 КБ / 223.0 КБ gzip (index 264.42 / 72.61),
  CSS 67.7 КБ / 14.0 КБ gzip.

## 8. Что сознательно НЕ в этом этапе / ограничения

* Blue AI в Standard не переведён — он всегда играет Training (как решено).
* Нет стриминговых milestone-событий задач и Incident-карточек (Stage 11).
* Нет ContainmentState/досрочной победы и полного IntegrityLedger (Stage 12):
  <code>self_inflicted_sla</code> — только одиночный счётчик idle-restore.
* Нет ScenarioBlueprint/модификаторов/инъектов (Stage 13), нет 23 утилит
  sessions/revoke, размеров exfil и require_live_backup (Stage 14), нет
  BotProfile-паспортов как отдельного UI-слоя и spoof-log/CounterProof.
* В Standard улики создаются только из перечисленных источников (SIEM
  warning/critical, honeypot, canary, ps, tcpdump); любые будущие источники
  должны проходить через <code>record_evidence</code>/<code>push_draft</code>,
  чтобы попадать в NodeBelief.
* UI передаёт Standard по умолчанию; низкоуровневые API без аргумента (старые
  тесты, reset_game) остаются Training ради обратной совместимости.
* Training намеренно оставляет прозрачную карту и старую логику планировщика;
  холостой restore там по-прежнему отклоняется.
