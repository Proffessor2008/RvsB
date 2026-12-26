# Горизонт 0 — «Стабилизация 0.1.x»: план, журнал и отчёт

> **Датированный отчёт горизонта, версия `0.1.4`.** Более поздние горизонты уже реализованы; актуальный срез 0.5.0 — [HORIZON-4](HORIZON-4.md), [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md). Живые замеры, отмеченные здесь как несделанные, не проводились; навигатор — [карта документации](README.md).<!-- history-banner -->

Версия: `0.1.4`. Начат 26.12.2026, отчёт составлен 26.12.2026.
Предыдущая версия (baseline): `0.1.0` (Stage 27), бэкап
`backups/v0.1.0-stage27-baseline/`.

## Статус горизонта

| Критерий из цели | Статус | Доказательство |
|---|---|---|
| 0 известных блокеров входа | **выполнено для автоматизированных путей** | `firstVisit` исправлен (свежий и bonus-only профиль → «Кампания → R1»), a11y-smoke 24/24 на `release/rvb-desktop.exe`, smoke portable и установленной копии, полный Хардкор 9 прогонов без единого исключения страницы |
| newcomer-тест 5–7 человек без подсказок | **НЕ ПРОВЕДЕНО** | нужны 5–7 живых людей; подготовлены `docs/USABILITY-PROTOCOL.md` и `reports/h0/usability-newcomer-template.csv` (статус NOT CONDUCTED). Агент не может заменить этот прогон |
| все пути 100/115/130% проверены | **выполнено** | полный Хардкор до Result/Post-Mortem на UI 100%, 115%, 130% (окно 1707×960) и на окнах 1366×768 и 1180×720; доп. комбинации «размер × масштаб» — см. матрицу ниже |
| Result/Post-Mortem на 115/130% в реальном окне | **выполнено** | `reports/h0/verify-hardcore-115.json`, `verify-hardcore-130.json`, скриншоты `hardcore-115-*`, `hardcore-130-*` |
| 1366×768, 1180×720 | **выполнено** | реальное изменение размеров окна, `innerWidth/innerHeight` подтверждены в отчётах, скриншоты `hardcore-1366x768-*`, `hardcore-1180x720-*` |
| обновить галерею актуальных скриншотов | **выполнено** | `docs/GALLERY.md`, `docs/screenshots/gallery-*`, `hardcore-*`, `release-*` |
| accessibility-минимум | **выполнено** | `src/lib/useFocusTrap.ts` + 5 диалогов, aria-live только для важных алертов, `:focus-visible`, пауза SIEM с клавиатуры; 24/24 проверок |
| firstVisit + доки про 8+2 Blue | **выполнено** | `LobbyModal.tsx`, README/CAMPAIGN/GAME-OVERVIEW; проверки a11y-smoke |
| автоматизация релиза | **выполнено** | `scripts/verify-release.mjs`, `scripts/verify-build-repro.ps1`, `docs/RELEASE-CHECKLIST.md`; см. раздел «Релиз» |

**Вывод.** Инженерная часть Горизонта 0 (0.1.1–0.1.4) закрыта и подтверждена
прогонами на реальном окне. Единственный невыполненный критерий — полевой
newcomer-тест с людьми: он требует участия 5–7 человек и не может быть
подменён агентом. Горизонт 1 (0.2.0) начинается только после того, как этот
тест будет проведён по готовому протоколу; до этого момента он остаётся
открытым пунктом, а не «галочкой».

## 0.1.1 — firstVisit и документация

* Причина бага: `firstVisit` вычислялся как
  `campaignCompleted.length === 0 && bonusCompleted.length === 0`, поэтому
  прохождение бонуса «Личность» отменяло сценарий «Кампания → R1» для нового
  игрока.
* Исправление (`src/components/LobbyModal.tsx:612-618`):
  `const firstVisit = campaignCompleted.length === 0;` Стартовая вкладка —
  `campaign` при `firstVisit`, иначе `solo`; выбор R1 и бейдж
  «Рекомендуется для старта» не зависят от бонусного прогресса.
* Поведение (подтверждено `scripts/smoke-a11y.mjs` на `release/rvb-desktop.exe`):
  * чистый профиль → `firstVisit=true`, вкладка «Кампания», рекомендация R1;
  * профиль только с бонусом `bonus-identity` → `firstVisit=true`, «Кампания → R1»;
  * возвращающийся игрок (есть базовая миссия) → `firstVisit=false`, вкладка
    «Соло-матч» — прежнее поведение сохранено.
