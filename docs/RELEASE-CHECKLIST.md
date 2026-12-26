# Чек-лист «перед релизом» (RED//BLUE / RvB Console)

Короткий обязательный маршрут от «код готов» до «релиз можно отдавать людям».
Каждый пункт — команда или проверка с ожидаемым результатом. Заполненные
прогоны для **0.1.4**, **0.2.0**, **0.3.0**, **0.4.0** и **0.5.0** — в конце документа
(отчёты — `HORIZON-0.md`, `HORIZON-1.md`, `HORIZON-2.md`, `HORIZON-3.md`,
`HORIZON-4.md`).

## 0. Заморозка и резервная копия

- [ ] Версия поднята одинаково в трёх местах: `package.json`, `src-tauri/tauri.conf.json`, `Cargo.toml` (workspace). Проверяет `release:verify` (шаг «Version consistency»).
- [ ] Рабочее дерево закоммичено или хотя бы зафиксировано диффом; посторонние процессы не пишут в `release/` и логи.
- [ ] Резервная копия **до** релизной сборки:
  `powershell -NoProfile -ExecutionPolicy Bypass -File scripts/backup-release.ps1 -Tag "v<версия>-<этап>" -Note "<что вошло>"`
  Копия ложится в `../backups/<Tag>/RvsB-<Tag>.zip` + `MANIFEST.txt` (список файлов, SHA-256 релизных артефактов; скрипт перечитывает архив и проверяет целостность).
- [ ] Резервная копия **после** релизной сборки и обновления `release/` — тем же скриптом с новым тегом.

## 1. Автотесты перед сборкой

| Команда | Что проверяет | Ожидание |
| --- | --- | --- |
| `cargo test --workspace --locked` | Единственный автоматический unit/integration-набор проекта: Rust-ядро, live-сценарии, сеть (46 наборов, 386 тестов в H0) | все зелёные |
| `npm run build` | Типы TS (`tsc -b`, `noEmit`) + Vite-бандл; отдельного `typecheck`/`test`-скрипта и фронтенд-раннера (Vitest и т.п.) в проекте нет — UI проверяется реальными прогонами ниже | exit 0, `dist/` собран |
| `node scripts/smoke-a11y.mjs` | Реальное окно: fresh/bonus/returning лобби, `firstVisit`, фокус-ловушка и возврат фокуса, aria-live, focus-visible, пауза SIEM с клавиатуры | `PASSED` (все строки `ok`) |
| `node scripts/smoke-network.mjs` | Два реальных окна: HOST/JOIN, синхронизация, отключение, room_closed | exit 0 |
| `node scripts/verify-hardcore.mjs --label=hardcore` | Полный Хардкор (Solo Red, Стажёр) до Result и Post-Mortem в реальном окне | `hardcore=true`, победа, 3 момента + 1 урок |
| `npm run verify:h1` | «Дебютная смена» R1 и B1 на реальном exe: шаги 1–5, F1-устав/глоссарий/«?», first-contact, воронка, экспорт JSON/CSV | `PASSED 141/141`, 0 исключений |
| `npm run verify:h1:skip` | «Пропустить смену» скрывает полосу сразу и после reload (`rvb.debut.v1`) | PASS 9/9 |
| `npm run verify:h1:hardcore` | В Хардкоре нет смены/чек-листа/наставника/first-contact; F1 работает | PASS 11/11 |
| `npm run verify:h2` | Полигон-тренажёр: 5 упражнений на реальном движке (E1–E5), намеренный провал E4 и повтор, HUD/разбор, журнал, экспорт JSON/CSV, очистка | `PASSED 83/83`, 0 исключений |
| `npm run test:course` | H3: unit-тесты маршрута 12 миссий, рекордов, идемпотентности журнала, ссылок на упражнение, экспорта курса (esbuild + Node, без нового раннера) | `PASSED 39/39` |
| `npm run verify:h3` | H3: маршрут и рекорды в лобби, «Следующий шаг курса» после победы/поражения, Post-Mortem 2.0 (сравнение, дельты, рекорд, ссылки), повтор R1, честное соло Solo-Red | `PASSED 77/77`, 0 исключений |
| `npm run test:h4` | H4: unit-тесты replay (сортировка событий, заголовок матча, раунд-трип, валидация, лимит 5000) и обмена схемами (JSON/компактный код, отказы, лимиты размера) | `PASSED 60/60` |
| `npm run verify:h4` | H4: карта в соло, обмен схемами в Полигоне, хост+клиент в двух окнах (quiet-thursday/Периметр/seed 5), наследование параметров, Blue-команда через хост, Post-Mortem → Replay (экспорт/импорт/просмотр), реванш в той же комнате | `PASSED 71/71`, 0 исключений |

