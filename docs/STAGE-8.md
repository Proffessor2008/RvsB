# Stage 8 — Post-Mortem & Cyber Kill Chain, отмена задач, аварийный air-gap

> **Исторический снимок.** Отчёт об этапе 8 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

Итерация 14 (21.12.2026). Три связанных улучшения: экран разбора полётов после
матча, отмена поставленных/запущенных задач и экстренный физический air-gap узла
со стороны Blue. Всё работает в solo, кампании, host и client.

## 1. Post-Mortem & Cyber Kill Chain

### Данные (backend)

* <code>rvb_core::model::report</code>: <code>MatchReport</code>,
  <code>OperatorRating</code>, <code>RatingMetric</code>, <code>ObjectiveRole</code>,
  <code>RevealedObjective</code>, <code>TimelineEvent</code>,
  <code>ReportTotals</code>.
* <code>GameView.report: Option&lt;MatchReport&gt;</code> (<code>serde(default,
  skip_serializing_if = "Option::is_none")</code>). Поле строится в
  <code>GameState::view_for(team)</code> только при наличии
  <code>result</code>; до финиша его нет и скрытые цели Red не утекают. В сетевом
  режиме отчёт приходит в финальном <code>Snapshot</code> обеим сторонам без
  новых RPC.
* <code>LogEntry.actor: Option&lt;Team&gt;</code> — кто совершил действие
  (<code>None</code> для игры/фона/<code>game</code>); заполняется в
  <code>MatchEngine::push_draft</code>. Ambient-пары создаются напрямую с
  <code>actor: None</code>.
* <code>GameState.integrity_history: Vec&lt;IntegrityPoint&gt;</code> ({at_ms,
  pct}) — движок пишет точку только при фактическом изменении целостности,
  начиная с (0, 100). В отчёт добавляется финальная точка на
  <code>finished_at_ms</code>; слишком длинная история прореживается равномерно
  до 140 точек с сохранением концов.
* **Единая хронология:** все <code>state.logs</code> (включая Forensic, которые
  во время матча были скрыты) сортируются по (at_ms, id); точные дубли
  (at_ms, message) схлопываются — в т.ч. парные SIEM/RedConsole ambient-строки и
  финальный <code>game</code>-лог. Поля: actor, channel, level, source, message,
  hidden, ambient, tags.
* **Теги:** <code>bluff</code> (диверсии/forkbomb/dd/«это диверсия»),
  <code>drop</code> (iptables Blue / канал Firewall), <code>honeypot</code>,
  <code>exfil</code>, <code>airgap</code>, <code>cancel</code>, <code>exploit</code>,
  <code>scan</code>, <code>finish</code>, <code>objective</code>.
* **Раскрытие целей:** <code>report.objectives</code> содержит главную цель и все
  отвлекающие цели Red с ролью, статусом, kind, title и description. После
  финала это доступно обеим сторонам (именно Blue видит, какая цель была
  главной, а какие — блефом; для Red это его контракт).
* **Оценка оператора S/A/B/C:**
  * Red: 45% время до победы (быстрее — выше) + 55% шум (пик 60% и средний 40%
    по завершённым и прерванным на ходу действиям; до 34 — тихо, 35–59, 60–79,
    80+). S ≥ 90, A ≥ 75, B ≥ 60.
  * Blue: 75% сохранение SLA/целостности (потери 0 / ≤5 / ≤10 / ≤20 / ≤35 / ≤50
    / больше) + 25% выживание (победа/поражение). Та же шкала S/A/B/C.
  * Поражение оператора всегда ограничивает оценку C. В отчёте есть summary и
    metrics с подписями и вкладом; UI ничего не пересчитывает.

### UI

* В <code>ResultOverlay</code> рядом с «Новый матч» — кнопка
  **«Разбор полётов»** с бейджем оценки; открывает полноэкранный
  <code>PostMortem.tsx</code>. Esc возвращает к краткому итогу, повторный Esc
  скрывает оверлей (как и раньше). Оверлей «Итоги» в HUD открывает результат
  снова, оттуда доступен разбор.
