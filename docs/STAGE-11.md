# Stage 11 — потоковая телеметрия, инциденты и плановый скан подрядчика

> **Исторический снимок.** Отчёт об этапе 11 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

Итерация 17 (21.12.2026). SIEM Blue превращается из сырого текстового потока в
рабочий инструмент SOC: длинные задачи эмитят промежуточные события, наблюдения
схлопываются в карточки инцидентов, а Blue управляет их статусами через
лёгкий RPC без затрат CPU/времени. Плюс Inject <code>ScheduledContractorScan</code>:
легитимный скан подрядчика выглядит как обычный алерт; FalsePositive бесплатен,
а блокировка IP подрядчика стоит self-inflicted SLA.

## 1. Потоковая телеметрия длинных задач

* <code>GameJob.emitted_milestones: u8</code> (serde default 0) — битовая маска:
  bit 0 = 25%, bit 1 = 50%, bit 2 = 75% (константы <code>MILESTONE_25/50/75</code>).
* В Standard fog <code>MatchEngine::tick</code> вызывает
  <code>emit_job_milestones(now)</code> до завершения due-задач: у каждой
  Running-задачи вычисляется прогресс, и каждый порог эмитится ровно один раз.
  В Training поток прежний (пакетный; маска остаётся 0) — старые тесты/карта не
  затронуты.
* Содержимое milestone-события:
  * **шумный Red** (noise_score ≥ 35): SIEM Warning, channel
    <code>intrusion_detection</code>, source <code>progress</code>,
    «ПРОГРЕСС АТАКИ: hydra — 50% (… с), цель gateway; шум 56/100, источник …»;
    Evidence <code>Telemetry</code> вес **5** через тот же push_draft-пайплайн.
  * **тихий Red** (noise < 35): Forensic Info, channel <code>packet_capture</code>,
    source <code>progress</code>; в SIEM не видно до <code>tcpdump</code>;
    tcpdump раскрывает эти записи и создаёт PacketCapture-улику, в log_ids
    которой входят и milestone-логи.
  * **Blue-задача**: SIEM Info, channel system, source progress
    («hydra: 50% (… с) — задача выполняется»); улик/инцидентов не создаёт.
* 25/50/75-логи не дублируются: после завершения задачи
  <code>emitted_milestones == 0b111</code>; короткие задачи могут завершиться
  раньше 75%, это ожидаемо (порог эмитится только если прогресс достигнут до
  <code>completes_at_ms</code>).
* Вес Telemetry 5 выбран так, чтобы один шумный скан/брутфорс давал
  Suspected (например, 1 alert 25 + 3×5 = 40), но не Confirmed без ps/tcpdump:
  подтверждение по-прежнему требует прямой улики или суммы ≥ 80.

## 2. Инциденты (корреляция и статусы)

Новый модуль <code>model/incident.rs</code>:

* <code>IncidentStatus { New, Investigating, Closed, FalsePositive }</code>
  (snake_case). <code>IncidentKind { Alert, Telemetry, Honeypot, Canary,
  ProcessSeen, PacketCapture }</code> — старшинство задаёт итоговый вид карточки:
  Telemetry 1 → Alert 2 → ProcessSeen 3 → PacketCapture 4 → Honeypot 5 →
  Canary 6.
* <code>Incident { id, kind, status, node_id?, actor_ip?, count, first_seen_ms,
  last_seen_ms, evidence_ids, is_contractor }</code>.
  * Ключ корреляции — <code>(is_contractor, node_id, actor_ip)</code>: все улики
    одного узла/атакующего (например, 3 milestone + alert + ps) схлопываются в
    одну карточку, <code>count</code> растёт (×N), kind поднимается до
    старшего, evidence_ids накапливаются. Для контрактного скана — отдельный
    ключ (is_contractor=true), чтобы не смешивать с Red.
  * Закрытый (<code>Closed</code>) инцидент при новой не-контрактной улике
    переоткрывается в <code>New</code>; ручной FalsePositive контрактного
    инцидента сохраняется (счётчик завершения растёт, статус — нет).
