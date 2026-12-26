# Stage 14 — Anti-Forensics, BotProfile, exfil_bytes_per_sec, 23 инструмента и бонус «Личность»

> **Исторический снимок.** Отчёт об этапе 14 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

Итерация 20–21 (21.12.2026). Финальный этап плана: закрыты spoof-log с
CounterProof, BotProfile-паспорта (Variant A), скорость эксфильтрации,
23-й арсенал (sessions/revoke) и отдельный бонусный модуль «Личность» из трёх
миссий. Базовая кампания остаётся 12 миссий / 21 инструмент, стандартные
режимы открывают все 23.

**Финальное обновление Stage 24:** паспорта BotProfile больше не описательные —
их коэффициенты управляют behavior-деревьями RedAi/BlueAi; см.
[STAGE-24.md](STAGE-24.md). Исторические формулировки «описательные» ниже
относятся к состоянию Stage 14.

## 1. BotProfile (Variant A): паспорта вместо безликих сложностей

<code>model/bot_profile.rs</code>: <code>BotProfile { team, difficulty, name,
summary, noise_tolerance, bluff_probability, persistence_priority,
paranoia_threshold, tool_weights }</code> (все параметры 0..=100, tool_weights —
BTreeMap «программа → вес»). <code>for_difficulty(team, difficulty)</code> и
<code>all()</code> дают шесть паспортов, жёстко привязанных к прежнему
<code>AiDifficulty</code> (Intern/Specialist/Apt); сериализация AiDifficulty и
старые JSON/тесты не изменились.

| Сторона | Intern | Specialist | Apt |
|---|---|---|---|
| Red | **Script-Bot v4** (шумный, блефует) | **LockBit-Sim** (давит на данные/восстановление) | **APT-41** (тихий, упорный, exfil/shred) |
| Blue | **Дежурный L1** (явные алерты) | **Параноик** (корреляция, canary, патчи) | **Threat Hunter** (охота, изоляция, восстановление) |

* <code>GameView.opponent_profile: Option&lt;BotProfile&gt;</code> — Solo/Campaign
  (human_team.opponent()); Multiplayer → None.
* **UI:** Solo-лобби — карточки сложности показывают имя бота-противника,
  блок «Паспорт противника» — имя, summary и 4 параметра; смена стороны/
  сложности меняет паспорт. Значения дублируются в <code>BOT_PASSPORT</code>
  (labels.ts) для лобби; фактический view несёт backend-профиль.
* **Границы:** параметры — описательные паспорта/данные для будущих
  behavior-деревьев; текущий AI-код не меняет решения от этих чисел (Variant A).

## 2. Anti-Forensics: shred --spoof-ip и CounterProof

* <code>ShredCommand.spoof_ip: Option&lt;Ipv4Addr&gt;</code>; синтаксис
  <code>shred [-u] [-z] &lt;path&gt; --node &lt;id&gt; [--spoof-ip &lt;internal-ip&gt;]</code>;
  canonical включает флаг. Нужен foothold User; fake-IP обязан быть IP
  внутреннего узла сценария (не red_origin_ip, не loopback/unspecified), иначе
  <code>InvalidValue</code>. Новый <code>EffectIntent::SpoofLog</code>
  добавляется после WipeEvidence.
* <b>effect_spoof_log</b> (Evidence только в Standard; Training может
  переписать логи без Evidence-слоя): переписывает свежие логи узла
  (at_ms в последних <code>SPOOF_FRESH_WINDOW_MS=120000</code> мс, не ambient),
  у которых <code>actor_ip == red_origin</code> или сообщение содержит origin:
  actor_ip и текст → fake-IP. Создаёт ложное <code>Evidence { kind: Alert,
  weight: 25, is_spoofed: true }</code> на внутренний узел с fake-IP,
  actor_ip=fake, log_ids = переписанные логи; <code>is_spoofed</code> —
  <code>skip_serializing</code> (клиент не видит подмены). Через
  record_evidence — обычный Incident (Alert, actor_ip=fake). Belief fake-узла
  Suspected 25; <code>first_confirmed_at</code> НЕ ставится; containment не
  стартует; known_attackers не пополняется fake IP.
* <code>LogEntry.actor_ip: Option&lt;IpAddr&gt;</code> добавлен в модель
  (serde default/skip none); push_draft заполняет origin для Red-действий и
  сообщений с origin.
