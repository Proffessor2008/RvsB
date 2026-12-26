# STAGE-6 — Кампания полностью, фоновый трафик и man-страницы

> **Исторический снимок.** Отчёт об этапе 6 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

**Статус:** итерация завершена. Добавлены оставшиеся 10 миссий (R2–R6,
B2–B6) — теперь доступны все 12 и покрыты все 21 утилиты. Реализованы
сюжетные цели GainAccess, гейт победы по required_tools, финальные экзамены
R6/B6, фоновый трафик для каждого сценария (кампания и обычный Iron Harbor)
и локальные man-страницы в терминале. Сюжетная библия — [CAMPAIGN.md](CAMPAIGN.md).

## 1. Что нового

### 1.1 Миссии и прогресс

* 10 JSON-сценариев: r2…r6, b2…b6 (всего scenarios/campaign — 12 файлов).
  У каждого — уникальные briefing/debrief/задачи, накопительный unlocked_tools,
  new_tools/required_tools, opponent, длительность 600 с (R6/B6 — 780 с).
* Кампания 12 миссий: R1 nmap → R2 sqlmap/hydra/exploit → R3 ssh/chisel →
  R4 linpeas/sudo/shred/rm → R5 dd/forkbomb/exfil → R6 весь Red-арсенал;
  B1 iptables/ufw → B2 tcpdump/ps/kill → B3 patch → B4 honeypot → B5 restore →
  B6 весь Blue-арсенал. Все 21 ToolId введены как новые ровно по одному разу.
* CampaignMeta.initial_access / initial_pivots: сюжетные стартовые foothold и
  туннели Red (только для Red, только из known nodes; проверяются валидатором).
  R3 стартует с User на web-public (и известным jump-01), R4 — с User на
  gateway, R5 — с доступами mail-relay/backup-vault и туннелями web-public и
  jump-01.
* ObjectiveKind::GainAccess { node, level } (R2 — User на gateway, R3 — User на
  jump-01). Движок закрывает её по реальному red.access и пишет реплику
  куратора. R4 использует EscalatePrivilege, R5/R6 — ExfiltrateFile.
* **Гейт победы Red:** main-цель Completed больше не завершает матч, пока
  required_tools не применены полностью. R2 не закончится после hydra без
  exploit; R4 — после sudo без shred и rm; R5 — после dd/forkbomb без exfil.
  R1 гейт не ломает (nmap уже применён к моменту recon-победы); R6/B6 с пустым
  required — обычный финальный матч. Победы по integrity/таймеру не обходят
  чек-лист (освоение требует required_tools).
* R6/B6: required_tools и new_tools пусты, unlocked — весь арсенал стороны,
  opponent Apt, 780 с. В UI — «Финальный экзамен», а не пустой чек-лист; в
  ResultOverlay победа = освоение.
* Расширенные кураторские подсказки: R2 — sqlmap → nmap -T1 → hydra → exploit;
  R3 — chisel → ssh → nmap -T1 по jump-01 → hydra → exploit; R4 — linpeas →
  sudo → shred → rm по реальным файлам узла; R5 — dd → forkbomb → exfil.
  Контекстные примеры: nmap -T1 против SIEM-порога, hydra по цели, exploit
  только по раскрытой CVE (иначе сначала nmap), kill по реальному PID, restore
  по реальному Down/Compromised узлу. R1-логика и B1/B2 сохранены.

### 1.2 Фоновый трафик

* ScenarioDefinition.background_traffic: Vec<BackgroundTraffic> (serde default).
  Каждое правило: id, channel (system/auth/audit), source, node?, every_secs
  20..=180, start_after_secs, messages (1..=8, 12..=260 символов).
  Валидатор запрещает >8 правил, спам (every_secs <20), game/alert-каналы,
  неизвестные узлы и red_origin_ip в тексте (иначе Blue AI принял бы фон за
  атаку).
* В каждом из 13 сценариев (обычный iron-harbor + 12 миссий) — 2 собственных
  правила. Примеры: R1 — dns-resolver/NTP/nginx-healthcheck; R2 — nginx-access
  и admin-ops; R3 — netflow и cron DMZ; R4 — authd/cron/logrotate; R5 —
  инфраструктурный netflow и backup-agent; B2 — sensor-summary; B3 — окно
  обслуживания и аудит; B4 — входящий фон периметра; B5 — backup-status;
  B6 — штормовые netflow/ops. Тексты сценариев различаются (проверено тестом).
