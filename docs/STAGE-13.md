# Stage 13 — ScenarioBlueprint: архетипы смены, EngineModifiers и seeded-инъекты

> **Исторический снимок.** Отчёт об этапе 13 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

Итерация 19 (21.12.2026). Сценарий теперь можно собирать из слоёв: базовая
топология Iron Harbor + архетип смены + <code>EngineModifiers</code> + injects.
<code>ScenarioBlueprint::new(archetype, seed).compile()</code> использует
<code>StdRng::seed_from_u64(seed)</code>, поэтому одинаковый seed даёт
байт-идентичный <code>ScenarioDefinition</code>; в UI Solo появился выбор
архетипа и seed, а модификаторы применяются движком.

## 1. ScenarioBlueprint и архетипы смены

Новый модуль <code>model/blueprint.rs</code>:

<code>ScenarioBlueprint { archetype: BlueprintArchetype, seed: u64 }</code> с
<code>compile(&self) -&gt; Result&lt;ScenarioDefinition, ScenarioError&gt;</code>.
<code>BlueprintInfo { archetype, seed }</code> сохраняется в
<code>ScenarioDefinition.blueprint</code> → <code>GameState.blueprint</code> →
<code>GameView.blueprint</code>.

<code>BlueprintArchetype</code> (serde snake_case; это «архетипы смены» поверх
топологии Iron Harbor, которая пока единственная):

| Архетип | UI | Что меняет (детерминированно от seed) |
|---|---|---|
| <code>Perimeter</code> | Периметр | базовые тайминги; окно подрядчика: start 150..=330 с, duration 15..=30 с; без модификаторов |
| <code>NightShift</code> | Ночная смена | <code>telemetry_delay_ms</code> 1200..=3200; фоновая рутина урезана вдвое (остаётся ≥1 правило); окно подрядчика как у Perimeter |
| <code>OldBackup</code> | Старый бэкап | <code>restore_duration_sec</code> 60..=90; <code>restore_data_loss_sla</code> 5..=15; <code>require_live_backup = true</code>; <code>telemetry_delay_ms</code> 0..=800 |
| <code>ContractorDay</code> | День подрядчика | два легитимных скана: 198.51.100.23 → web-public + 198.51.100.X (X 40..=90) → mail-relay/web-public; start 120..=340 с, duration 15..=30 с; telemetry delay 0..=500 |

* <code>compile()</code> берёт <code>ScenarioDefinition::builtin()</code>,
  задаёт <code>id = "iron-harbor-&lt;slug&gt;"</code> (perimeter / night-shift /
  old-backup / contractor-day), title с названием архетипа, briefing с
  «Смена … · seed N. Модификаторы: … · Инъектов подрядчика: N.», и обязательно
  вызывает <code>validate()</code>. Новые строки не содержат управляющих
  символов (briefing — одна строка).
* Инъекты blueprint всегда seeded (окно сдвигается от seed), поэтому seed
  воспроизводим и наблюдаем в поведении. Канонический
  <code>iron-harbor.json</code> не тронут: фиксированное окно 240–260 с,
  modifiers default, blueprint=None.
* <code>EngineModifiers::validate()</code>: telemetry_delay_ms 0..=10 000;
  restore_duration_sec 1..=180; restore_data_loss_sla 0..=50. Ошибка
  <code>ScenarioDefinition::validate</code> — как для остальных полей.
* <code>EngineModifiers::summary_ru()</code> — краткие чипы/описание для UI.

## 2. EngineModifiers в движке

<code>EngineModifiers { telemetry_delay_ms: u32, restore_duration_sec: u32,
restore_data_loss_sla: u8, require_live_backup: bool }</code>, default
<code>{0, 45, 0, false}</code> — полностью легаси-поведение. Копируются из
сценария в <code>GameState.modifiers</code> и <code>GameView.modifiers</code>.

* <b>telemetry_delay_ms</b> — сдвигает due-время milestone-событий Standard fog:
  порог X% эмитится, когда <code>now ≥ started + total*X/100 + delay</code>
  (и до <code>completes_at_ms</code>; если задержка съела порог — событие не
  эмитится). Сами логи/Telemetry-улики/инциденты те же. Training поток не
  меняется.
* <b>restore_duration_sec</b> — <code>plan_restore</code> берёт длительность из
  модификатора (default 45); в лог пишется фактическое число секунд; job
  <code>completes_at_ms</code> и <code>begin_restore</code> используют его же.
  <code>RestoreCommand::duration_secs()</code> остаётся 45 для legacy-вызовов,
  но планировщик переопределяет duration.