* <b>CounterProof:</b> tcpdump в Standard, покрывающий fake-узел
  (<code>--node fake</code>), fake-IP (<code>host fake</code>), раскрывший
  реальные forensic (revealed_count&gt;0) или без фильтров: активные
  spoof-Evidence → <code>is_retracted=true</code>; создаётся
  <code>Evidence { kind: CounterProof, weight: 0, node_id=fake, actor_ip=origin }</code>.
  belief_for исключает CounterProof; confidence fake-IP → 0 (NoData, если
  других улик нет); known_attackers получает реальный origin.
* <b>Ловушка:</b> <code>effect_install_firewall</code> для Drop/Reject,
  source которого содержит активный spoof-IP, один раз на IP добавляет
  <code>SPOOF_FALSE_BAN_SELF_SLA=15</code> к self_inflicted_sla (ledger
  SelfInflictedSla), пересчёт integrity, SIEM Audit + RedConsole «ложный след
  spoof-log». <code>spoof_penalty_ips</code>; после tcpdump штрафа нет.
* Ограничения: окно свежести 120 с; только логи узла-effect; Evidence-подмена
  только Standard.

## 3. exfil_bytes_per_sec

<code>EngineModifiers.exfil_bytes_per_sec: u32</code> (default **18 432**):
длительность exfil = <code>ceil(size_bytes / bytes_per_sec)</code>, clamp
1..=600 с; main clients_dump.sql (184 320 Б) = 10 с как раньше; при 36 864 Б/с =
5 с. Ресурс/шум/логи прежние, forensic-лог содержит «N с при B Б/с».
Валидация 256..=10 000 000; TS поле, TopBar/summary; UI-поля в лобби нет.

## 4. 23-й арсенал: sessions и revoke (семейство «Личность»)

* <code>ToolId::{Sessions, Revoke}</code>; <code>ToolId::ALL</code> теперь
  **[Self; 23]**; обе — <b>Blue-only</b>, noise 0, длительность 2 с.
  Стандартный solo/campaign-none открывает все 23; базовая кампания учит
  прежние 21 (B6/R6 — базовый арсенал 21; прогресс 21/21 не изменён).
* AST/парсер: <code>sessions [--node &lt;id&gt;]</code>,
  <code>revoke --node &lt;id&gt; --session &lt;pid&gt;</code> (PID 1..u32,
  missing flag → MissingRequiredFlag; Red → ToolForbiddenForTeam).
* <b>sessions</b> (<code>EffectIntent::ListSessions</code>): по узлу или всей
  сети выводит активные/подозрительные сессии. Если есть подозрительные
  процессы (<code>is_suspicious</code>) или backdoors — SIEM Warning
  source <code>sessions</code> (channel auth) с PID/owner; каждый backdoor —
  <code>ID &lt;n&gt;: Kind (Privilege) [BACKDOOR · отзыв сессии невозможен,
  требуется restore --clean-backdoors]</code>. Warning → ProcessSeen 85;
  evidence-правило и incident-правило расширены:
  <code>sessions</code> Warning → <code>ProcessSeen 85</code> → узел
  Confirmed/Incident ProcessSeen. Чистый узел → SIEM Info без улик.
  Planner в Standard отдаёт только Audit-запрос (без утечки списка до
  выполнения), как ps.
* <b>revoke</b> (<code>EffectIntent::RevokeSession</code>): завершает
  подозрительную сессию по PID. Reverse shell без Root/backdoor → удаляет
  процесс, снимает Red access/pivots, возвращает узел Online; при backdoor/Root
  доступ сохраняется (как kill). Служебный PID — Info «отзыв не требуется»;
  неизвестный PID — нейтральное Info «активная сессия PID … не найдена»;
  если PID совпал с ID backdoor — Warning <code>«ID … — backdoor Kind
  (Privilege). [BACKDOOR · отзыв сессии невозможен, требуется restore
  --clean-backdoors]. Сессия не отозвана; выполните: restore --node …
  --clean-backdoors»</code>, backdoor остаётся. Training/Standard используют
  один эффект; Planner не валидирует PID в Standard (нейтральный forecast).
* UI/hints: TS ToolId union + lessons для sessions/revoke; в CommandBuilder
  добавлены карточки/пресеты sessions и revoke в группе «Идентичность /
  Реагирование» (поля node/session, валидация, compose).
* Ограничение: sessions отражает подозрительные процессы/backdoors, а не
  отдельную модель учётных записей; revoke работает по PID процесса-сессии.

## 5. Бонусный модуль «Личность» (3 миссии, отдельно от кампании)

