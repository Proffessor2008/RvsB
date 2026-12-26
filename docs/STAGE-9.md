# Stage 9 — Honey-Creds: фейковый дамп, учётка-приманка и авто-бан точки входа

> **Исторический снимок.** Отчёт об этапе 9 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

Итерация 15 (21.12.2026). Blue научился подкладывать Red фальшивый дамп базы с
учётной записью-приманкой, а движок — ловить попытку входа по этой учётке на
db-internal. Это связка Credential Harvesting (linpeas → exfil) и Canary-файлов.

## 1. Что умеет Blue

Команда:

    honeypot --canary --node web-public
    honeypot --canary --node mail-relay

Второй режим существующей утилиты honeypot (ToolId и число утилит не менялись:
по-прежнему 21; гейтинг кампании по honeypot сохраняется). В обычном Iron Harbor
доступно сразу; в Blue-кампании — с миссии, где открыт honeypot (B4–B6).

* **Где:** только web-public или mail-relay; другие узлы отклоняются
  RequirementNotMet (с подсказкой), Down/Restoring/Isolated — NodeUnavailable.
* **Файл:** фиксированный путь на узел:
  * web-public → <code>/var/www/html/backups/clients_dump_fake.sql</code>
  * mail-relay → <code>/var/backups/mail/clients_dump_fake.sql</code>
  Размер 2.4 МБ, владелец postgres, Confidential — выглядит как настоящий дамп.
* **Учётка-приманка:** <code>admin_backup : Winter2026!</code> (константы
  CANARY_LOGIN / CANARY_PASSWORD в rvb-core). Вход-цель — <code>db-internal</code>.
* **Стоимость:** как у honeypot — 4 с, CPU 4% / RAM 32 МБ / 8 кбит/с, шум 0,
  SLA нет. Повторное размещение на том же узле заменяет файл и перевзводит
  приманку. Blue видит файл в «Карте сети → детали узла» с бейджем CANARY и
  строкой HONEY-CREDS (логин : пароль → вход db-internal, статус
  «размещена / выгружена Red / сработала»); в SIEM — Audit Info HONEY-CREDS.
* **Скрытность для Red:** <code>VirtualFile.canary</code> — Blue-only метаданные.
  В node_view_for для Red поле <code>canary</code> принудительно зануляется:
  Red (и его GameView JSON) видит обычный файл, без пароля и без признака ловушки,
  даже после linpeas. Это проверено сериализацией Red-вью в тестах.

## 2. Путь Red: выгрузка и разбор

1. Blue размещает canary на web-public или mail-relay.
2. Red с foothold User делает <code>linpeas --node &lt;узел&gt;</code> — видит
   путь фейкового дампа среди файлов (как обычный файл).
3. Red с Root делает <code>exfil --node &lt;узел&gt; --file &lt;canary-путь&gt;</code>.
   Файл помечается exfiltrated. В RedConsole дополнительно печатается разбор
   дампа: таблица service_accounts, запись
   <code>admin_backup : Winter2026!</code> и подсказка проверить вход:
   <code>hydra -l admin_backup -P rockyou.txt -t 8 -s 22 db-internal</code>.
   **Синего Critical-алерта на сам exfil нет**: приманка срабатывает только при
   использовании учётки. (Blue видит в карточке файла, что он выгружен, и ждёт.)
4. Red пытается войти с логином admin_backup на db-internal через hydra
   (SSH/22; поддерживаются и другие логин-сервисы hydra, если они открыты).

## 3. Что происходит при попытке входа

Проверка встроена в effect_brute_force после валидации порта/сервиса и до
выдачи доступа. Приманка привязана к **логину** admin_backup: hydra в игре
абстрагирует словарь и не принимает отдельный пароль, поэтому любой перебор с
<code>-l admin_backup</code> по защищённому узлу — это попытка по приманке
(пароль нужен для реалистичного содержимого дампа и подсказки Red). Если Red
использует обычный логин (admin и т.п.), поведение hydra не меняется.

* **db-internal, логин admin_backup, первый раз:**
  * доступ не выдаётся: ни User/Root в state.red.access, ни reverse-shell
    процесса, ни завершения BruteForce-цели; вход отклонён;
  * в SIEM — **Critical IntrusionDetection, source canary**, с точной фразой
    «Попытка входа по скомпрометированной приманке», логином, целью
    db-internal:22 (ssh), origin 203.0.113.42, файлом-приманкой и источником;
    Blue узнаёт IP атакующего (known_attackers);
  * **мгновенный бан точки входа**: для origin 203.0.113.42 устанавливаются
    точечные INPUT DROP (все TCP) на узел-источник приманки (web-public /
    mail-relay) и на db-internal; Red access и pivot на этих узлах отзываются;
    активные/ожидающие Red-задачи, чьи targets содержат узел-источник,
    отменяются (ресурсы освобождаются), с записью AUTO-BAN Audit Warning;
  * файл помечается canary.triggered_at_ms = now; Blue-карточка файла ->
    «СРАБОТАЛА · вход заблокирован, точка входа забанена»;
  * RedConsole Warning: «ВХОД ОТКЛОНЁН — логин 'admin_backup' является
    приманкой Blue (Honey-Creds). Мгновенный бан точки входа: …; Red access и
    pivot отозваны, активные задачи прерваны; трафик заблокирован межсетевым
    экраном Blue.»;
  * SLA/целостность не страдают: DROP точечный, по IP атакующего; авто-правила
    не добавляются в SLA-дрейф.