* MatchEngine хранит ambient_next_ms/ambient_seq; на тике по расписанию
  выбирает сообщение по кругу (детерминированно, без RNG) и пишет два
  LogEntry с ambient=true: SIEM/Info для Blue и RedConsole/Info для Red.
  Уровень только Info, без origin IP, без изменения состояния/AI. На 600 с —
  ~22 события на сторону, на 780 с — ~29. Это осознанно «не слишком много
  шума»: в SIEM строки приглушены, с бейджем ФОН и счётчиком ФОН N; кнопка
  «Скрыть фон/Показать фон» и сброс фильтров. Blue AI не путает фон с атакой:
  тесты проверяют known_attackers пуст, firewall пуст, нет Warning/Critical.
* Обычные игры получают фон из iron-harbor.json; каждая кампанейская миссия —
  свой. HOST/JOIN используют тот же движок и видят фон в SIEM/RedConsole.

### 1.3 Man-страницы утилит

* В терминале: nmap help, nmap man, man nmap, help nmap, nmap --help,
  nmap -h (и для всех 21 программы, включая ufw как отдельную запись).
* Страница строится из того же BuilderSpec, что Конструктор и Tab-подсказки:
  НАЗВАНИЕ, СИНТАКСИС, ОПИСАНИЕ, ФЛАГИ И ПАРАМЕТРЫ (все поля, варианты choice,
  defaults, обязательные операнды), ПРИМЕР, СТАТУС В ЭТОМ МАТЧЕ и СМ. ТАКЖЕ.
  Для example/description используется источник правды builderSpecs — не
  дублируется вручную.
* Статус учитывает сторону/кампанию: «открыта в этой миссии», «ещё не открыта
  в кампании (tool_not_unlocked; документация доступна)», «чужая сторона».
  Закрытая утилита тоже показывает страницу — это только справка.
* Вызов не уходит в submit_command, не тратит время, не пополняет used_tools и
  не обходит гейт. Неизвестное имя → «раздел не найден» со списком известных
  утилит. help/man без второго слова по-прежнему печатают краткую справку.
* Оформление: заголовки/флаги/примеры ANSI-стилями, ширина по term.cols с
  запасом, чтобы слова не разрывались переносом.

### 1.4 UI

* types.ts/ipc/labels: gain_access, ambient, initial_access/pivots (JSON
  переносится без изменений); ObjectivesWindow — gain_access («Получение
  доступа», уровень) и финальный экзамен; ResultOverlay — нейтральные причины
  победы для recon/gain_access/escalate/exfil и «победа = освоение» для R6/B6.
* LobbyModal показывает 6 миссий на ветку, счётчики «6 мисс.», 0 шагов у финала.
  Лента SIEM — ФОН-строки, счётчик, фильтр; RedConsole показывает ambient Info.
* README/ARCHITECTURE обновлены; скриншоты: stage6-b1-ambient-siem.png
  (B1 SIEM с ФОН-строкой), а также stage5-*.

## 2. Проверка

* cargo test --workspace — **288 passed, 0 failed**:
  rvb-core **148** (138 базовых + 8 campaign + 2 background_traffic),
  rvb-live **96** (86 базовых + 8 campaign + 2 background_traffic),
  rvb-net 25, Tauri **19** (16 + 1 all-12 session + 2 Stage 2 hint).
* cargo clippy --workspace --all-targets -- -D warnings — чисто;
  cargo fmt --all -- --check — чисто.
* npm run build — 59 модулей; eager JS 776.1 КБ / 213.2 КБ gzip, CSS 64.6 КБ /
  13.5 КБ gzip; lazy ObjectivesWindow/Operations/Notes на месте.
