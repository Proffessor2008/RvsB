# Сюжетный режим «Инцидент: Железная Гавань»

**Статус:** реализованы все 12 миссий (R1–R6, B1–B6) и бонусный модуль
«Личность» (3 миссии), полное покрытие 23 утилит из ToolId (13 Red + 10 Blue),
сквозной прогресс освоения, фоновая рутина сценариев и локальные man-страницы.
Отчёт об итерации — [STAGE-6.md](STAGE-6.md), финальный релиз —
[STAGE-24.md](STAGE-24.md); история Этапа 1 — [STAGE-5.md](STAGE-5.md).

## 1. Концепция

Один кибер-инцидент в портово-логистическом хабе **Iron Harbor** показан с двух
независимых сторон. Обе ветки — канонические взгляды на одну ночь.

| Ветка | Кампания | Роль | Куратор |
|---|---|---|---|
| Red | **Операция «Тихий Прилив»** | проникнуть в гавань, закрепиться и вынести данные | Куратор |
| Blue | **Протокол «Волнорез»** | удержать периметр, закрыть бреши и сохранить целостность | Руководитель SOC |

Кампания встроена в существующий движок: миссия — валидируемый
ScenarioDefinition с блоком campaign. Используются тот же MatchEngine, AI 2.0,
ObjectiveBoard, GameView, get_tutorial_hint и система логов. Обычный
iron-harbor.json не содержит campaign: все 23 утилиты открыты, а фоновая рутина
и обычные правила победы/поражения сохранены.

## 2. Двенадцать миссий

| Код | Название | Ветка | [NEW] / открывает | required_tools (порядок шагов) | AI-противник | Длит. |
|---|---|---|---|---|---|---:|
| R1 | Внешний контур | Red | nmap | nmap | Intern Blue | 600 с |
| R2 | Инъекция и взлом | Red | sqlmap, hydra, exploit | sqlmap, nmap, hydra, exploit | Intern Blue | 600 с |
| R3 | Слепая зона и туннели | Red | ssh, chisel | chisel, ssh, nmap, hydra, exploit | Intern Blue | 600 с |
| R4 | Призрак в ядре | Red | linpeas, sudo, shred, rm | linpeas, sudo, shred, rm | Specialist Blue | 600 с |
| R5 | Удар по инфраструктуре | Red | dd, forkbomb, exfil | dd, forkbomb, exfil | Intern Blue | 600 с |
| R6 | Железная Гавань | Red | — (весь арсенал) | — (финальный экзамен) | Apt Blue | 780 с |
| B1 | Периметр под огнём | Blue | iptables, ufw | iptables, ufw | Intern Red | 600 с |
| B2 | Глубокий пакетный анализ | Blue | tcpdump, ps, kill | tcpdump, ps, kill | Intern Red | 600 с |
| B3 | Латание брешей | Blue | patch | patch | Specialist Red | 600 с |
| B4 | Ловушка для хищника | Blue | honeypot | honeypot | Specialist Red | 600 с |
| B5 | Аварийное восстановление | Blue | restore | restore | Specialist Red | 600 с |
| B6 | Шторм в Гавани | Blue | — (весь арсенал) | — (финальный экзамен) | Apt Red | 780 с |

Арсенал накопительный: в R2 доступны nmap + три новинки, в R3 — всё из R2 плюс
ssh/chisel и т.д.; в R6 открыты все 13 Red-утилит, в B6 — все 10 Blue-утилит
(8 базовых + sessions/revoke из бонуса «Личность»).
R6/B6 — финальные экзамены: [NEW] и обязательного чек-листа нет, победа стороны
и есть освоение. В R2–R5 победа Red по главной цели дополнительно **гейтится**
required_tools: матч не завершится, пока не применены все обязательные шаги.
В B2–B5 победа Blue сама по себе миссию не осваивает — нужны все required_tools.

**Прокси-туннели вместо proxychains.** R3 использует оба сетевых инструмента из
ToolId — ssh и chisel (отдельной proxychains в проекте нет).

### Покрытие всех 23 утилит