* <b>Где создаются:</b> Standard — <code>record_evidence</code> после вставки
  Evidence (тот же пайплайн: alert/Warning/Critical, honeypot, canary, ps,
  tcpdump, Telemetry, ContractorScan). Training — <code>push_draft</code> по
  зеркальному правилу из SIEM-логов (Evidence в Training нет, но карточки
  Blue получает; поле evidence_ids пустое). Red-проекция инциденты не видит.
* <code>GameState</code>: <code>incidents: Vec<Incident></code>,
  <code>next_incident_id</code>; <code>GameView.incidents</code> — только Blue,
  передаётся и по WebSocket-снапшотам, и через Tauri IPC.
* <b>RPC статуса:</b> <code>update_incident_status(team, incident_id,
  status)</code> — только Blue, только Running-матч; никаких job/тиков/времени
  CPU. Ошибки: <code>ToolForbiddenForTeam</code>, <code>MatchNotRunning</code>,
  <code>RequirementNotMet</code> («инцидент не найден»). Возвращает обновлённый
  <code>Incident</code>.
* <b>Семантика FalsePositive:</b> улики этого инцидента получают
  <code>Evidence.is_retracted = true</code> (поля <code>is_retracted</code>
  добавлено в Stage 11): они остаются в GameView для аудита/логов, но
  <code>belief_for</code> их не считает, а <code>known_attackers</code>
  очищается от IP, если его больше не подтверждает активная улика. Возврат
  статуса из FalsePositive (Investigating/New/Closed) снимает retracted и
  возвращает улики в belief + IP в known_attackers. Redacted (rollback) и
  retracted (FP) — разные флаги: restore по-прежнему скрывает логи и записи.
* Провод: <code>ClientMessage::UpdateIncidentStatusRequest</code> /
  <code>ServerMessage::UpdateIncidentStatusResponse</code>; HostSession
  <code>update_incident_status</code> (engine → свежий Snapshot клиенту),
  ClientSession <code>update_incident_status[_with_timeout]</code>, Tauri
  <code>AppState::update_incident_status</code> + команда
  <code>update_incident_status</code>, TS <code>ipc.updateIncidentStatus</code>
  и store action <code>updateIncidentStatus</code>.

## 3. Инжект «Плановый скан подрядчика»

* <code>ScenarioDefinition.injects: Vec&lt;ScheduledContractorScan&gt;</code>
  (serde default, необязательное поле; старые сценарии валидны).
  <code>ScheduledContractorScan { ip, target_node, start_sec, duration_sec }</code>.
  В <code>iron-harbor.json</code> добавлен один инжект: <b>198.51.100.23 →
  web-public, старт 04:00 (240 с), окно 20 с</b>; <code>GameState</code>
  копирует <code>injects</code> из сценария.
* Валидация: ≤4 инжектов; target_node существует; IP не равен red_origin_ip,
  IP-узлов, loopback/unspecified/multicast; duration 1..=180 с; start_sec ≥ 1
  и start_sec+duration ≤ duration_secs.
* Работает <b>только в Standard fog</b> (Training — легаси-поток, никаких
  контрактных событий; старые AI/тесты не затронуты). Runtime-фазы
  <code>inject_phase: Vec&lt;u8&gt;</code> в движке:
  1. <b>тик 1 (0:00)</b> — SIEM Info, channel audit, source
     <code>contractor-schedule</code>: «КОНТРАКТ: согласован плановый скан
     подрядчика IP → target на N с; окно X–Y с. Это легитимные работы: при
     алерте закройте инцидент как FalsePositive и не блокируйте IP.»
  2. <b>start_sec</b> — SIEM Warning, channel intrusion_detection, source ids,
     actor = None (внешний источник): «АНОМАЛЬНЫЙ ТРАФИК: TCP-сканирование IP →
     target — профиль SYN/T4, портов 24, окно N с; источник вне доверенных
     сетей. Проверьте контракт.» → Evidence <code>ContractorScan</code> вес
     25 (actor_ip = IP подрядчика, обычная Alert-карточка, is_contractor=true,
     count=1). <b>known_attackers не пополняется</b>. Это «коварство»: карточка
     выглядит как обычный алерт; внимательный Blue сопоставляет IP/время с
     контрактным логом и закрывает FalsePositive.
  3. <b>start_sec + duration_sec</b> — SIEM Info contractor-schedule
     «скан завершён…»; тот же инцидент получает count+1 (evidence_ids не
     растёт), FP-статус сохраняется.