* Документация:
  * `README.md` — 23 утилиты: 13 Red + 10 Blue (8 базовых в кампании + 2
    бонусные `sessions`/`revoke` в модуле «Личность»); в R6 — 13 Red, в B6 — 8
    базовых Blue;
  * `docs/CAMPAIGN.md` — те же формулировки в описании веток и миссий;
  * `docs/GAME-OVERVIEW.md` §6.3 — заголовок «Blue Team — 10 утилит (8 базовых
    в R1–B6 + 2 бонусных …)»;
  * исторические `ENTRY-AUDIT*`/`STAGE-*` не переписывались (это снимки
    прошлых этапов).

## 0.1.2 — accessibility-минимум

* `src/lib/useFocusTrap.ts` — общий хук: `Tab`/`Shift+Tab` циклически остаются
  внутри контейнера, `Escape` не поглощается (семантика закрытия остаётся у
  компонента), начальный фокус на контейнере или `initialFocusRef`, возврат
  фокуса на открывший элемент либо `fallbackFocus` (в т.ч. при закрытии из
  фона/скрытого textarea).
* Применён ко всем диалогам (`role="dialog"`, `aria-modal="true"`):
  * `LobbyModal.tsx:633` — ловушка, возврат на кнопку HUD «Меню» (`[data-lobby-trigger]`);
  * `PreparationOverlay.tsx:89` — ловушка; «Пропустить подготовку» достижима
    с клавиатуры (раньше каждый `Tab` перехватывался и таймер возвращал фокус
    на корень); `Enter` на Skip запускает матч, фокус уходит в терминал;
  * `ResultOverlay.tsx:43` + `PostMortem.tsx` — общий trap-root: в Result
    фокус на «Разбор полётов», в Post-Mortem — на заголовке панели; `Tab`
    циклится; «К итогам»/Esc возвращают фокус на кнопку «Разбор полётов»;
  * `CommandBuilder.tsx:254` — ловушка и возврат фокуса на карточку утилиты.
* `aria-live`:
  * убрана с прокручиваемой ленты SIEM (`SiemLogsWindow.tsx`);
  * лента — `role="region"`, `tabIndex=0`, доступна с клавиатуры;
  * для критических алертов — отдельный скрытый регион
    `role="alert" aria-live="assertive" aria-atomic="true"` (`data-siem-critical-live`);
  * `aria-live` остался только у важных статусов: офлайн-баннер связи
    (`App.tsx:30`), предупреждение о недоступности снимка матча
    (`App.tsx:212`), статусные сообщения lobby/загрузки.
* Keyboard-visible controls: 11 правил `:focus-visible` в `src/index.css`
  (глобальная обводка, кнопки, вкладки, карточки, поля, узлы графа).
* SIEM: кнопка «Пауза/Продолжить» с `aria-pressed`, подсказкой и подписью;
  клавиша `P` при фокусе на ленте (вне xterm/полей) ставит и снимает паузу;
  автопауза при наведении/фокусе внутри журнала сохранена.
* Проверка: `reports/h0/smoke-a11y-release.log` — **24/24** на финальном
  `release/rvb-desktop.exe`, 0 исключений страницы. Проверены: Tab/Shift+Tab в
  lobby и preparation, возврат фокуса после Esc и X, достижимость Skip, уход
  фокуса в терминал, отсутствие `aria-live` на ленте SIEM, выделенный
  assertive-регион, `P` ↔ `aria-pressed` ↔ состояние автопрокрутки.

## 0.1.3 — автоматизация релиза

* `scripts/verify-release.mjs` (`npm run release:verify`) — единая проверка
  релиза: согласованность версии `0.1.4` в `package.json`/`Cargo.toml`/
  `tauri.conf.json`; наличие `release/rvb-desktop.exe`,
  `release/RVB-Console_0.1.4_x64-setup.exe`, `SHA256SUMS.txt`, `README.txt`;
  сверка SHA-256 и размеров с `SHA256SUMS.txt` и с задокументированными в
  `release/README.txt`; проверка, что installer — PE/NSIS; smoke portable
  (lobby → «Кампания → R1» → Соло Red → старт → `nmap` принят и выполнен);
  `scripts/smoke-network.mjs` на portable; тихая установка NSIS
  (`/S /D=…`); сверка SHA установленной копии с portable; smoke и
  `smoke-network` на установленной копии; снимки `release-portable-*`,
  `release-installed-*`; отчёт `reports/h0/release-verify.json`.
  * Безопасность установки: существовавшая ранее установка 0.1.0 в
    `%LOCALAPPDATA%\RvB Console` не затрагивается; установка идёт во
    временный каталог; реестровые ключи `HKCU\…\Uninstall\RvB Console` и
    `HKCU\Software\rvb\RvB Console`, а также новые ярлыки снимаются/возвращаются
    в исходное состояние; uninstaller не запускается (он удаляет данные
    приложения).