* <b>restore_data_loss_sla</b> — при завершении Blue-restore (в
  <code>effect_restore_finalize</code>) к <code>self_inflicted_sla</code>
  добавляется N (clamp 100), пересчёт integrity; Ledger пишет
  SelfInflictedSla; SIEM Audit: «data_loss_sla +N — откат … потерял часть
  данных». Работает и вместе с idle-штрафом 10 (сумма). Автономное
  восстановление backup-vault этот штраф НЕ платит (это системное действие, не
  Blue-restore).
* <b>require_live_backup</b>:
  * <code>plan_restore</code> при любом restore (включая backup-vault) сначала
    проверяет: если <code>backup-vault.status != Online</code> →
    <code>CommandErrorCode::BackupVaultUnavailable</code> с сообщением
    «restore недоступен: backup-vault не Online (сейчас …); восстановление из
    резервной копии невозможно…» и hint про автономное восстановление.
    Ошибка появляется и в preview, и в submit.
  * <code>tick_backup_vault_autorestore</code> (вызывается каждый тик после
    старта задач): если vault в <code>Down | Compromised | Isolated</code> —
    первый раз ставит дедлайн <code>now + restore_duration_sec*1000</code> и
    пишет SIEM Warning «автономное восстановление… restore остальных узлов
    заблокирован»; по достижении дедлайна возвращает vault в Online, health
    100, очищает backdoors/подозрительные процессы/restore, снимает доступ и
    pivots Red, пишет SIEM/RedConsole «автономно восстановлен из резервной
    копии», пересчитывает integrity/Ledger. Статус <code>Restoring</code>
    (Blue-джоб уже идёт) не прерывается; статус Online сбрасывает таймер.
  * После авто-восстановления vault снова Online → restore разрешён.
  * При default false авто-восстановления и проверки нет — старые тесты и
    сценарии не меняются.
* Ledger: data loss и обычный idle-штраф попадают в
  <code>self_inflicted_sla</code>/SelfInflictedSla; авто-восстановление
  записывается как AttackerRecovery (outage↓).

## 3. UI / IPC

* <b>Lobby Solo</b>: блок «Архетип смены · ScenarioBlueprint»: select
  «Канон · Iron Harbor» + 4 архетипа, поле seed (0..4294967295; disabled для
  канона), подсказка выбранного архетипа. По умолчанию — «Канон», поэтому
  существующий solo-flow/тесты не изменились. При старте в Tauri уходит
  <code>blueprint: {archetype, seed} | null</code>.
* <b>TopBar</b>: чип <code>data-blueprint="old_backup"</code>,
  <code>data-blueprint-seed="777"</code>, <code>data-modifiers='{...}'</code>:
  «BLUEPRINT · СТАРЫЙ БЭКАП · 777»; title содержит расшифровку модификаторов
  («restore 90 с · data loss SLA −15 · restore требует живой backup-vault …»).
  Показывается только для blueprint-матча.
* <b>TS/IPC/store</b>: <code>BlueprintArchetype</code>,
  <code>EngineModifiers</code>, <code>BlueprintInfo</code>,
  <code>ScenarioBlueprint</code>; <code>startSolo(team,difficulty,fogMode?,
  blueprint?)</code>; Tauri command <code>start_solo(..., blueprint:
  Option&lt;ScenarioBlueprint&gt;)</code> → <code>AppState::
  start_solo_blueprint</code>. Канонический solo идёт через
  <code>MatchEngine::new_solo</code>; blueprint — через
  <code>ScenarioBlueprint::compile</code> → <code>GameState::from_scenario</code>
  → <code>MatchEngine::new(state)</code> с фазой Lobby, тем же fog_mode/AI.
* <b>Границы:</b> blueprint доступен только в Solo (и Red, и Blue; у Red Blue AI
  остаётся Training). Host/Join и кампания по-прежнему запускают канонический
  Iron Harbor; сетевой протокол не менялся (GameView несёт
  modifiers/blueprint в снапшоте).
* Ошибка <code>backup_vault_unavailable</code> добавлена в ERROR_CODE_LABEL;
  ResultOverlay/подсказки используют message бэкенда.

## 4. Тесты и проверка

* Rust: <b>336</b> тестов (core 158, live 128, net 27, desktop 23) — все
  проходят; <code>cargo fmt</code>, <code>clippy --workspace --all-targets --
  -D warnings</code> чисты.