* Экран: карточка оценки (буква, score/100, summary, метрики), SVG-график
  целостности по времени с сеткой 0/25/50/75/100 и отметками старта/минимума/
  финиша, раскрытые цели Red (главная / отвлекающие / статусы), хронология
  обеих сторон с актёрами RED/BLUE/СИСТЕМА, каналом, источником, тегами
  БЛЕФ/DROP/HONEYPOT/EXFIL/AIR-GAP/ОТМЕНА/…, пометкой Forensic и фильтрами:
  Все/Red/Blue, «фон (N)» (по умолчанию скрыт), «скрыть forensic».
  Внизу — счётчики отчёта.
* В шапке — корректный reason: для кампанийной разведки пишется «главная цель
  Red выполнена: разведка контура», а не общий текст про эксфильтрацию.

## 2. Отмена очереди/запущенной задачи

### Движок

<code>MatchEngine::cancel_job(team, JobId) -&gt; Result&lt;CancelOutcome, CommandError&gt;</code>.
<code>CancelOutcome</code>: job_id, status, was_running, freed_cpu_percent,
freed_ram_mb, freed_bandwidth_kbps.

* Разрешена только своя сторона (иначе <code>RequirementNotMet</code>) и только
  Queued/Running (иначе <code>JobNotActive</code>; нет id — <code>JobNotFound</code>).
* **Queued:** статус Cancelled, план и requested_tools удаляются, ресурсы не
  менялись, Blue ничего не видит; RedConsole: «отменена до запуска — ресурсы не
  занимались, следов в сети нет». Blue-задача отменяется Audit/Info.
* **Running:** немедленно освобождаются CPU/RAM/канал, завершающие эффекты не
  применяются (и после исходного completes_at_ms ничего не происходит), задача
  перестаёт быть в plans. После отмены <code>start_queued_jobs</code> сразу
  запускает следующую подходящую задачу из очереди.
* **След прерванной работы:** если noise_score ≥ 35 — SIEM Warning
  <code>source="ids"</code> «ПРЕРВАНА АТАКА: … отменил задачу до завершения;
  шум … Атака оборвана, завершающего эффекта нет», с origin IP (Blue узнаёт
  атакующего). Если шум &lt; 35 — Forensic/PacketCapture-запись (скрыта до
  tcpdump) с тем же фактом. RedConsole всегда получает INFO об отмене.
  Атрибуция: <code>actor: Some(Red)</code>.
* **Restore не отменяется:** если в плане уже есть StartRestore, движок отвечает
  <code>JobNotCancellable</code> — полусостояние Restoring может завершить
  только completion. (Это единственное ограничение; сканы, брутфорс, эксплойт,
  exfil и т.д. отменяются.)
* **Сетевой режим:** <code>ClientMessage::CancelJobRequest</code> →
  <code>ServerMessage::CancelJobResponse</code>; host применяет
  <code>cancel_job</code> к авторитетному движку и сразу рассылает Snapshot
  клиенту. <code>HostSession::cancel_job</code>, <code>ClientSession::cancel_job</code>.
* **Tauri:** <code>cancel_job(team, jobId)</code> → AppState.marshal
  Solo/Host/Client (<code>AppState::cancel_job</code>); ошибки — CommandError-
  совместимый IpcError.

### UI

* Окно **Операции → Очередь задач**: у Queued/Running есть кнопка «Отменить»;
  ошибка показывается баннером; после успеха view обновляется, строка становится
  ОТМЕНЕНО; прерванная на ходу задача остаётся в истории.