| Утилита | Ветка | Где осваивается | Навык |
|---|---|---|---|
| nmap | Red | R1 (новый), R2, R3 | флаги -sS/-sT/-sV/-p/-T1..-T4/--script=vuln; шум и туман войны |
| sqlmap | Red | R2 (новый) | SQL-инъекция, --dbs/--dump, --level/--risk |
| hydra | Red | R2 (новый), R3 | подбор SSH, потоки -t и шум |
| exploit | Red | R2 (новый), R3 | CVE, payload reverse_shell/web_shell/persistence |
| ssh | Red | R3 (новый) | туннель -D/-L через foothold |
| chisel | Red | R3 (новый) | pivot за trust boundary |
| linpeas | Red | R4 (новый) | разведка файлов и векторов повышения прав |
| sudo | Red | R4 (новый) | эскалация до Root + backdoor |
| shred | Red | R4 (новый) | anti-forensics: перезапись и удаление логов |
| rm | Red | R4 (новый) | удаление файлов и следов |
| dd | Red | R5 (новый) | дисковый шторм как диверсия |
| forkbomb | Red | R5 (новый) | шторм процессов как диверсия |
| exfil | Red | R5 (новый) | выгрузка главного файла |
| iptables | Blue | B1 (новый) | точечный DROP по IP без SLA |
| ufw | Blue | B1 (новый) | алиас iptables, отдельное применение |
| tcpdump | Blue | B2 (новый) | раскрытие forensic-следов и IP атакующего |
| ps | Blue | B2 (новый) | поиск reverse shell/persistence |
| kill | Blue | B2 (новый) | снятие процесса и потеря доступа Red |
| patch | Blue | B3 (новый) | закрытие CVE за patch_seconds |
| honeypot | Blue | B4 (новый) | ловушка, Critical SIEM и known_attacker |
| restore | Blue | B5 (новый) | 45-с восстановление, --clean-backdoors |
| sessions | Blue | Бонус «Личность» (3 миссии) | активные сессии/backdoors, ProcessSeen/Incident |
| revoke | Blue | Бонус «Личность» (3 миссии) | отзыв сессии/процесса, clean restore |

Базовые 21 ToolId введены как новые ровно в одной главе (R1–R5: 13 Red; B1–B5:
8 Blue) и остаются открытыми дальше. R6/B6 дают практику на всём арсенале.
Бонусный модуль **«Личность»** (3 отдельные миссии вне прогресса базовой
кампании 12) осваивает **sessions** и **revoke** — ещё 2 Blue-утилиты; всего
23 (13 Red + 10 Blue). Прогресс бонуса отдельный — rvb.bonus.identity.v1.

## 3. Сюжетные цели и стартовые условия

* **R1 «Внешний контур»** — цель ReconTargets: [gateway, web-public], max_noise
  59. Тихий nmap с -sV и --script=vuln по обоим узлам; T2 даёт шум 40, T1 — 34.
  Победа Red; новая утилита nmap.
* **R2 «Инъекция и взлом»** — цель GainAccess: User на gateway. Известны gateway
  и web-public. Цепочка: sqlmap по web-public → скрытный nmap -T1 по gateway →
  hydra SSH → exploit CVE-2024-6387. Победа гейтится всеми четырьмя шагами.
  Важно: T2-скан (шум 40) и шумный hydra успевают разбудить Intern Blue — он
  ставит DROP на gateway. Подсказки ведут через T1 и -t 8 (шум 34 и 26).
* **R3 «Слепая зона и туннели»** — цель GainAccess: User на jump-01. Стартовый
  секретный foothold User на web-public (из R2) и известный jump-01; chisel +
  ssh поднимают pivot через web-public; затем nmap -T1 по jump-01, hydra SSH и
  exploit CVE-2024-6387. Intern Blue не запускает tcpdump, поэтому тихая цепочка
  не раскрывается; шумный путь и Specialist-защита требуют другой тактики.
* **R4 «Призрак в ядре»** — цель EscalatePrivilege: Root на gateway. Стартовый
  User на gateway. linpeas раскрывает файлы, sudo даёт root, затем shred -u -z
  /var/log/auth.log и rm -f /etc/ssh/sshd_config. Победа ждёт все четыре шага.
  Specialist Blue коррелирует статусы узлов и патчит CVE — надо успеть.
* **R5 «Удар по инфраструктуре»** — цель ExfiltrateFile: db-internal,
  /srv/postgres/dumps/clients_dump.sql. После R4 у Red остаются туннели
  web-public и jump-01 и доступы User на mail-relay и backup-vault. dd по
  mail-relay и forkbomb по backup-vault — обязательные диверсии; затем hydra
  SSH на db-internal, sudo и exfil. Победа гейтится всеми тремя шагами.
* **R6 «Железная Гавань»** — 13 минут, Apt Blue, весь Red-арсенал, без [NEW].
  Обычная главная цель — эксфильтрация дампа клиентской базы; победа = освоение.
* **B1** — как в Этапе 1: iptables + ufw, точечные DROP, SIEM и ufw-алиас.
* **B2 «Глубокий пакетный анализ»** — Intern Red; tcpdump раскрывает forensic и
  IP, ps находит reverse shell/persistence, kill снимает процесс. Три шага
  обязательны; старые iptables/ufw остаются в арсенале.
* **B3 «Латание брешей»** — Specialist Red; patch обязателен. Нужно удержать
  целостность до таймера; старые инструменты доступны.