<code>model/bonus.rs</code>: <code>BONUS_MODULE_ID="persona"</code>,
<code>BonusMissionInfo { id, scenario_id, title, side, difficulty, description,
unlocks }</code>, <code>bonus_missions()</code>, <code>bonus_mission(id)</code>,
<code>bonus_scenario(id)</code>.

| id | Сторона | Сложность | Название |
|---|---|---|---|
| <code>bonus-persona-red</code> | Red | Specialist | Личность · Red: перехват сессии |
| <code>bonus-persona-blue</code> | Blue | Specialist | Личность · Blue: аномалии входа |
| <code>bonus-persona-sessions</code> | Blue | Apt | Личность · Перехват сессий (telemetry_delay 1000) |

* Миссии — обычные Iron Harbor-сценарии (campaign=None, все 23 утилиты
  открыты), не входят в <code>campaign_catalog()</code> (там по-прежнему 12) и
  не пишут прогресс в <code>rvb.campaign.v1</code>. <code>unlocks =
  [Sessions, Revoke]</code> — «+2» на отдельной карточке модуля.
* Tauri: <code>get_bonus_catalog()</code>,
  <code>start_bonus_mission(mission_id, fog_mode?)</code> →
  <code>AppState::start_bonus_mission</code>: GameState из bonus_scenario,
  GameMode::Solo, фаза Lobby, AI по difficulty; Blue → Standard по умолчанию
  (fog можно передать), Red → Training (Blue AI). <code>rvb-bonus-tick</code>.
* UI: вкладка «Кампания» в лобби показывает после CampaignPanel отдельную
  секцию <code>data-bonus-module</code> «Бонусный модуль · «Личность»» с
  бейджем «+2 · sessions / revoke», пояснением «вне базовой кампании» и тремя
  карточками (<code>data-bonus-mission</code>) с кнопкой
  <code>data-bonus-start</code>. Store: <code>bonusCatalog/bonusLoading/
  bonusError</code>, <code>loadBonusCatalog</code>,
  <code>startBonusMission</code>; IPC/TS типы; загрузка при offline/init.
* Персистентный прогресс: <code>rvb.bonus.identity.v1 = { completed:
  string[] }</code> (отдельно от <code>rvb.campaign.v1</code>) — при победе
  оператора в бонусной миссии (<code>result.winner === view.team</code>)
  <code>maybeRecordBonusMastery</code> сохраняет scenario_id. UI: бейдж
  <code>ОСВОЕНО n/3 · +2 · sessions / revoke</code>, после 3/3 —
  <code>МАСТЕР · +2 · sessions / revoke</code>; карточки получают
  <code>data-bonus-complete</code> и «ОСВОЕНО», кнопка «Повторить…»;
  <code>data-bonus-progress</code>/<code>data-bonus-mastered</code>.
* Границы: бонусные миссии переиспользуют Iron Harbor (не новые карты), без
  куратора/required_tools; прогресс модуля отдельный и не меняет базовую
  кампанию 12/21.

## 6. Полировочный спринт после аудита

* **Backdoor UX:** sessions выводит рядом с каждым backdoor
  <code>[BACKDOOR · отзыв сессии невозможен, требуется restore
  --clean-backdoors]</code>; revoke на ID backdoor даёт Warning с той же
  инструкцией и <code>restore --node &lt;id&gt; --clean-backdoors</code> вместо
  «сессия не найдена»; backdoor не удаляется (ревок не подменяет restore).
* **Авто-разрешение спуфинга:** при CounterProof связанный Incident
  автоматически переводится в <code>FalsePositive</code> с
  <code>resolution_note = "Опровергнуто: CounterProof (истинный источник
  &lt;real_ip&gt;)"</code>; поле добавлено в Incident (serde default/skip none)
  и TS; ручной пересмотр сбрасывает заметку в set_incident_status. В
  <code>IncidentCards</code> выводится заметка (<code>data-resolution-note</code>),
  в drawer узла — блок «Контрдоказательство · CounterProof» с истинным
  источником, весом, log_ids и временем (data-counterproof).
* **CommandBuilder:** в BLUE_SPECS добавлены «Сессии и токены» (sessions) и
  «Отзыв сессии» (revoke) в группе <b>«Идентичность / Реагирование»</b>;
  поля node/session, numeric-валидация 1..u32, compose, подсказки; иконки
  key/lock.