* `scripts/verify-build-repro.ps1` (`npm run release:repro`) — две сборки
  `npx tauri build` с фиксированным `SOURCE_DATE_EPOCH=1767225600`, удалением
  `dist` между прогонами, сравнением хешей `dist/`, portable exe и installer;
  отчёт `reports/h0/repro-build.json`. Детерминированность exe обеспечивает
  линкерный флаг `/Brepro` в `.cargo/config.toml` (без него MSVC link.exe
  впечатывал в PE-заголовок и debug-каталог wall-clock время: два прогона
  расходились ровно в 24 байтах). Установщик NSIS не байт-воспроизводим:
  makensis 3.13 не поддерживает SOURCE_DATE_EPOCH (переменная влияет только
  на сборку самого NSIS), поэтому его байты и размер меняются от прогона к
  прогону; это фиксируется в отчёте, а не замалчивается.
* `docs/RELEASE-CHECKLIST.md` — чек-лист «перед релизом»: версия, сборка,
  staging, SHA, smoke portable/установленной копии, сетевой smoke, реальное
  окно/скриншоты, бэкап, журнал.
* Артефакты `release/` обновлены на 0.1.4:
  * `rvb-desktop.exe` — 6 478 336 байт, SHA-256
    `F6ECD7281C3F72033F0F371609B88550AC2CDED4E9E31378A8C76FEB726554D0`
    (байт-в-байт совпадает между двумя прогонами `release:repro`);
  * `RVB-Console_0.1.4_x64-setup.exe` — 3 998 789 байт, SHA-256
    `63AE781B8537C6473B1418DC12B1BEF0EE8B660211920EEEA0AE6B1FAB8D4E90`
    (установщик из второго прогона repro; SHA зафиксирован для этого файла;
    остальные пересборки NSIS дают другие байты/размер при том же exe внутри).
* Старые артефакты 0.1.0 из `release/` убраны (остались в baseline-бэкапе).

## 0.1.4 — реальное окно, Хардкор, масштабы, галерея

`scripts/verify-hardcore.mjs` (`npm run verify:hardcore`) — воспроизводимый
CDP-прогон настоящего `rvb-desktop.exe`: включает Хардкор в lobby, начинает
соло-матч Red vs AI Intern, пропускает подготовку, вводит детерминированную
победную цепочку Red AI в реальный терминал, дожидается каждой задачи,
открывает Result, проверяет фокус-ловушку и переходит в Post-Mortem. Каждый
прогон сохраняет JSON-отчёт и 4 скриншота.

Факты прогонов на 100% (1707×960, `reports/h0/verify-hardcore.json`):
Result — «ПОБЕДА RED TEAM», причина `main_objective_completed`, оценка S
(93), время 05:15, пик шума 30/100; плашка «ПРОЙДЕНО В РЕЖИМЕ ХАРДКОР (БЕЗ
КОНСТРУКТОРА И ПОДСКАЗОК)» в Result и Post-Mortem; Post-Mortem содержит
сводку, ключевые моменты и урок; фокус входит в оба диалога и Tab циклится;
горизонтального переполнения нет (`scrollW == innerWidth`).

### Матрица проверок