* <b>FalsePositive</b> контрактного инцидента: штрафа нет; retracted-улика
  обнуляет belief по target; self_inflicted_sla не меняется.
* <b>Блокировка IP:</b> в <code>effect_install_firewall</code> после установки
  правила Drop/Reject проверяется <code>rule.source.contains(inject.ip)</code>
  для любого инжекта. Первое такое правило на IP даёт
  <code>CONTRACTOR_BAN_SELF_SLA = 15</code> к <code>self_inflicted_sla</code>,
  пересчёт integrity (например, 100 → 85), SIEM Audit Warning и RedConsole
  «SELF-INFLICTED SLA: вы заблокировали подрядчика …». Повторные правила на
  тот же IP не штрафуются повторно (<code>contractor_penalty_ips</code>).
  Работает для iptables и ufw (ufw нормализуется в iptables-effect).
* В <code>iron-harbor</code> контрактный лог виден в SIEM с 0:00, чтобы Blue
  мог подготовиться; прогресс атаки Red на «шумных» задачах виден в SIEM
  заранее — у Blue появляется окно реакции до завершения атаки.

## 4. UI

* Новый компонент <code>src/components/IncidentCards.tsx</code> встроен в
  <code>SiemLogsWindow</code> над потоком логов (только Blue):
  * горизонтальная лента карточек с <code>data-incident-id/status/kind</code>;
    вид: kind-бейдж, <b>×N</b>, hostname/IP узла, IP атакующего, интервал
    first–last, E# evidence ids, статус-бейдж;
  * кнопки действий: New → «Взять в работу» (investigating), «Закрыть»
    (closed), «FalsePositive» (false_positive); Investigating → «Закрыть»,
    «FalsePositive»; Closed/FalsePositive → «Переоткрыть» (investigating).
    Во время RPC кнопки карточки disabled; ошибка показывается role=alert.
  * у контрактного инцидента title-подсказка «Проверьте журнал контракта…»
    (видимая явная плашка «подрядчик» намеренно отсутствует — карточка
    выглядит нормальным алертом; подсказка доступна при наведении).
  * счётчики NEW/INV в шапке секции; секция скрыта, пока инцидентов нет.
* <code>NetworkGraph</code> drawer: новые виды улик — «ПРОГРЕСС · телеметрия»,
  «Внешний скан»; Telemetry weight 5 отображается в списке улик.
* Blue Standard после milestone-логов видит прогресс в SIEM и растущий
  confidence/счётчик инцидента; после FalsePositive belief узла становится
  NoData, а карточка остаётся в ленте с бейджем FALSE POSITIVE.
* Tauri IPC: ipc/store action, параметры <code>incidentId</code> → Rust
  <code>incident_id</code> (camelCase Tauri), <code>status</code> —
  snake_case значение.

## 5. Тесты и проверка

* <b>321</b> Rust-тест (core 153, live 119, net 27, desktop 22) — все проходят;
  fmt/clippy -D warnings чисты.