* Новое:
  * <code>rvb-core/tests/stage13_blueprint.rs</code> — 5:
    канон имеет default-модификаторы/blueprint=None; все 4 архетипа × 6 seed
    (включая u64::MAX) компилируются, валидны, детерминированы (повторный
    compile равен), имеют нужный id/title/briefing; дизайн-диапазоны
    модификаторов и injects; seed меняет вывод у каждого архетипа (12 seed →
    >1 вариант); невалидные modifiers отклоняются.
  * <code>rvb-live/tests/stage13_modifiers.rs</code> — 4:
    restore duration 8 с + data_loss 7 (air-gap gateway → restore; job ещё
    Running на 7.9 с, Completed к 8.2 с; self_inflicted_sla 7, integrity 93,
    ledger identity, лог);
    require_live_backup: vault Down + gateway Isolated → preview/submit
    BackupVaultUnavailable; через 10.5 с vault автономно Online (лог), restore
    gateway 10 с разрешён, data_loss 5 → integrity 95;
    telemetry_delay_ms 2000: на контрольной точке только 25% (1 Telemetry), к
    завершению все 25/50/75 (3 Telemetry); 
    OldBackup seed 42 → GameState/GameView несут blueprint, modifiers,
    scenario_id/title/briefing.
  * <code>rvb-desktop</code> +1: <code>solo_blueprint_start_carries_shift_modifiers_and_provenance</code>
    — start_solo_blueprint OldBackup/42 в Standard, view.blueprint/modifiers/
    title; канонический solo остаётся с default-модификаторами и без blueprint.
* <b>CDP</b> (Solo Blue, UI):
  * в лобби выбран «Старый бэкап», seed 777 → <code>get_game_view</code>:
    fog standard, blueprint {old_backup, 777}, modifiers {telemetry_delay_ms
    471, restore_duration_sec 90, restore_data_loss_sla 15,
    require_live_backup true}, scenario_id iron-harbor-old-backup; TopBar chip
    «BLUEPRINT · СТАРЫЙ БЭКАП · 777» с data-атрибутами/подсказкой;
  * emergency_airgap backup-vault → preview restore gateway вернул
    backup_vault_unavailable с сообщением про автономное восстановление; в
    SIEM появился лог автономного восстановления; vault Isolated (90 с
    ожидания в UI не ждали — полный путь покрыт движковым тестом с 10 с).
* <code>npm run smoke:network</code> — 24/24 PASS (канонический сетевой матч
  не затронут; GameView получил только serde-default поля).
* Сборка: Tauri debug exe <b>21 807 104 Б</b>, 21.12.2026 13:04:59,
  SHA-256 <b>41F8F5D32A18D516D6667515B33C3E44E25299AFDFBCCB8974A330E4BBC313CC</b>;
  runtime-копия обновлена и совпадает.
* UI: 62 модуля; eager JS 827.2 КБ / 227.1 КБ gzip (index 278.68/76.70,
  react 219.76/68.63, state 0.35/0.25, xterm 328.41/81.52); CSS 68.1 КБ /
  14.1 КБ gzip (index 63.99/13.06 + xterm 4.13/1.05).

## 5. Ограничения / что дальше

* Топология-архетип одна — Iron Harbor; Blueprint меняет смену (модификаторы,
  фон, инъекты), а не генерирует новую сеть. Полноценные топологические
  архетипы/пресеты — отдельный шаг.
* Blueprint только Solo; Host/Join/кампания — канонический Iron Harbor.
  PvP-сиды и выбор сценария в лобби сети — позже.
* Стандартный <code>ScenarioDefinition.briefing</code> без переносов строк
  (валидатор запрещает control chars) — сменный текст добавлен одной строкой.
* Автономное восстановление backup-vault не платит restore_data_loss_sla и не
  создаёт job (это системный recovery); оно срабатывает только при
  require_live_backup=true и не прерывает уже идущий Blue restore (Restoring).
* telemetry_delay_ms влияет на milestone-события Stage 11 (standard fog), а не
  на все SIEM-логи; при задержке, выходящей за completes, поздние пороги не
  эмитятся.
* <code>restore_data_loss_sla</code> складывается с idle-штрафом 10, если Blue
  делает холостой restore; ledger учитывает обе суммы в SelfInflictedSla.
* Нет 23 утилит (sessions/revoke, бонусный модуль «Личность»), exfil_bytes_per_sec
  (Stage 14), BotProfile-паспортов, spoof-log/CounterProof и полноценных
  топологических архетипов/модификаторов «Окно изменений»/«Тихий четверг».
