# Stage 23 — Документальная разведка: exfil → Заметки, Zero Auto-Map и слепой удар по IP

> **Исторический снимок.** Отчёт об этапе 23 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

Итерация 30 (21.12.2026). Ключевая идея — «бумажная разведка»: успешный `exfil`
документа передаёт его текст оператору в Заметки, но НЕ раскрывает карту сети.
Игрок сам сопоставляет даты, IP, порты и CVE и решает, верить ли документу.

## 1. Zero Auto-Map: что меняется и что не меняется

* `VirtualFile` получил опциональное поле `intel: Option<FileIntel>`:
  * `FileIntelKind { Target, IntelValid, IntelOutdated, DecoyRoutine }`
    (serde snake_case: `target`, `intel_valid`, `intel_outdated`, `decoy_routine`);
  * `FileIntel { kind, document_date: Option<String>, content_snippet: Option<String> }`.
  * `is_canary` остаётся существующим `VirtualFile.canary: Option<CanaryFile>` —
    canary-приманки не смешиваются с документальной разведкой и по-прежнему
    обрабатываются Honey-Creds механикой.
* `effect_exfil` (успешный exfil, требует Root) больше не только помечает файл
  `exfiltrated`: он формирует `ExfilIntel { file_name, file_path, node_id, kind,
  document_date, content, at_ms }` и кладёт в `GameState.exfil_intel`.
  Текст берётся из `content_snippet`; если его нет — краткая сводка «файл выгружен,
  разведывательного содержимого нет».
* **`KnowledgeBase` не меняется:** exfil не добавляет узлы в `known_nodes`,
  порты в `known_ports`, CVE в `known_vulnerabilities` или имена в `known_files`.
  Это проверено сравнением снимков всех четырёх множеств до/после exfil в
  `stage23_documentary_intel`. Текст документа также не попадает в `NodeView`:
  `node_view_for(Red)` вырезает `file.intel` (и `canary`), поэтому знать имя файла
  (например, из linpeas) не значит знать его содержимое.
* `GameView.exfil_intel: Vec<ExfilIntel>` отдаётся только Red-стороне; Blue-вью
  получает пустой список. Это единственный канал, по которому текст доходит до
  интерфейса (он же — событие завершения exfil для Red).
* Canary-файлы: при exfil по-прежнему срабатывает существующий Canary Alert,
  запись в Заметки для них не создаётся (это приманка, а не документ).

## 2. Заметки Red Team: авто-добавление и дедупликация

* `src/store/gameStore.ts`: `maybeAppendExfilNotes(view)` вызывается в
  `fetchViewNow()` для каждого свежего Red-вью с непустым `exfil_intel`.
* Новый блок дописывается в КОНЕЦ текущих `notes` (пользовательский текст не
  перезаписывается и не обрезается):
  * шапка `━━━ EXFIL · <file_name> ━━━`;
  * `Узел-источник: <node_id> · файл: <file_path>`;
  * `Дата документа: <document_date>` (или «не указана»);
  * пустая строка и полный текст `content`.
* Вид документа в заметке намеренно НЕ пишется («устаревший»/«актуальный»):
  внимательный игрок определяет это по дате документа и пометкам ЧЕРНОВИК/УСТАРЕЛО
  в тексте/имени файла. Для устаревших документов `document_date` — 2023/2024.
* Дедупликация: ключ `match_id + ":" + file_name` хранится в localStorage
  `rvb.notes.exfil.v1` (до 300 ключей). Повторные опросы вью и перезагрузка WebView
  не добавляют дубль; новый матч (новый match_id) может добавить документ снова.
  Пользовательские записи при этом сохраняются.
* CDP-проверка: до старта была заметка «Мои заметки: проверить 10.0.1.10 и
  192.168.1.50»; после exfil `topology_2026_12.txt` с gateway в localStorage
  и в textarea Notes появился блок с именем файла, узлом, датой 2026-12-21 и
  текстом; длина 464 символа, исходная заметка на месте; ключ
  `sandbox-local-...:topology_2026_12.txt` записан; после ожидания, повторного
  опроса и reload длина не изменилась (дубля нет). Терминал показал карточку
  EXFIL и строку «разведсводка ... записана в Заметки Red».