* Новое:
  * <code>crates/rvb-live/tests/stage11_incidents.rs</code> — 5:
    milestone-стрим шумного hydra (ровно 25/50/75, 3 Telemetry-улики,
    milestone-лог ровно один раз, инцидент ×5 = 3 telemetry + 2 alert,
    Suspected в середине);
    тихие milestone только Forensic → tcpdump раскрывает и связывает log_ids;
    Training не эмитит progress, Evidence пуст, а инциденты-алерты есть;
    incident RPC бесплатен (elapsed/jobs не меняются), Red/несуществующий
    отклоняются; FalsePositive ретрактит улики, belief→NoData, IP уходит из
    known_attackers; Investigating возвращает всё;
    контрактный скан → обычный Alert-инцидент + ContractorScan-улика 25,
    FP бесплатен; повторный бан того же IP не штрафуется дважды; Training
    инжект игнорирует.
  * <code>crates/rvb-net/tests/host_client.rs</code> +1:
    <code>incident_status_rpc_roundtrip_over_the_wire</code> — реальный
    HostSession+ClientSession: Red шлёт шумный nmap, Blue-клиент получает
    инцидент, host Red не может менять статус (ToolForbiddenForTeam),
    клиент Investigating → снапшот; host view Blue тоже Investigating;
    неверная команда → team_mismatch; клиент FalsePositive → снапшот;
    Red-проекция инцидентов не видит.
  * <code>crates/rvb-core/tests/stage11_incidents.rs</code> — 3:
    встроенный iron-harbor содержит инжект 198.51.100.23/web-public/240/20;
    пять невалидных инжектов отклоняются; retracted Evidence не участвует в
    belief (Confirmed→Suspected→NoData), redaction сильнее.
* Ручная CDP-проверка (Standard Blue solo из лобби):
  * на 0:00 в SIEM виден contractor-schedule лог (окно 240–260 с);
  * на ~5…22 с Red AI Intern запустил шумный nmap: в SIEM идут progress-логи
    «ПРОГРЕСС АТАКИ: nmap — 25% (5/22 с)…», в drawer — улики, в SIEM —
    карточка «АЛЕРТ SIEM ×4 / gw-edge / IP 203.0.113.42 / E# #1,#2,#3,#4 /
    NEW» с кнопками;
  * клик «Взять в работу» → RPC Tauri, статус investigating, карточка
    INV; клик «FalsePositive» → статус false_positive, все 4 улики
    is_retracted=true, belief gateway → no_data, known_attackers → [];
    клик «Переоткрыть» → investigating, is_retracted=false, belief suspected
    40 (25 alert + 3×5 telemetry), known_attackers снова содержит origin;
  * старые окна/сборка: 62 модуля UI; smoke:network 24/24 PASS.
* Сборка: Tauri debug exe <b>21 563 904 Б</b>, 21.12.2026 12:34:49,
  SHA-256 <b>2728A313C7794F72A08B4557CC24A5291A6A6CF7A490FF4073B79E09C2C583ED</b>;
  runtime-копия обновлена и совпадает.
* UI bundle: eager JS 818.5 КБ / 224.5 КБ gzip (index 269.95/74.13,
  react 219.76/68.63, state 0.35/0.25, xterm 328.41/81.52); CSS 67.9 КБ /
  14.1 КБ gzip (index 63.78/13.03 + xterm 4.13/1.05).

## 6. Ограничения / что дальше

* Milestone-стрим и контрактный inject работают только в Standard fog;
  Training намеренно остаётся прежним пакетным потоком без инжектов.
* Incident-статусы не влияют на победу/containment; containment-победа,
  полный IntegrityLedger (AttackerOutage / AttackerRecovery / SelfInflictedSla),
  clean-since и split rating — Stage 12. <code>self_inflicted_sla</code> — пока
  единый счётчик (idle restore 10 + contractor ban 15).
* Инжект один — ScheduledContractorScan из iron-harbor; ScenarioBlueprint,
  archetypes/modifiers и выбор инжектов в лобби — Stage 13. Пока UI-переключателя
  «Плановый скан подрядчика» нет: он встроен в iron-harbor (Standard).
* Инциденты агрегируются по (is_contractor, node, actor_ip) на весь матч без
  временных окон; ручное закрытие Red-инцидента переоткрывается новой уликой.
* 23 утилиты (sessions/revoke и бонусный модуль), exfil_bytes_per_sec,
  require_live_backup, BotProfile-паспорта, spoof-log/CounterProof — не в этом
  этапе.