| Окно (CSS px) | UI-масштаб | Хардкор→Result→Post-Mortem | Отчёт | Скриншоты |
|---|---|---|---|---|
| 1707×960 | 100% | PASS, 22/22 | `reports/h0/verify-hardcore.json` | `hardcore-01…04-*.png` |
| 1707×960 | 115% | PASS, 22/22 | `reports/h0/verify-hardcore-115.json` | `hardcore-115-01…04-*.png` |
| 1707×960 | 130% | PASS, 22/22 | `reports/h0/verify-hardcore-130.json` | `hardcore-130-01…04-*.png` |
| 1366×768 | 100% | PASS, 22/22 | `reports/h0/verify-hardcore-1366x768.json` | `hardcore-1366x768-01…04-*.png` |
| 1180×720 | 100% | PASS, 22/22 | `reports/h0/verify-hardcore-1180x720.json` | `hardcore-1180x720-01…04-*.png` |
| 1366×768 | 115% | PASS, 23/23 | `reports/h0/verify-hardcore-1366x768-115.json` | `hardcore-1366x768-115-01…04-*.png` |
| 1366×768 | 130% | PASS, 23/23 | `reports/h0/verify-hardcore-1366x768-130.json` | `hardcore-1366x768-130-01…04-*.png` |
| 1180×720 | 115% | PASS, 23/23 | `reports/h0/verify-hardcore-1180x720-115.json` | `hardcore-1180x720-115-01…04-*.png` |
| 1180×720 | 130% | PASS, 23/23 | `reports/h0/verify-hardcore-1180x720-130.json` | `hardcore-1180x720-130-01…04-*.png` |

В комбинированных прогонах «малое окно × масштаб» добавлена 23-я проверка
«UI scale применён через штатный контрол lobby» (у первых шести строк её нет,
поэтому 22/22). Во всех прогонах: 0 исключений страницы, 0 FAIL; UI-масштаб выставляется
штатной кнопкой lobby, окно меняет размер через двухшаговый
`Browser.setWindowBounds` (сначала `windowState: normal`, затем
`left/top/width/height` — одним вызовом WebView2 размер игнорирует), факт
изменения подтверждён `innerWidth/innerHeight` в отчёте.

Галерея: [GALLERY.md](GALLERY.md). Снимки lobby/матча —
`scripts/capture-gallery.mjs` (`reports/h0/gallery-capture.log`, 4/4).

## Релиз: результаты проверок

### `npm run release:verify` — PASS, 39/39

Отчёт: `reports/h0/release-verify.json`, журнал: `reports/h0/release-verify-run.log`.
Проверены версии 0.1.4 в `package.json` / `Cargo.toml` / `tauri.conf.json`;
SHA-256 и размеры обоих артефактов против `release/SHA256SUMS.txt` и
`release/README.txt`; подпись Nullsoft/NSIS; portable release-версия в
реальном окне (Кампания → R1 → Соло Red → старт → `nmap` принят и выполнен);
двухоконный WebSocket-smoke на portable; тихая установка NSIS в изолированный
`%TEMP%\rvb-install-*`; smoke и сетевой smoke на установленной копии;
удаление тестовой установки; восстановление реестровых ключей
`HKCU\…\Uninstall\RvB Console` и `HKCU\Software\rvb`; удаление тестовых
ярлыков.

* Portable: `rvb-desktop.exe` — 6 478 336 Б, SHA-256
  `F6ECD7281C3F72033F0F371609B88550AC2CDED4E9E31378A8C76FEB726554D0`.
* Установщик: `RVB-Console_0.1.4_x64-setup.exe` — 3 998 789 Б, SHA-256
  `63AE781B8537C6473B1418DC12B1BEF0EE8B660211920EEEA0AE6B1FAB8D4E90`.
* Установленная копия: `rvb-desktop.exe` — SHA-256
  `68520FA87151CC3C2BA2FCBC7CC9B0F9BECA7A5AF4E34434C0DE179A910831DB`.
  Это тот же билд: Tauri при упаковке в NSIS переписывает 3-байтный маркер
  `__TAURI_BUNDLE_TYPE_VAR_UNK` → `__TAURI_BUNDLE_TYPE_VAR_NSS` (проверка
  `verify-release.mjs` сравнивает файлы после нормализации маркера и пишет
  `bundleMarkerOnly: true`). Первый прогон полного `release:verify` упал
  38/39 именно на побайтовом сравнении; проверка исправлена, повторный
  прогон — 39/39.
* Скриншоты: `release-portable-01-lobby.png`, `release-portable-02-match.png`,
  `release-installed-01-lobby.png`, `release-installed-02-match.png`.

### `npm run release:repro` — dist + exe детерминированы

Отчёт: `reports/h0/repro-build.json`, журнал: `reports/h0/repro-run.log`,
логи сборок: `reports/h0/repro-build-run{1,2,3}.log`.

* `dist/` (Vite): SHA-256 дерева
  `694602127701B271309C17FB93BFC2929EE3E125BB408166E0E5069BAF30F0B7`
  (12 файлов) — совпадает в обоих прогонах.