## 3. Четыре типа нецелевых документов

* **IntelValid** — актуальные на 21.12.2026 схемы/передача смены/ansible-инвентарь:
  реальные скрытые IP (192.168.1.20/.50/.60/.70), порты (ssh 22, rdp 3389,
  postgresql 5432, rest-server 8000, smb 445), актуальные CVE (CVE-2023-5868,
  CVE-2021-44142, CVE-2024-6387), расписание подрядчика 198.51.100.23.
* **IntelOutdated** — 2023/2024, с явной пометкой ЧЕРНОВИК/УСТАРЕЛО, старыми IP
  (192.168.19.123, 192.168.19.20, 10.0.99.1), старым портом sshd :2222 и старыми
  CVE (CVE-2021-41773, CVE-2021-3156). Внимательный оператор отсеивает по дате.
* **DecoyRoutine** — меню столовой, драйверы принтера, старый access.log,
  лицензия: без сетевых сведений; exfil такого файла занимает время/канал и
  добавляет бесполезную заметку.
* **Target** — обычные целевые файлы (например, clients_dump.sql): intel может
  отсутствовать; exfil создаёт короткую сводку без классификации.

### Канонический iron-harbor.json (11 новых файлов)

| Узел | IntelValid | IntelOutdated | DecoyRoutine |
|---|---|---|---|
| web-public | `/var/www/html/topology_2026_12.txt`, `/etc/ansible_hosts.ini` | `/var/www/html/legacy/network_map_2023.old` (2023-05-14) | `cafeteria_menu_2026.pdf`, `printer_drivers_v3.zip` |
| mail-relay | `/etc/mail/mail_shift_handover.md` | `/var/mail/migration_plan_draft_v1.txt` (2023-11-02) | `mail_relay_lunch_menu.pdf`, `/var/log/nginx/access_old.log` |
| jump-01 | `/home/soc/shift_handover.md` | `/home/soc/network_map_2023.old` (2023-08-18) | `/home/soc/readme_license.txt` |

Все актуальные документы перечисляют реальные скрытые узлы/порты/CVE и
расписание подрядчика; устаревшие содержат неактуальные даты и старые адреса.
Базовые имена файлов уникальны, чтобы дедупликация match_id+file_name не
склеивала разные документы (у mail-relay файл назван mail_shift_handover.md).

### ScenarioBlueprint

`compile()` для NightShift / OldBackup / ContractorDay (не Perimeter) добавляет
на web-public два seed-стабильных файла: `/var/www/html/blueprint/shift_handover_<seed>.md`
(IntelValid, дата 2026-12-21, текст «Режим смены: ...» с текущим `summary_ru()`
модификаторов смены и реальными внутренними IP/CVE) и
`/var/www/html/blueprint/network_map_<year>_seed<seed>.old` (IntelOutdated,
дата 2023/2024, старый IP 192.168.19.x, sshd :2222, CVE-2021-41773, ЧЕРНОВИК).
Старый год/адрес зависят от seed; одинаковый seed детерминирован. Perimeter
сохраняет только канонические документы.

### Полигон (Песочница)

* `SandboxFileConfig` расширен `intel_kind`, `content_snippet`, `document_date`
  (serde default; старые сохранённые схемы `rvb.sandbox.v1` совместимы).
* В конструкторе файла узла: селект «Целевой / Актуальная разведка / Устаревший
  документ / Пустышка / операционный шум», поле даты, textarea содержимого и
  кнопка «Шаблон» (data-sandbox-file-kind, -date, -content, -template).
  Шаблон строит: IntelValid — список реальных узлов/портов стенда; IntelOutdated —
  ЧЕРНОВИК 14.05.2023 с 192.168.19.123 и sshd :2222; Decoy — меню столовой;
  Target — текст цели. Смена типа с пустым текстом сразу подставляет шаблон;
  кнопка «Шаблон» перезаполняет дату/текст в любой момент.