Матрица окон и масштабов (реальные окна, `target/debug/rvb-desktop.exe`):

| Прогон | Команда | Ожидание |
| --- | --- | --- |
| 100% (базовый) | `node scripts/verify-hardcore.mjs --label=hardcore` | PASS |
| 115% | `node scripts/verify-hardcore.mjs --ui-scale=115 --label=hardcore-115` | PASS, `--rvb-ui-scale=115` |
| 130% | `node scripts/verify-hardcore.mjs --ui-scale=130 --label=hardcore-130` | PASS, `--rvb-ui-scale=130` |
| 1366×768 | `node scripts/verify-hardcore.mjs --width=1366 --height=768 --label=hardcore-1366x768` | PASS, нет горизонтального переполнения |
| 1180×720 | `node scripts/verify-hardcore.mjs --width=1180 --height=720 --label=hardcore-1180x720` | PASS (минимальный размер окна), нет переполнения |
| 1366×768 × 115% | `node scripts/verify-hardcore.mjs --width=1366 --height=768 --ui-scale=115 --label=hardcore-1366x768-115` | PASS, 23/23 |
| 1366×768 × 130% | `node scripts/verify-hardcore.mjs --width=1366 --height=768 --ui-scale=130 --label=hardcore-1366x768-130` | PASS, 23/23 |
| 1180×720 × 115% | `node scripts/verify-hardcore.mjs --width=1180 --height=720 --ui-scale=115 --label=hardcore-1180x720-115` | PASS, 23/23 |
| 1180×720 × 130% | `node scripts/verify-hardcore.mjs --width=1180 --height=720 --ui-scale=130 --label=hardcore-1180x720-130` | PASS, 23/23 |

> Окно игры по умолчанию полноэкранное; размеры 1366×768 и 1180×720 задаются
> через `--width/--height` (CDP `Browser.setWindowBounds` + `Emulation.setDeviceMetricsOverride`
> в `scripts/verify-hardcore.mjs`), поэтому проверяется именно вёрстка при
> указанном вьюпорте, а не только физический монитор.

## 2. Релизная сборка

```powershell
npx tauri build
```

- [ ] Сборка зелёная; в `target/release/` лежат `rvb-desktop.exe` и `RVB-Console_<версия>_x64-setup.exe` (NSIS).
- [ ] Размеры и SHA-256 зафиксированы (см. `reports/h0/release-verify.json`).
- [ ] Воспроизводимость: `npm run release:repro` (две сборки подряд, см. `reports/h0/repro-build.json`). Ожидание: `dist` и `rvb-desktop.exe` байт-в-байт (детерминированность exe обеспечивает `-C link-arg=/Brepro` в `.cargo/config.toml`); установщик NSIS не байт-воспроизводим — makensis впечатывает время сборки, — поэтому его SHA фиксируется для приложенного файла, а exe внутри обязан совпадать. Если exe перестал быть детерминированным — разобраться до релиза.

## 3. Подготовка `release/`