* **Ctrl+C в терминале:** при непустой строке — прежнее поведение (очистить
  строку). При пустой строке — отменяет последнюю активную задачу (сначала
  Running с максимальным id, иначе Queued), печатает <code>^C</code>, «Отмена
  задачи #N…» и итог с освобождёнными ресурсами. Подсказка в help обновлена.
  Пока RPC идёт, ввод терминала блокируется busy.
* Для Blue-задачи отмена пишется в SIEM Audit/Info; для Red — см. след выше.

## 3. Emergency Air-Gap / «перерезать кабель»

### Движок

<code>MatchEngine::emergency_airgap(Team::Blue, &amp;NodeId) -&gt;
Result&lt;AirgapOutcome, CommandError&gt;</code>. <code>AirgapOutcome</code>: node,
status, cancelled_jobs, node_weight, integrity_pct.

* Только Blue (Red → ToolForbiddenForTeam), только Running; узел Online или
  Compromised (Down/Restoring/Isolated → NodeUnavailable с пояснением).
* **Мгновенно:** узел → Isolated; все Queued/Running задачи **обеих сторон**,
  чьи targets содержат узел, → Cancelled, их ресурсы освобождаются, планы и
  requested_tools удаляются, завершающие эффекты не применяются (включая
  эксфильтрацию — файл не выгружается и main-цель не закрывается). Удаляются
  Red access на узле и Red pivots через него.
* **Integrity:** <code>NodeStatus::Isolated</code> теперь входит в
  <code>causes_outage()</code> — вес узла сразу вычитается из outage_integrity
  (и потому из current_pct), это отражается в integrity_history и отчёте.
  Повторный air-gap / air-gap по уже упавшему узлу отклоняется.
* **Изоляция:** Isolated не <code>is_manageable()</code> — iptables/патчи и
  прочие Blue-действия по узлу отклоняются NodeUnavailable. Red не может
  атаковать узел (resolve_red_target и nmap дают NodeUnavailable), узел
  исключён из red_reachable_nodes (не хоп и не цель); Red AI учится на фразе
  «трафик заблокирован межсетевым экраном Blue» и не долбит узел повторно.
* **Восстановление — только через restore:** <code>restore --node X</code>
  теперь принимает Isolated и запускает обычные 45 с → Restoring → Online.
  Пока идёт 45 с, вес узла остаётся вычтенным. Backdoor-семантика прежняя:
  без <code>--clean-backdoors</code> выжившие закладки при завершении вернут
  Red доступ и статус Compromised; с флагом — Online без доступа Red. До
  restore узел остаётся Isolated (никакого самовосстановления нет).
* Логи: SIEM Warning/Audit <code>source="airgap"</code> «EMERGENCY AIR-GAP:
  узел … физически отключён… вес … вычтен… прервано задач: N… restore…»;
  RedConsole Warning от Blue (actor Blue) с «перерезал кабель… аварийным
  air-gap… активные задачи прерваны». Это даёт теги <code>airgap</code> и
  <code>cancel</code> в Post-Mortem.
* **Сеть:** <code>ClientMessage::AirgapRequest</code> /
  <code>ServerMessage::AirgapResponse</code>; host проверяет bound team,
  применяет к движку и рассылает Snapshot. <code>HostSession::emergency_airgap</code>,
  <code>ClientSession::emergency_airgap</code>. Tauri:
  <code>emergency_airgap(team, node)</code>.

### UI

* В **Карта сети → детали узла** Blue для Online/Compromised видит блок
  «АВАРИЙНЫЙ AIR-GAP»: кнопка «Перерезать кабель · AIR-GAP» → подтверждение
  «Подтвердить air-gap» / «Отмена» (двухшаговость, чтобы не нажать случайно).
  После успеха — сообщение с числом прерванных задач, весом и новым integrity.
* Для Isolated показывается блок «Узел изолирован · air-gap» с подсказкой
  <code>restore --node &lt;id&gt;</code> (45 с, при необходимости
  <code>--clean-backdoors</code>). Статус-цвет/лейбл ИЗОЛИРОВАН уже был в графе
  и теперь используется реально.