* **Бонус-прогресс:** см. §5 — rvb.bonus.identity.v1, бейдж 0/3→3/3, «МАСТЕР».
* **Чистка:** убран дублирующийся ключ "tcpdump" в Blue Intern tool_weights;
  в start_solo_blueprint убран лишний enable_ai для канонического solo
  (new_solo уже включает AI; для blueprint-ветки enable_ai остался); исправлен
  смещённый doc-комментарий start_campaign_with_fog.
* **Проверка:** live 136 (+1 backdoor-тест), всего 348; CDP: групповой фильтр
  «Идентичность / Реагирование» показывает обе карточки; prefilled
  rvb.bonus.identity.v1 → 0/3, 2/3, 3/3/МАСТЕР после reload, карточки
  «ОСВОЕНО»/«Повторить».

## 7. Тесты и проверка

* Rust: <b>348</b> тестов (core 161, live 136, net 27, desktop 24) — все
  проходят; fmt/clippy -D warnings чисты.
* Новое/обновлённое:
  * <code>stage14_spoof.rs</code> — 5 (spoof→CounterProof, false-ban SLA,
    валидация, exfil scaling, opponent_profile; после tcpdump — Incident
    FalsePositive + resolution_note с истинным origin, повторно в Blue view);
  * <code>stage14_tools.rs</code> — 3 (sessions Warning→ProcessSeen/Confirmed;
    revoke снимает reverse-shell, access/pivot и возвращает Online; нейтральный
    неизвестный PID; чистый sessions без улик; backdoor ID → подсказка и
    невозможность revoke);
  * <code>rvb-core/tests/stage14_identity.rs</code> — 3 (ToolId::ALL 23,
    парсинг/планирование sessions/revoke, bonus 3 миссии и base catalog 12);
  * <code>rvb-desktop</code> +1: <code>bonus_persona_missions_start_separately_from_base_campaign</code>
    (3 миссии стартуют, Blue Standard/7 узлов, Red Training/1 узел, campaign=None);
  * campaign-тесты обновлены под базовый арсенал 21 + бонусные sessions/revoke
    (base 12, B6/R6 без бонусных утилит); stage2_commands — sample-парсеры для
    sessions/revoke (samples+ufw = 23).
* <b>CDP:</b> вкладка «Кампания» → карточка «БОНУСНЫЙ МОДУЛЬ · «ЛИЧНОСТЬ»»,
  бейдж «+2 · sessions / revoke», 3 карточки; клик «Начать бонусную миссию»
  (Blue) → view scenario_id bonus-persona-blue, title «IRON HARBOR //
  Личность · Blue: аномалии входа», fog standard, campaign null; preview
  <code>sessions --node web-public</code> → tool sessions/dur 2,
  <code>revoke --node web-public --session 4242</code> → tool revoke/dur 2;
  opponent_profile LockBit-Sim. (В прошлом заходе также проверены паспорта
  лобби и spoof/airgap-логи через движковые тесты.)
* <code>npm run smoke:network</code> — 24/24 PASS; <code>npm run build</code> —
  62 модуля, UI 839.2 КБ / 229.9 КБ gzip eager (index 290.65/79.51, react
  219.76/68.63, state 0.35/0.25, xterm 328.41/81.52), CSS 68.3/14.1.
* Сборка: Tauri debug exe <b>22 087 680 Б</b>, 21.12.2026 14:13:20,
  SHA-256 <b>0A57A3C108F1B63CC01C8243DD7AC9674066119999621E54CDB2D1C81B5AD032</b>;
  runtime-копия обновлена и совпадает.

## 8. Ограничения / что дальше

* Глубокие behavior-деревья BotProfile (использование параметров в решениях
  AI) не реализованы; паспорта описательные.
* sessions/revoke — минимальная identity-семантика поверх процессов/backdoors,
  без полноценной модели учётных записей/MFA/lockout; revoke по PID.
* Бонус «Личность» — 3 Iron Harbor-вариации без новых карт и куратора;
  отдельный persist-прогресс rvb.bonus.identity.v1 есть, базовая кампания
  12/21 не менялась.
* spoof-log: окно 120 с, только логи узла, Evidence только Standard; drawer
  показывает CounterProof; is_spoofed клиенту не сериализуется.
* exfil_bytes_per_sec не имеет отдельного UI-поля; в blueprint не выбирается.
* Из идей реализма не сделаны: полноценные топологические архетипы, «Окно
  изменений», «Тихий четверг», PvP-сиды, ветвление кампании, Post-Mortem 2.0
  (causal moments), полный lockout/реальные учётки.