- [ ] Скопировать свежие `rvb-desktop.exe` и установщик в `release/`.
- [ ] Удалить старые артефакты прошлой версии из `release/` (в папке должны остаться только файлы текущей версии).
- [ ] `release/SHA256SUMS.txt`: строки `<SHA-256>  <имя файла>` для portable exe и установщика.
- [ ] `release/README.txt`: версия, состав поставки, установка/тихая установка/удаление, ограничения (без подписи), **фактические SHA-256 и размеры** обоих артефактов.
- [ ] Строки в `README.txt` и `SHA256SUMS.txt` совпадают с реальными файлами (проверяет `release:verify`).

## 4. Проверка релиза на настоящих артефактах

```powershell
npm run release:verify
```

Скрипт `scripts/verify-release.mjs`:

1. сверяет версии и наличие файлов;
2. пересчитывает SHA-256 и сверяет с `SHA256SUMS.txt` и `README.txt`, проверяет размеры и отсутствие устаревших строк;
3. проверяет, что установщик — PE-файл с подписью Nullsoft/NSIS;
4. запускает **portable** `release/rvb-desktop.exe` в изолированном профиле: лобби (Кампания → R1, `data-lobby-first-visit`), Соло → Стажёр → старт → пропуск подготовки → первая команда `nmap` выполнена успешно; скриншоты `docs/screenshots/release-portable-*.png`;
5. запускает `scripts/smoke-network.mjs --exe=release/rvb-desktop.exe` (два окна, WebSocket);
6. тихо устанавливает `RVB-Console_<версия>_x64-setup.exe` в изолированный `%TEMP%\rvb-install-*` (`/S /D=<dir>`), находит установленный exe, сверяет его SHA-256 с portable, повторяет real-window smoke и двухоконный сетевой smoke; удаляет установочную папку после прогона;
7. пишет `reports/h0/release-verify.json`; exit code 0 только если все проверки `ok`. Для прогона 0.2.0 этот файл скопирован в `reports/h1/release-verify.json`, а H0-отчёт (0.1.4) восстановлен из бэкапа `v0.1.4-h0-release`; новые релизные скриншоты сохранены как `docs/screenshots/h1-release-*.png`, старые `release-portable-*`/`release-installed-*` — снимки 0.1.4.

Флаги: `--no-network` (без двухоконного smoke), `--skip-install` (без установки), `--no-shots` (не перезаписывать скриншоты).
Требования: Windows x64, Node ≥ 22, права на запись временного ключа WebView2 в HKLM (используется тот же механизм, что и в `scripts/lib/rvb-cdp.mjs`; без него релизный exe не отдаёт CDP).

## 5. Документация и галерея

- [ ] `docs/GALLERY.md` — актуальная галерея скриншотов из `docs/screenshots/` (лобби, соло, Полигон, матч, Хардкор, Result, Post-Mortem, 115/130%, 1366×768, 1180×720, релизный smoke).
- [ ] `docs/HORIZON-0.md` — что сделано по 0.1.1–0.1.4, какие проверки и где их отчёты, что не подтверждено людьми.
- [ ] `docs/USABILITY-PROTOCOL.md` — протокол новичкового теста (5–7 человек) и метрики; результаты реальных людей честно помечаются как не проведённые, если тест ещё не проводился.
- [ ] `README.md` — версия, ссылка на релизные артефакты и чек-лист; факты о Blue (базовые 8 + 2 бонусных) не противоречат игре.

## 6. Что релиз НЕ доказывает

- Подпись кода отсутствует: SmartScreen покажет «Неизвестный издатель» (описано в `release/README.txt`).
- Автотесты в реальном окне идут на реальном WebView2 и реальном мониторе; они не заменяют проверку на другом железе/DPI.
- Новизна для человека (понятность входа, время до первой команды, «команда выполнена» vs «цель достигнута») подтверждается только людьми по `docs/USABILITY-PROTOCOL.md`; до проведения теста это **не подтверждено**.

---

## Журнал прогона 0.5.0 (2026-12-26)

Сырые отчёты — в `reports/h4/`. Артефакты: portable
`99AA1020B6C5DB38D2DAAFF18A37E925C5B976414EAA5A781A553EE8CC95FD5E`
(6 645 248 Б), установщик `RVB-Console_0.5.0_x64-setup.exe`
`57EB8907AA1F8A890FDA0CB91511969D035FDCE81C7259C22ED700FC756DA2DE`
(4 041 728 Б). Детали — в `docs/HORIZON-4.md`.