* `target/release/rvb-desktop.exe`: оба прогона —
  `F6ECD7281C3F72033F0F371609B88550AC2CDED4E9E31378A8C76FEB726554D0`,
  6 478 336 Б — байт-в-байт. Это тот же exe, что в `release/rvb-desktop.exe`
  и внутри `release/RVB-Console_0.1.4_x64-setup.exe`.
* Установщик NSIS: прогон 1 — `6C31F1F3…46F619` (3 998 827 Б), прогон 2 —
  `63AE781B…D4E90` (3 998 789 Б, этот файл лежит в `release/`), третья
  пересборка — `4D62DF48…37067` (3 998 851 Б). **NSIS не байт-воспроизводим**:
  makensis 3.13 впечатывает время сборки в заголовок/uninstaller и не
  использует `SOURCE_DATE_EPOCH` (переменная относится к сборке самого NSIS).
  Поэтому SHA установщика — это контрольная сумма конкретного файла, а не
  инвариант пересборки; детерминированная часть (exe) проверяется отдельно.
* До добавления `/Brepro` в `.cargo/config.toml` exe расходился между
  прогонами на 24 байта (PE COFF TimeDateStamp + debug-каталог): сохранены
  `reports/h0/repro-run-before-brepro.log` и
  `reports/h0/repro-build-before-brepro.json` (exe `8D9217A8…` vs
  `E8ECE25B…`, verdict exe=false). Тулчейн: tauri-cli 2.13.1, Node v24.20.0,
  cargo/rustc 1.100.1, NSIS 3.13.

### Тесты и сборка

* `cargo test --workspace --locked` — exit 0: **46 наборов, 386 passed,
  0 failed, 0 ignored** (`reports/h0/cargo-test.log`). Это единственный
  автоматический unit/integration-набор проекта; отдельного фронтенд-раннера
  (Vitest и т.п.) и скриптов `npm run typecheck` / `npm run test` в
  `package.json` нет — не выдумывать их в чек-листе.
* `npm run build` (`tsc -b` с `noEmit: true` + `vite build`) — exit 0 за
  4,12 с, `dist/` собран (`reports/h0/build.log`). Типы TS проверяются здесь
  же; UI-контракты — только реальными прогонами smoke-a11y / network /
  verify-hardcore / release:verify.
* `node scripts/smoke-a11y.mjs` на `release/rvb-desktop.exe` — PASSED, 24/24
  (`reports/h0/smoke-a11y-release.log`).

## Резервные копии

| Тег | Когда | Содержимое |
|---|---|---|
| `v0.1.0-stage27-baseline` | до начала H0 | Stage 27, 272 файла, SHA архива `E33F467B…18D8A` |
| `v0.1.2-h0-a11y` | не создавался отдельно | отдельный снимок в момент 0.1.2 не делался; firstVisit + документация + accessibility-минимум входят в финальный архив H0 (пустой каталог-заготовка удалён) |
| `v0.1.4-h0-release` | 26.12.2026, после H0 | 365 файлов, ~48,4 МБ; релиз 0.1.4, скрипты проверок, галерея, отчёты H0, финальные доки; SHA-256 архива, размер и проверка чтением — в `../backups/v0.1.4-h0-release/MANIFEST.txt` (хеш не дублируется здесь, чтобы не создавать самоссылку внутри архива) |

Архивы лежат вне проекта: `..\backups\<tag>\RvsB-<tag>.zip` + `MANIFEST.txt`
(размер, число файлов, SHA-256 архива, хеши релизных артефактов, проверка
чтением). `..\backups\LATEST.txt` указывает последний тег.

## Осознанные ограничения и что осталось

1. **Newcomer-тест 5–7 человек** — не проведён; протокол и CSV-шаблон готовы.
   До его проведения критерий H0 «newcomer проходит без подсказок» не
   подтверждён, и H1 не следует считать начатым.
2. Матрица закрывает 9 комбинаций: 100/115/130% на 1707×960, 100% на
   1366×768 и 1180×720, а также 115/130% на обоих малых окнах (4 отдельных
   прогона). Это не декартово произведение всех размеров и масштабов, но
   самые рискованные сочетания «малое окно × крупный UI» проверены.
3. Автоматический smoke не заменяет ручную оценку читаемости на 115/130%;
   скриншоты приложены для визуальной приёмки.
4. Исторические Stage-документы и старые скриншоты не переписывались.