* Ошибки (не тот статус, не Blue, матч не активен) показываются в этом же
  блоке.

## 4. Тесты и проверка

* Rust: **298** тестов (rvb-core 148, rvb-live 104, rvb-net 26, rvb-desktop 20),
  включая новые:
  * <code>crates/rvb-live/tests/stage8_features.rs</code> — 8: тихая отмена
    очереди, отмена Running с SIEM-алертом и без эффекта, разблокировка очереди,
    тихая отмена → только Forensic, restore нельзя отменить, air-gap (3 задачи,
    access/pivot, −20 integrity, запрет новых атак, 44 с Restoring, затем
    Online/100%), air-gap прерывает exfil и не даёт Red победить, Post-Mortem
    (report только после финиша, цели, теги, forensic, история, оценки Red/Blue).
  * <code>crates/rvb-net/tests/host_client.rs</code> — +1: RPC cancel/airgap по
    реальному WebSocket (host Red, client Blue), team_mismatch и запрет Red.
  * <code>src-tauri/src/session.rs</code> — +1: solo Blue cancel + air-gap через
    Tauri-команды.
  * Обновлён тест restore-планировщика: Isolated теперь восстановим, Restoring —
    нет.
* <code>cargo fmt --all</code>, <code>cargo clippy --workspace --all-targets -- -D
  warnings</code> — чисто; <code>cargo test --workspace</code> — 298/298.
* <code>npm run smoke:network</code> — 24/24 PASS на финальной сборке.
* Ручная CDP-проверка финальной UI-сборки (изолированная копия exe):
  * Blue solo: honeypot → «Операции» → «Отменить» → строка ОТМЕНЕНО;
  * Ctrl+C в пустой строке xterm → задача #4 отменена на ходу, в терминале
    освобождено CPU 4% / RAM 32 МБ / 8 кбит/с;
  * «Карта сети» → gateway (compromised, вес 20) → AIR-GAP → подтверждение →
    статус ИЗОЛИРОВАН, integrity 100 → 80, блок с restore-подсказкой;
  * R1: два тихих nmap → финал → «Разбор полётов»: оценка A 89/100, 14/16
    событий (2 фоновых скрыты), SVG-график, цель «Разведка контура», фильтр
    Blue → 1 событие; Esc возвращает к итогам, повторный Esc закрывает оверлей.
* Сборка: Tauri debug exe <code>20 962 816</code> Б, 21.12.2026 00:33:47,
  SHA-256 <code>3991A52A69DC810D5D06FF3FD1270226FEB834725929F652FC09BDFDDE41B174</code>;
  runtime-копия обновлена и совпадает по хэшу.
* UI: 61 модуль; eager JS 802.9 КБ / 220.3 КБ gzip (включая vendor; index
  254.33 КБ / 69.92), CSS 67.6 КБ / 14.0 КБ gzip. PostMortem входит в основной
  бандл (открывается из ResultOverlay), Operations/Objectives/Notes остаются
  ленивыми.

## 5. Ограничения и заметки

* Отмена restore намеренно запрещена; отмена задачи не удаляет её из истории
  (строка Cancelled остаётся в view/отчёте).
* Emergency Air-Gap — ручной инструмент Blue; Blue AI его не использует.
  Red AI не применяет air-gap (не его роль).
* Отчёт и раскрытие целей появляются только после result; во время матча
  <code>GameView.report === null</code>, а <code>objectives.red_main</code> для
  Blue отсутствует как и раньше.
* Оценка — эвристика для реиграбельности, не соревновательный рейтинг; веса
  зафиксированы в <code>rvb-core/src/model/report.rs</code> и подписаны в UI.
* После air-gap узел не возвращается сам: нужен restore (45 с); пока он идёт,
  его вес остаётся в outage. Это делает экстренную кнопку сильной, но дорогой.