| Проверка | Результат | Отчёт |
| --- | --- | --- |
| `npm run build` (tsc -b + Vite) | PASS, exit 0 | `reports/h4/build-check.log` |
| `cargo test --workspace --locked` | PASS: 48 наборов, 399 passed / 0 failed / 0 ignored (+8 новых H4-тестов: 3 `h4_maps_tests` в rvb-core, 2 `h4_maps` в rvb-live, 1 `rematch_reuses_room_parameters…` в rvb-net, 2 session-теста `host_blueprint_and_map_are_inherited_by_the_client` и `host_rematch_is_rejected_outside_a_running_room`) | `reports/h4/cargo-test.log` |
| debug-сборка `npx tauri build --debug --no-bundle` | PASS; `target/debug/rvb-desktop.exe` | `reports/h4/debug-build.log` |
| `verify:h4` на debug-exe (label=h4-debug) | PASS, 71/71, 0 исключений | `reports/h4/verify-horizon4-run.log` (отчёт позже перезаписан release-прогоном) |
| `verify:h4` на release-exe 0.5.0 (label=h4-release) | PASS, 71/71, 0 исключений | `reports/h4/verify-horizon4.json`, `release-h4.log` |
| `npm run test:h4` | PASS, 60/60 | `reports/h4/h4-unit.json`, `h4-unit.log` |
| `npm run test:course` (регрессия H3) | PASS, 39/39 | `reports/h4/course-regression.log` |
| release-сборка `npx tauri build` | PASS; exe 6 645 248 Б, NSIS 4 041 728 Б | `reports/h4/release-build.log` |
| `release:verify` (portable + NSIS + установленная копия + сеть) | PASS, 39/39, регистр восстановлен | `reports/h4/release-verify.json`, `release-verify-0.5.0.log` |
| регрессия H1 на release-exe 0.5.0 | PASS, 141/141, 0 исключений | `reports/h4/h1-regression.json`, `h1-regression.log` |
| регрессия H2 на release-exe 0.5.0 | PASS, 83/83, 0 исключений | `reports/h4/h2-regression.json`, `h2-regression.log` |
| регрессия H3 на release-exe 0.5.0 | PASS, 77/77, 0 исключений | `reports/h4/h3-regression.json`, `h3-regression.log` |
| smoke-a11y (release exe) | PASSED, 24/24 | `reports/h4/a11y-regression.log` |
| `verify-hardcore` на release-exe (label=h4-hardcore-regression) | PASS, 21/21; в скрипт добавлен повтор ввода команды при потере фокуса xterm (первый прогон упал на шаге 2 без job; продукт не менялся) | `reports/h4/verify-h4-hardcore-regression.json`, `hardcore-regression.log` |
| `verify-build-repro.ps1` для 0.5.0 | **не проводился** (механизм `/Brepro` и профиль те же; см. отчёты 0.1.4/0.2.0) | `reports/h0/repro-build.json`, `reports/h1/repro-build.json` |
| живой критерий H4 (каждая карта — новая ось решений; понятно без нового руководства) | **не проводился** (нужны люди) | `docs/HORIZON-4.md` §9, `docs/USABILITY-PROTOCOL.md` |
| живой критерий H3 (доля проходящих ≥3 миссий, «понял, что улучшать», честность Solo-Red) | **не проводился** (нужны люди) | `docs/HORIZON-3.md` §8 |
| живой замер H2 (5–7 новичков; 5 упражнений, 5 терминов, ≈3 мин, ≥70%) | **не проводился** (нужны люди) | `docs/HORIZON-2.md` §7 |
| newcomer-тест H0/H1 (5–7 человек) | **не проводился** (нужны люди) | `docs/USABILITY-PROTOCOL.md` |