* Базовый пресет теперь содержит на web-public `topology_2026_12.txt` (valid),
  `network_map_2023.old` (outdated) и `cafeteria_menu_2026.pdf` (decoy) — механика
  видна в Полигоне сразу. Компилятор переносит поля в `VirtualFile.intel`;
  валидатор ограничивает текст 4000 символов и дату 40 символами.
* CDP: вкладка ПОЛИГОН → отрисовано 12 файловых строк с 12 селектами, 12 датами,
  12 кнопками «Шаблон» и 3 textarea для intel-файлов; опции типов корректны.
  У /etc/ssh/sshd_config переключение на intel_valid заполнило дату 2026-12-21 и
  текст со всеми узлами/портами; ручная правка перезаписана кнопкой «Шаблон»;
  переключение на intel_outdated + «Шаблон» → дата 2023-05-14, текст «ЧЕРНОВИК ...».

## 4. Blind Targeting: удар по точному IP из Заметок

* В `GameState` добавлены чистые helper-ы `red_contact_reachable_nodes()` /
  `is_red_contact_reachable()`: BFS от gateway по топологии, где переход по
  `requires_pivot`-связи разрешён только с активным pivot на текущем узле;
  целевой узел при этом НЕ обязан быть в KnowledgeBase. Существующий
  `red_reachable_nodes()` для карты/сканирования не изменён.
* Новый `resolve_red_target_blind()` (plan.rs) используется ТОЛЬКО в планировщиках
  `hydra`, `exploit`, `sqlmap`, `ssh`, `chisel` (plan_pivot). Остальные команды
  (nmap, linpeas, exfil, sudo, ...) остаются строгими: сначала разведка/доступ.
  * точный IP существующего узла, ещё не известного Red, + достижимость по
    топологии/активным pivot → plan разрешён (флаг blind_target = true);
  * точный IP существующего узла в недостижимом сегменте (нет pivot) →
    `TargetNotDiscovered`; несуществующий IP → `TargetNotDiscovered`;
  * alias (id/hostname) скрытого узла → `TargetNotDiscovered` (нужен именно IP);
  * известный, но недостижимый узел → прежний `TargetUnreachable`.
* `exploit` для blind-цели не требует, чтобы CVE уже была в KnowledgeBase:
  проверяются реальное наличие CVE на узле, открытый сервис, required_access,
  patched. Для известного узла по точному IP разрешено использовать CVE,
  которая явно упоминается в успешно выгруженном документе (`red_intel_mentions_cve`),
  даже если она ещё не попала в known_vulnerabilities. KnowledgeBase при этом
  не пополняется (paper knowledge остаётся в exfil_intel/Заметках). Без заметок
  та же команда к known-узлу по-прежнему даёт RequirementNotMet.
* **Момент раскрытия:** preview команду не мутирует; при `submit_command(Red)`
  каждый target_nodes, которого ещё нет в known_nodes, добавляется в known_nodes —
  это «момент сетевого контакта». Порты, CVE, файлы и процессы остаются под
  туманом: узел появляется на карте без портов/CVE. Только последующий nmap/
  успешная атака открывает детали. Это «внезапная атака»: перед ней не было
  сканирования, поэтому в SIEM Blue нет алертов nmap — только логи самой атаки.
* **CDP-проверка (базовый Полигон):** после exfil заметки с
  `192.168.1.50 db-internal ... CVE-2023-5868` и без сканирования db-internal:
  preview `exploit --cve CVE-2023-5868 --rhost 192.168.1.50 --payload reverse_shell`
  разрешён (35 с, шум 24); устаревший IP 192.168.19.123 отклонён. После submit
  (job running) в Red-вью впервые появился db-internal с ports=0, vulns=0, files=0;
  job завершился completed/success, доступ User на db-internal; после завершения
  порты/CVE всё ещё 0. Preview known-узла web-public с CVE-2021-23017 из заметки
  разрешён (30 с), при этом known_vulnerabilities Red содержит только gateway.