* **Повторная попытка после срабатывания:** логин всё равно отклоняется; новых
  Critical-алертов/правил не плодим (идемпотентно), Red получает отказ.
* **Логин admin_backup на другом узле (не db-internal):** фейковые учётные данные
  не работают — вход отклоняется как «неверные учётные данные», но тревоги,
  бана и trigger нет; приманка остаётся невзведённой. Обычный hydra с другим
  логином на этом узле работает как раньше.
* **Подавление ложного прогноза:** hydra-план содержит оптимистичную
  RedConsole-строку «перебор завершён — получен foothold User». Если движок
  отклонил вход по приманке, finish_job пропускает эту RedConsole-строку (Blue
  по-прежнему видит фактические SIEM-предупреждения о переборе); Red видит
  только отказ. Это не меняет логи поведения для обычных hydra-задач.
* **Red AI:** после тревоги получает в RedConsole фразу «трафик заблокирован
  межсетевым экраном Blue» на db-internal и запоминает узел как blocked;
  потеря pivot/access на источнике также сокращает его reachability.
* **Последствия для Blue:** авто-DROP нельзя снять отдельной командой в текущем
  билде (правила живут до конца матча); узел-источник остаётся в статусе,
  который был (Online/Compromised), но без Red-доступа/pivot. Целостность не
  меняется.
* **Post-Mortem:** события срабатывания получают теги <code>canary</code> и
  <code>ban</code> (в UI — ПРИМАНКА / БАН), видны сообщение Critical-алерта,
  AUTO-BAN, отказ Red и факт прерывания задачи; в отчёте остаются все события
  обеих сторон.

## 4. Parser, planner, EffectIntent

* <code>HoneypotCommand</code> расширен полем <code>canary: bool</code>
  (serde default; старые формы/JSON совместимы). Режимы:
  <code>--deploy --port … --fake-service … [--node …]</code> (без изменений) и
  <code>--canary --node …</code>. Взаимоисключение --deploy/--canary и
  --canary/--port/--fake-service даёт ConflictingFlags; отсутствие режима или
  --node для canary — MissingRequiredFlag; канонический вид canary:
  <code>honeypot --canary --node &lt;id&gt;</code>.
* <code>EffectIntent::PlantCanary { node, path, login, password, protected_node }</code>
  (wire tag <code>plant_canary</code>); plan_honeypot_canary проверяет разрешённые
  узлы, статус, наличие db-internal и строит Audit-лог.
* Engine: effect_plant_canary добавляет/заменяет VirtualFile с CanaryFile;
  exfil показывает учётку в RedConsole; effect_brute_force вызывает
  trigger_canary_trap; canary_matches_for_login ищет приманки по логину;
  ensure_auto_ban_rule ставит INPUT DROP по /32 хосту; trigger_canary_trap
  отменяет задачи Red на источнике, отзывает access/pivot, пишет Critical-алерт
  и AUTO-BAN-логи.
* Модель: <code>CanaryFile { login, password, protected_node, planted_at_ms,
  triggered_at_ms }</code>, <code>VirtualFile.canary: Option&lt;CanaryFile&gt;</code>,
  константы <code>CANARY_LOGIN / CANARY_PASSWORD / CANARY_PROTECTED_NODE /
  CANARY_WEB_PATH / CANARY_MAIL_PATH</code> и <code>canary_path_for(node)</code>
  в rvb-core::model::network (реэкспорт через rvb_core::*).
* Сетевых/Tauri-команд не добавлялось: canary — обычная команда, которая идёт
  существующим submit_command через host/client и возвращается в Snapshot/логах.

## 5. UI и подсказки

* **Конструктор команд → honeypot:** choice «Режим приманки»:
  --deploy · ложный сервис / --canary · Honey-Creds. В canary-режиме порт и
  fake-service скрыты, показывается обязательное поле «Узел-источник приманки»
  (web-public / mail-relay) с валидацией; предпросмотр показывает 4 с, шум 0,
  effect honey-creds, цель web-public; кнопка «Выполнить» отправляет каноническую
  команду. Черновики Конструктора сохраняют режим и поля (как раньше).
* **Man-страницы:** honeypot man/help показывает оба режима, параметры, пример
  honeypot --canary --node web-public, статус гейтинга. Tab-дополнение honeypot
  предлагает --deploy и --canary.