* **B4 «Ловушка для хищника»** — Specialist Red; honeypot обязателен. Приманка
  на web-public:2222 (fake ssh) ловит Red; полезно ставить до его скана.
* **B5 «Аварийное восстановление»** — Specialist Red; restore обязателен.
  Восстановление Down/Compromised узла за 45 с, --clean-backdoors против persist.
* **B6 «Шторм в Гавани»** — 13 минут, Apt Red, весь Blue-арсенал, без [NEW].
  Победа при TimeExpired и целостности >0 = освоение.

## 4. Механика в коде

### Модель (rvb-core)

* ScenarioDefinition.campaign: Option<CampaignMeta>. Поля: branch,
  mission_number, code, operation_title, curator, briefing, debrief,
  unlocked_tools, required_tools, new_tools, initial_known_nodes, initial_access,
  initial_pivots, opponent (AiDifficulty). initial_access/initial_pivots — только
  для Red и только из initial_known_nodes; валидатор проверяет все ссылки.
* required_tools может быть пустым только у финальных экзаменов R6/B6 (new_tools
  тогда тоже пуст). new_tools ⊆ required_tools; required ⊆ unlocked.
* GameState.campaign — CampaignState: meta + used_tools + recon_done.
  Scene seeding: initial_known_nodes → знание Red; initial_access → доступ User
  без статуса Compromised и без бесплатной улики для Blue AI; initial_pivots →
  готовые туннели. GameView.campaign — тот же flat-объект.
* ObjectiveKind: ReconTargets (R1), GainAccess { node, level } (R2/R3),
  EscalatePrivilege (R4), ExfiltrateFile (R5/R6 и Blue-миссии). validate
  проверяет узлы/уровни/файлы; GainAccess не допускает level=None.
* is_tool_unlocked ограничивает только сторону оператора; AI-противник не
  ограничен. plan_command/plan_parsed возвращают ToolNotUnlocked
  (tool_not_unlocked); raw-программа ufw проверяется отдельно.

### Движок (rvb-live)

* requested_tools: job_id → исходная программа; used_tools пополняется по
  завершённым задачам оператора (ufw засчитывается как ufw при job.tool =
  Iptables). Задачи AI в прогресс не идут.
* R1: тихий recon — ScanPorts с service_detection && vulnerability_script и
  noise ≤ max_noise добавляет узлы в recon_done; когда все узлы закрыты,
  main становится Completed → победа Red.
* R2/R3: после завершения задачи оператора GainAccess сверяется с реальным
  red.access; при достижении уровня main становится Completed + реплика
  куратора.
* **Гейт победы Red:** main Completed не завершает матч, пока
  campaign.required_tools_done() ложно (кроме пустого required у R6/B6).
  После последнего обязательного шага матч закрывается победой
  Red/MainObjectiveCompleted. Победы по integrity/таймеру гейт не обходят:
  они возможны, но миссия не будет освоена без required_tools.
* Сюжетные first-use реплики для всех 23 утилит, реплика при закрытии
  required_tools, реплика при выполнении GainAccess; Blue-реплики идут в SIEM
  от source=curator, Red — в RedConsole. IP атакующего в них нет.
* **Фоновая рутина сценария:** ScenarioDefinition.background_traffic +
  GameState.background_traffic. MatchEngine хранит ambient_next_ms/ambient_seq;
  на каждом тике с фиксированным периодом (every_secs, start_after_secs)
  выбирает сообщение по кругу (без RNG), пишет пару LogEntry с ambient=true:
  SIEM/Info для Blue и RedConsole/Info для Red. Уровень только Info, без
  red_origin_ip и без алертов: Blue AI игнорирует (не learn attacker, не
  firewall). Валидатор: 20..=180 с период, ≤8 правил, 1..=8 сообщений, только
  channel system/auth/audit, source не game/iptables, длина 12..=260.
  В каждом из 13 сценариев — 2 собственных правила (netflow/nginx/dns/healthcheck/
  backup/admin и т.п.), ~22 события за 600 с и ~29 за 780 с на сторону.

### Куратор и man-страницы

* hints.rs: при view.campaign выводятся только открытые шаги:
  1) завершённый матч — «миссия освоена/не освоена» + недостающие required;
  2) первый незакрытый required_tool — синтаксис, назначение, пример;
  3) R1 — следующий непросканированный узел ReconTargets и лимит шума;
  4) после required — обычный наставник, если его инструмент открыт, иначе
     безопасная сводка.
  Контекстные примеры: R1 nmap по узлам recon; R2/R3 nmap -T1 по цели;
  hydra по цели; exploit — только по уже раскрытой CVE, иначе сначала nmap;
  linpeas/sudo — по узлу с foothold; shred/rm — по реальным файлам узла (из
  linpeas); kill — по реальному подозрительному PID; restore — по реальному
  Down/Compromised узлу; dd/forkbomb — с напоминанием о foothold. Для всех 23
  ToolId есть урок и пример; sessions/revoke — в бонусе «Личность».