Скриптовый (не живой) результат H4 на release-exe: соло — карта
«Сегментация с ловушками», архетип «Старый бэкап», seed 9, старт и
подготовка; «Полигон» — экспорт JSON и компактного кода, импорт кода и
файла, отказ чужому коду; PvP — хост Red (quiet-thursday, Периметр, seed 5)
и клиент Blue в двух окнах, у клиента 7 узлов и унаследованный заголовок
«ТИХИЙ ЧЕТВЕРГ // Северный порт · Периметр», Blue-команда DROP доходит до
хоста и исполняется; Red-цепочка из 14 команд завершает матч за 284.1 с;
Post-Mortem → Replay показывает 41 видимое событие (скрытых Blue-событий
нет), экспортирует файл 11 796 байт и импортирует его; хост жмёт «Повторить
матч» — оба окна получают `local-…-01-rematch-1` в той же комнате с тем же
кодом/адресом/картой, клиент без переподключения снова исполняет Blue-команду.
Это проверка механики, не человеческий критерий. Отчёты H0–H3 восстановлены
под свои версии, см. `reports/h0`, `h1`, `h2`, `h3`.

---

## Журнал прогона 0.4.0 (2026-12-26)

Сырые отчёты — в `reports/h3/`. Артефакты: portable `F9D09B95…75B1`
(6 511 616 Б), установщик `RVB-Console_0.4.0_x64-setup.exe` `639C0BAF…1BCE`
(4 025 962 Б). Детали — в `docs/HORIZON-3.md`.

| Проверка | Результат | Отчёт |
| --- | --- | --- |
| `npm run build` (tsc -b + Vite) | PASS, exit 0 | `reports/h3/build.log` |
| `cargo test --workspace --locked` | PASS: 47 наборов, 391 passed / 0 failed / 0 ignored | `reports/h3/cargo-test.log` |
| `npm run test:course` | PASSED 39/39 (unit-тесты маршрута/рекордов/журнала) | `reports/h3/course-unit.json` |
| debug-сборка `npx tauri build --debug --no-bundle` | PASS; `target/debug/rvb-desktop.exe` 23 649 792 Б | `reports/h3/debug-build.log` |
| `verify:h3` на debug-exe (label=h3-debug) | PASS, 77/77, 0 исключений | `reports/h3/verify-horizon3-run.log` (отчёт позже перезаписан release-прогоном) |
| `verify:h3` на release-exe 0.4.0 (label=h3-release) | PASS, 77/77, 0 исключений | `reports/h3/verify-horizon3.json`, `release-after.log` |
| release-сборка `npx tauri build` | PASS; exe 6 511 616 Б, NSIS 4 025 962 Б | `reports/h3/release-build.log` |
| `release:verify` (portable + NSIS + установленная копия + сеть) | PASS, 39/39, регистр восстановлен | `reports/h3/release-verify.json`, `release-verify-0.4.0.log` |
| регрессия H1 на release-exe 0.4.0 | PASS, 141/141, 0 исключений | `reports/h3/h1-regression.json`, `h1-regression.log` |
| регрессия H2 на release-exe 0.4.0 | PASS, 83/83, 0 исключений | `reports/h3/h2-regression.json`, `h2-regression.log` |
| smoke-a11y (release exe) | PASSED, 24/24 | `reports/h3/a11y-regression.log` |
| `verify-hardcore` на release-exe (label=h3-hardcore-regression) | PASS, 21/21 | `reports/h3/verify-h3-hardcore-regression.json`, `hardcore-regression.log` |
| `verify-build-repro.ps1` для 0.4.0 | **не проводился** (механизм `/Brepro` и профиль те же; см. отчёты 0.1.4/0.2.0) | `reports/h0/repro-build.json`, `reports/h1/repro-build.json` |
| живой замер H2 (5–7 новичков; 5 упражнений, 5 терминов, ≈3 мин, ≥70%) | **не проводился** (нужны люди) | `docs/HORIZON-2.md` §7 |
| живой критерий H3 (доля проходящих ≥3 миссий, «понял, что улучшать», честность Solo-Red) | **не проводился** (нужны люди) | `docs/HORIZON-3.md` §8, `docs/USABILITY-PROTOCOL.md` |
| newcomer-тест H0/H1 (5–7 человек) | **не проводился** (нужны люди) | `docs/USABILITY-PROTOCOL.md` |