* npm run smoke:network — 24/24 (после фоновых изменений; см. ниже).
* **Живой CDP-прогон R2 (embedded exe, чистый профиль):**
  - лобби: 6 Red + 6 Blue миссий, R2 «Инъекция и взлом», 4 шага, брифинг;
  - старт: mode=campaign/red/intern; unlocked=[nmap,sqlmap,hydra,exploit];
    required=[sqlmap,nmap,hydra,exploit]; new=[sqlmap,hydra,exploit];
    main=gain_access gateway/user; узлы gateway+web-public;
  - hint шаг 10 sqlmap → sqlmap из терминала (job #1, шум 36) → hint шаг 11
    nmap (-T1, пример 10.0.0.1) → nmap (job #2, шум 34) → hint шаг 12 hydra →
    hydra -t 8 (job #5, шум 26): access gateway=user, main Completed, но матч
    НЕ завершён (гейт ждёт exploit) → hint шаг 13 exploit (конкретная CVE) →
    exploit (job #6, шум 30) → победа Red/MainObjectiveCompleted;
  - ResultOverlay: «МИССИЯ R2 ОСВОЕНА», 4/4 шага, дебриф, 19 записей;
    hint шаг 100; localStorage completed = [campaign-r2-injection-and-breach];
  - в ленте RedConsole видны ФОН-строки (nginx-access/authd); JS-исключений 0.
* **Man-страницы в живом терминале:** до старта nmap help вывел страницу
  (СИНТАКСИС, ФЛАГИ И ПАРАМЕТРЫ, ПРИМЕР, СТАТУС, СМ. ТАКЖЕ); после R2
  hydra help вывел синтаксис/флаги/статус «Открыта в этой миссии R2», при этом
  used_tools и число задач не изменились (4/4), т.е. справка не submit.
* **Фон в B1 (живой UI):** после 10 с в SIEM появилась строка INFO · ФОН ·
  netflow «входящий фон периметра — 128 пакетов/с…»; в шапке «ФОН 1»;
  «Скрыть фон» уменьшил строки 4→3 и убрал ambient, «Показать фон» вернул.
  B1 hint при этом остался iptables. Скриншот — stage6-b1-ambient-siem.png.
* Автотесты покрывают: 12-миссионный каталог без топологии; покрытие 21
  утилиты; GainAccess/initial access/pivots; R2/R3/R4/R5 полные цепочки и гейт
  победы; R6/B6 конфигурацию; все 12 стартов через AppState и первый hint;
  контекстные hint-переходы; фоновый трафик (валидация, частота, адресность,
  отсутствие атакующего IP, спокойствие Blue AI, различие сценариев).
* Финальный embedded exe (tauri build --debug --no-bundle, после последней
  правки ширины man-страниц): **20 484 096 Б**, 20.12.2026 23:28:21.
* npm run smoke:network — **24/24** после фоновой рутины: HOST/JOIN, xterm,
  ленивые чанки и отсутствие JS-исключений сохранены.

## 3. Файлы

* Новые: scenarios/campaign/r2…r6, b2…b6 (10 JSON), src/lib/toolManual.ts,
  crates/rvb-core/tests/background_traffic.rs,
  crates/rvb-live/tests/background_traffic.rs, docs/STAGE-6.md,
  docs/screenshots/stage6-b1-ambient-siem.png.
* Изменены: rvb-core model/{campaign,objective,scenario,state,log}.rs,
  tests/campaign.rs; rvb-live engine.rs, ai.rs (тест), tests/{campaign,ai,
  engine_core,red_effects}; rvb-desktop hints.rs, session.rs; UI types.ts,
  labels.ts, ObjectivesWindow.tsx, ResultOverlay.tsx, SiemLogsWindow.tsx,
  TerminalWindow.tsx; iron-harbor.json + все campaign JSON (background_traffic),
  docs/{CAMPAIGN,ARCHITECTURE,README}.md, STAGE-5.md (пометка истории).

## 4. Ограничения / что дальше

* Нет последовательной блокировки миссий: R2–R6/B2–B6 доступны сразу; прогресс
  освоения (localStorage) уже есть. Следующий естественный шаг — открывать
  следующую миссию после освоения предыдущей.
* R6 против Apt Blue — тяжёлый финальный экзамен; автотестом проверена его
  конфигурация и полный арсенал, но не гарантируется победа человека над Apt
  Blue. R1–R5 пройдены автотестами движка (R2 — ещё и вручную через UI).
* B6 против Apt Red: конфигурация/арсенал проверены; отдельного «идеального»
  прохождения человеком нет — Blue может выиграть по таймеру с полным
  арсеналом; mastery требует победы (required пуст).
* Полный автопрогон движка выполнен для R1–R5 и B1. Для B2–B5 автоматически
  проверены валидация сценария, старт через AppState, первый кураторский hint,
  гейтинг/арсенал; полный сценарий «tcpdump → ps → kill → победа», patch,
  honeypot и restore в автотестах не проигран (механики этих инструментов
  покрыты базовыми тестами движка).
* Фон детерминированный, без случайных инцидентов; это осознанно, чтобы не
  создавать ложных алертов и не мешать обучению.
* Кампания остаётся локальной (solo vs AI); сетевые HOST/JOIN — обычный сценарий.