* **Локальные man-страницы в терминале:** nmap help | nmap man | man nmap |
  help nmap | nmap --help | nmap -h. Строятся из тех же BuilderSpec, что
  Конструктор и автодополнение: НАЗВАНИЕ, СИНТАКСИС, ОПИСАНИЕ, ФЛАГИ И
  ПАРАМЕТРЫ (все поля, значения choice, defaults, обязательность), ПРИМЕР,
  СТАТУС В ЭТОМ МАТЧЕ (открыта/закрыта в миссии/чужая сторона), СМ. ТАКЖЕ.
  Это чисто локальная справка: не submit, не used_tools, не обходит гейт.
  Закрытая утилита всё равно показывает страницу с явной пометкой.
  Неизвестное имя → «раздел не найден» со списком утилит.

### Tauri и UI

* get_campaign_catalog() → 12 CampaignMissionInfo (R1–R6, B1–B6), без топологии
  и скрытых целей; start_campaign(scenario_id) → SessionInfo с mode=campaign.
  start_campaign запускает обычный локальный human-vs-AI движок; права/сторона
  и сложность берутся из CampaignMeta.
* Лобби: вкладка «КАМПАНИЯ», ветки, 6 миссий на ветку (13-минутные финалы,
  0 шагов), брифинг, [NEW], обязательные шаги, открытый арсенал.
* Конструктор/Tab/help показывают только unlocked_tools; [NEW] — new_tools;
  в R6/B6 открыт весь арсенал. ObjectivesWindow: блок кампании, чек-лист
  required (NEW/ПРИМЕНЕНО), прогресс ReconTargets, для финала — «Финальный
  экзамен» вместо пустого чек-листа. ResultOverlay: «МИССИЯ R? ОСВОЕНА»,
  дебриф, 4/4 шага, нейтральные причины победы для recon/gain_access/root/
  exfil; «не освоена» при нехватке шагов. localStorage rvb.campaign.v1
  хранит completed; в лобби «ОСВОЕНО».
* SIEM: фоновые записи с бейджем ФОН, приглушены; в шапке счётчик ФОН N;
  кнопка «Скрыть фон»/«Показать фон»; сброс фильтров возвращает фон.
  В RedConsole фоновые строки тоже INFO и неотличимы от иной служебной
  телеметрии (source netflow/cron/...), но не считаются действиями.

## 5. Проверка

* cargo test --workspace — **288 passed**: rvb-core 148 (138 + 8 campaign +
  2 background), rvb-live 96 (86 + 8 campaign + 2 background), rvb-net 25,
  Tauri 19 (16 + 1 all-missions session + 2 Stage 2 hint).
* clippy --workspace --all-targets -- -D warnings и fmt-check — чисто.
* npm run build — 59 модулей; eager JS 776.1 КБ / 213.2 КБ gzip, CSS 64.6 КБ /
  13.5 КБ gzip (мануалы + UI фона); lazy Objectives/Operations/Notes на месте.
* npm run smoke:network — прежний HOST/JOIN E2E; проверить после фоновых
  изменений (см. STAGE-6).
* Реальные CDP-прогоны: R1 (Этап 1), R2 полностью через UI (sqlmap → nmap T1 →
  hydra → exploit, шаги 10–13 → 100, «МИССИЯ R2 ОСВОЕНА», 4/4, localStorage),
  B1 (iptables+ufw, ФОН-строки в SIEM, скрытие/показ фона), man-страницы
  nmap/hydra, 12 миссий в лобби. Подробности — [STAGE-6.md](STAGE-6.md).

## 6. Ограничения и дальнейшее

* Последовательной блокировки миссий нет: все 12 доступны сразу, освоение
  копится в localStorage. Следующий шаг — открывать R(n+1)/B(n+1) после
  освоения предыдущей (и, возможно, отдельный слот сложности).
* R6 против Apt Blue — сложный финальный экзамен; автоматический проход
  человеком не гарантируется балансом (AI 2.0), но сценарий валиден, арсенал
  открыт, подсказки работают. B6 против Apt Red проверяется движком.
* Фоновая рутина детерминирована (без случайных всплесков) и намеренно
  тихая: 2 правила на сценарий, ~22–29 событий на сторону за матч; при желании
  её можно скрыть в SIEM.
* Кампания — локальный solo-режим против AI; HOST/JOIN остаются обычными
  сценариями (в сетевой игре фоновый трафик идёт в общем движке, а man-страницы
  доступны в терминале).
* Man-страницы строятся из BuilderSpec; при добавлении новой утилиты нужно
  обновить её поля — документация обновится автоматически.