Скриптовый (не живой) результат H3: R1 победа (A, 89/100, 25.0 с, шум 40) →
«Следующий шаг курса → B1» → B1 победа (S, 100/100, 5.3 с, шум «—») →
ссылка на упражнение из Post-Mortem → повтор R1 (A, 89/100, 25.0 с, дельты
0/0.0 с/0, рекорд не обновлён) → Solo Red с «Честным соло» (Standard-туман).
Это проверка механики, не человеческий критерий. В `reports/h3/`
также сохранены `verify-horizon3-error.log` (история отладки) и
`h1-regression-error.log` (отладочный лог стенда H1; в H1-отчёте он есть).
Отчёты H0/H1/H2 восстановлены под свои версии, см. `reports/h0`, `h1`, `h2`.

---

## Журнал прогона 0.3.0 (2026-12-26)

Сырые отчёты — в `reports/h2/`. Артефакты: portable `4BC8AD37…92C1`
(6 503 936 Б), установщик `RVB-Console_0.3.0_x64-setup.exe` `F441F27D…6476`
(4 019 859 Б). Детали — в `docs/HORIZON-2.md`.

| Проверка | Результат | Отчёт |
| --- | --- | --- |
| `npm run build` (tsc -b + Vite) | PASS, exit 0 (83 модуля) | `reports/h2/build.log` |
| `cargo test --workspace --locked` | PASS: 46 наборов, 387 passed / 0 failed / 0 ignored (+ тест `injects`/совместимости) | `reports/h2/cargo-test.log` |
| debug-сборка `npx tauri build --debug --no-bundle` | PASS; `target/debug/rvb-desktop.exe` 23 623 168 Б | `reports/h2/debug-build.log` |
| `verify:h2` на debug-exe (label=h2) | PASS, 83/83, 0 исключений | `reports/h2/verify-horizon2-run.log` (отчёт позже перезаписан release-прогоном) |
| `verify:h2` на release-exe 0.3.0 (label=h2-release) | PASS, 83/83, 0 исключений | `reports/h2/verify-horizon2.json`, `release-h2.log` |
| release-сборка `npx tauri build` | PASS; exe 6 503 936 Б, NSIS 4 019 859 Б | `reports/h2/release-build.log` |
| `release:verify` (portable + NSIS + установленная копия + сеть) | PASS, 39/39, регистр восстановлен | `reports/h2/release-verify.json`, `release-verify-0.3.0.log` |
| smoke-a11y (release exe) | PASSED, 24/24 | `reports/h2/smoke-a11y-release.log` |
| `verify-build-repro.ps1` для 0.3.0 | **не проводился** (механизм `/Brepro` и профиль те же; см. отчёты 0.1.4/0.2.0) | `reports/h0/repro-build.json`, `reports/h1/repro-build.json` |
| живой замер H2 (5–7 новичков после R1–B1; 5 упражнений, 5 терминов, ≈3 мин, ≥70%) | **не проводился** (нужны люди) | `docs/HORIZON-2.md` §7 |
| newcomer-тест H0/H1 (5–7 человек) | **не проводился** (нужны люди) | `docs/USABILITY-PROTOCOL.md` |

Скриптовый (не живой) результат тренажёра: 6 попыток, 5 успехов, 1 намеренный
провал E4 с повтором, completion 83%, среднее 30.5 с, медиана 30.1 с,
5/5 терминов; это проверка механики на release-exe, а не доказательство
человеческого критерия.

---

## Журнал прогона 0.2.0 (2026-12-26)

Сырые отчёты — в `reports/h1/`. Артефакты: portable `2E2D9742…F59C`
(6 490 112 Б), установщик `RVB-Console_0.2.0_x64-setup.exe` `7AD7AB62…DF55`
(4 010 912 Б).