## 5. Тесты и проверка

* Rust: **368** тестов — core 166, live 149, net 27, desktop 26; 0 failed;
  fmt/clippy -D warnings чисты. Новые файлы: `rvb-core/tests/stage23_intel.rs` (3),
  `rvb-live/tests/stage23_documentary_intel.rs` (4). Обновлены прежние ожидания,
  прямо закреплявшие старое правило «скрытый IP → TargetNotDiscovered»: hydra/
  exploit/sqlmap (stage2_planners), hydra (red_effects); linpeas-тест теперь
  сверяет число файлов с фактическим (новые документы добавили файлы).
* Покрыто тестами: canonical-документы всех трёх узлов и типов; Blueprint-
  генерация valid/outdated для трёх архетипов; exfil valid → exfil_intel,
  неизменность known_nodes/ports/vulnerabilities/files; Blue без exfil_intel;
  intel вырезан из Red NodeView; outdated/decoy kind+даты; blind exact IP только
  для достижимых (pivot), alias/несуществующий/закрытый сегмент → TargetNotDiscovered;
  preview чист, submit раскрывает только узел без портов/CVE; CVE из Notes для
  known-узла по IP; отсутствие CVE в KB без заметок.
* `npm run build` — 68 модулей; eager JS **928.9 КБ / 254.2 КБ gzip** (index
  380.36/103.83, react 219.76/68.63, state 0.35/0.25, xterm 328.41/81.52);
  CSS **71.7 КБ / 14.7 КБ gzip** (67.52/13.61 + 4.13/1.05). Ленивые: Objectives
  28.20/7.10, Operations 15.55/4.97, Notes 2.68/1.35. text-[Npx] <10 = 0
  (626 inline-объявлений).
* Tauri debug exe: **22 693 376 Б**, 21.12.2026 21:54:26, SHA-256
  **6A0C6553068A8C1FB3E591B1CFCDD3EBCBF3E1A984239A2B86802D3922EBCBB6**;
  runtime-копия совпадает. `npm run smoke:network` — PASS на финальной сборке.
* CDP: exfil→Заметки, дедуп после poll/reload, blind strike/раскрытие узла,
  конструктор файлов/шаблоны; JS-исключений не наблюдалось. Временный профиль и
  процесс остановлены, rvb-процессов не осталось.
* Документы: этот файл + README/ARCHITECTURE/ENTRY-AUDIT; 31 md-файл.

## 6. Границы и осознанные решения

* «Бумажная» CVE помогает только при точном IP (alias не работает) и только
  для реально существующей на узле уязвимости; запись CVE в заметке не делает её
  известной карте и не отменяет required_access/patched/открытый сервис.
* Устаревший IP/несуществующий адрес по-прежнему даёт `TargetNotDiscovered`
  (как требует правило маршрутизации) и не создаёт job; старый порт/CVE даёт
  RequirementNotMet на этапе планирования. Отдельного «шумного» job для
  заведомо несуществующего IP нет — это сохраняет строгую валидацию.
* Blind-цель раскрывается при submit и остаётся без портов/CVE; для продолжения
  нужен nmap или данные документа. Соседи по-прежнему раскрываются существующим
  `add_neighbor_knowledge` при получении доступа; логика тумана не переписана.
* Заметки дедуплицируются по match_id+file_name согласно требованию; в
  каноническом сценарии базовые имена уникальны. Одинаковые имена целевых файлов
  (например, access.log) в одном матче дадут один блок — это свойство ключа.
* UI графа не менялся; новых зависимостей нет. Exfil-текст доступен Red только
  через GameView.exfil_intel/Notes; Blue его не получает.