* **Карта сети → детали узла (Blue):** у canary-файла бейдж CANARY и блок
  HONEY-CREDS с логином/паролем/целью и статусом (размещена / выгружена /
  сработала). Для Red блок не рендерится и метаданные не приходят.
* **Наставник Blue:** после закрытия уязвимостей (и если honeypot доступен,
  canary ещё не размещена) подсказка «Honey-Creds: приманка для учётных данных»
  с примером honeypot --canary --node web-public; generic-урок honeypot также
  описывает оба режима.
* **Post-Mortem:** добавлены теги ПРИМАНКА / БАН; алерт, AUTO-BAN и отказ Red
  видны в единой хронологии.
* **Operations → Firewall:** авто-правила DROP для origin на source и target
  отображаются как обычные правила (источник — /32 хоста, порт не задан).

## 6. Тесты и проверка

* Rust: **305** тестов (rvb-core 150, rvb-live 108, rvb-net 26, rvb-desktop 21).
  Новое:
  * rvb-core +2: <code>honeypot_canary_mode_syntax_wire_roundtrip_and_errors</code>
    (парсер/канон/wire/ошибки), <code>honeypot_canary_only_on_web_public_or_mail_relay_and_uses_db_internal_as_target</code>
    (эффект PlantCanary, пути, запреты, NodeUnavailable, JSON roundtrip).
  * rvb-live +4 (<code>crates/rvb-live/tests/stage9_canary.rs</code>):
    Blue/Red-проекции без утечки canary-метаданных; полный сценарий
    canary → linpeas → exfil (пароль в RedConsole, без Blue-алерта) →
    hydra admin_backup db-internal → Critical-алерт, отказ, авто-DROP на
    web-public и db-internal, отзыв access/pivot, отмена активной Red-задачи,
    known_attackers, недостижимость db-internal, теги canary/ban в Post-Mortem;
    логин приманкой на gateway → отказ без алерта/бана/trigger и обычный hydra
    admin продолжает работать; canary только web/mail + проверка защищённого
    узла и путей.
  * rvb-desktop +1: <code>blue_hint_offers_honeypot_canary_when_hardening_is_done_and_no_canary_is_planted</code>.
  * Существующие тесты honeypot/парсера/планировщика/кампании сохранены.
* <code>cargo fmt --all</code>, <code>cargo clippy --workspace --all-targets -- -D
  warnings</code> — чисто; <code>cargo test --workspace</code> — 305/305.
* <code>npm run smoke:network</code> — PASS 24/24 на финальной сборке.
* Ручная CDP-проверка финальной сборки (изолированная копия exe): Blue solo →
  Конструктор → honeypot → режим --canary (порт/fake-service скрылись, появилось
  обязательное поле узла) → web-public → preview (4 с, 4% CPU, 32 МБ, 8 кбит/с,
  шум 0, эффект honey-creds) → «Выполнить» → в view Blue появился
  <code>clients_dump_fake.sql</code> с canary (admin_backup : Winter2026!,
  protected db-internal), в SIEM — HONEY-CREDS; «Карта сети → web-public»:
  CANARY, HONEY-CREDS · admin_backup : Winter2026! → вход db-internal,
  «РАЗМЕЩЕНА — ЖДЁМ, ПОКА RED КЛЮНЕТ». Red-вью без canary-метаданных проверен
  сериализацией в live-тесте; полный сценарий тревоги/авто-бана — live-тестами.
* Сборка: Tauri debug exe <code>21 083 648</code> Б, 21.12.2026 00:53:44,
  SHA-256 <code>9EBF0853DA4289254795748C2ECF38BE576EDBBF93F09C322C9F182FB3C5FFCE</code>;
  runtime-копия обновлена и совпадает по хэшу.
* UI: 61 модуль; eager JS 806.1 КБ / 221.4 КБ gzip (включая vendor; index
  257.53 КБ / 70.97), CSS 67.6 КБ / 14.0 КБ gzip.

## 7. Ограничения и заметки

* Учётные данные фиксированные: admin_backup / Winter2026!. Кастомизировать
  логин/пароль/путь пока нельзя; узел-источник выбирается (web-public или
  mail-relay), вход-цель всегда db-internal.
* Приманка ловит **логин** admin_backup, а не конкретный пароль: hydra в
  симуляторе не принимает одиночный пароль, а перебирает словарь; пароль из
  дампа — часть реалистичного содержимого и подсказки. При этом фейковая учётка
  не работает ни на одном узле; Critical-алерт и бан — только на db-internal.
* Canary-режим — ручной инструмент Blue; Blue AI его не использует. Red AI не
  обязан клевать: приманка рассчитана на жадного/неаккуратного игрока Red.
* Авто-DROP не снимается отдельной командой (живёт до финиша); это осознанно
  сильная, но условная мера: Blue тратит 4 с и файл, Red должен сам принести
  приманку и использовать логин.
* Приманка не защищает настоящий файл клиентской базы и не мешает Red победить
  другим логином/путём; она наказывает конкретную ошибку credential harvesting.