| Проверка | Результат | Отчёт |
| --- | --- | --- |
| `npm run build` (tsc -b + Vite) | PASS, exit 0 | `reports/h1/h1-build.log`, `build.log` |
| `cargo test --workspace --locked` | PASS: 46 наборов, 386 passed / 0 failed / 0 ignored | `reports/h1/cargo-test.log` |
| verify-horizon1 baseline 0.1.4 (R1) | PASS, 13/13 | `reports/h1/baseline-0.1.4.json`, `baseline-run.log` |
| `verify:h1` (R1 + B1, release exe 0.2.0) | PASS, 141/141, 0 исключений | `reports/h1/verify-horizon1.json`, `release-after.log` |
| `verify:h1:skip` (release exe) | PASS, 9/9 | `reports/h1/smoke-h1-skip.json`, `.log` |
| `verify:h1:hardcore` (release exe) | PASS, 11/11 | `reports/h1/smoke-h1-hardcore.json`, `.log` |
| verify-hardcore регрессия (release exe, label=h1-hardcore-regression) | PASS, 21/21 | `reports/h1/verify-h1-hardcore-regression.json`, `hardcore-regression.log` |
| smoke-a11y (release exe) | PASSED, 24/24 | `reports/h1/smoke-a11y-release.log` |
| `release:verify` (portable + NSIS + установленная копия + сеть) | PASS, 39/39 | `reports/h1/release-verify.json`, `release-verify-0.2.0.log` |
| `verify-build-repro.ps1 -OutDir reports\h1` | dist и exe байт-в-байт; NSIS не детерминирован (2 разных файла, 4 010 913 Б) | `reports/h1/repro-build.json`, `repro-run.log` |
| newcomer-тест 5–7 человек | **не проводился** (нужны люди) | `docs/USABILITY-PROTOCOL.md`, `docs/HORIZON-1.md` |

## Журнал прогона 0.1.4 (2026-12-26)

Заполняется после выполнения; сырые отчёты — в `reports/h0/`.

| Проверка | Результат | Отчёт |
| --- | --- | --- |
| `npm run build` (tsc -b + Vite) | PASS, exit 0, 4.12 s | `reports/h0/build.log` |
| `cargo test --workspace` | PASS, exit 0: 46 наборов, 386 passed / 0 failed / 0 ignored | `reports/h0/cargo-test.log` |
| smoke-a11y (release exe) | PASSED, 24/24 | `reports/h0/smoke-a11y-release.log` |
| verify-hardcore 100% | PASS, 22/22 | `reports/h0/verify-hardcore.json` |
| verify-hardcore 115% | PASS, 22/22 | `reports/h0/verify-hardcore-115.json` |
| verify-hardcore 130% | PASS, 22/22 | `reports/h0/verify-hardcore-130.json` |
| реальное окно 1366×768 | PASS, 22/22 | `reports/h0/verify-hardcore-1366x768.json` |
| реальное окно 1180×720 | PASS, 22/22 | `reports/h0/verify-hardcore-1180x720.json` |
| 1366×768 × 115% / 130% | PASS, 23/23 каждый | `reports/h0/verify-hardcore-1366x768-115.json`, `…-130.json` |
| 1180×720 × 115% / 130% | PASS, 23/23 каждый | `reports/h0/verify-hardcore-1180x720-115.json`, `…-130.json` |
| release:repro | dist и exe идентичны; NSIS не байт-воспроизводим (3 разных размера за 3 пересборки) | `reports/h0/repro-build.json`, `repro-run.log` |
| release:verify (portable + installer + network) | PASS, 39/39 (первый прогон 38/39: сравнение exe без учёта 3-байтного Tauri-маркера; проверка исправлена) | `reports/h0/release-verify.json`, `release-verify-run.log` |
| newcomer-тест 5–7 человек | **не проводился** (нужны люди) | `docs/USABILITY-PROTOCOL.md` |
