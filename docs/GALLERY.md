# Галерея скриншотов RvsB (версия 0.5.0: Горизонты 0–4)

Статус: актуально на 26.12.2026. **Текущий интерфейс 0.5.0 — в разделе
«Горизонт 4 — Карты, PvP 2.0, replay и обмен схемами» ниже.** Разделы
«Горизонт 3 — Честное соло, курс и Post-Mortem 2.0» (0.4.0), «Горизонт 2 —
Полигон-тренажёр» (0.3.0) и «Горизонт 1 — Дебютная смена» (0.2.0)
сохранены как проверенные свидетельства H3/H2/H1: в 0.5.0 курс, тренажёр и
Дебютная смена не менялись, а в лобби/хосте добавились выбор карты и
архетипа, в PvP — наследование параметров и реванш в той же комнате, в
Post-Mortem — окно Replay, в Полигоне — обмен схемами. Остальные разделы — H0 (0.1.4):
Хардкор, UI-scale и окна 1366×768/1180×720, галерея лобби/десктопа и релиз
0.1.4; они сохранены как проверенные свидетельства H0 и регрессионная база
(в частности, снимки лобби `gallery-01…03` показывают прежний порядок вкладок
0.1.4 — в 0.2.0 на первом входе «Кампания» первой, см. `h1-01`).
Все снимки сделаны из настоящего окна
`rvb-desktop.exe` (Tauri v2 + WebView2, реальный IPC) через CDP, а не из
браузерного мока. Десктопные снимки — окно 1707×960 CSS-пикселей при
`devicePixelRatio = 1.5` (PNG 2561×1440). Снимки 1366×768 и 1180×720 сделаны
после реального изменения размеров окна (проверка `innerWidth/innerHeight` в
соответствующих JSON-отчётах). Снимки 115% и 130% — масштаб интерфейса,
переключённый штатным контролом в lobby (само окно остаётся 1707×960).

Воспроизведение:

```
npm run verify:a11y             # доступность + firstVisit
npm run verify:hardcore         # полный Хардкор 100% (1707×960)
node scripts/verify-hardcore.mjs --width=1366 --height=768 --label=hardcore-1366x768
node scripts/verify-hardcore.mjs --width=1180 --height=720 --label=hardcore-1180x720
node scripts/capture-gallery.mjs # lobby + desktop-матч
npm run verify:h1               # H1: R1 + B1 на release-exe (141 проверка)
npm run verify:h1:skip          # пропуск Дебютной смены + reload
npm run verify:h1:hardcore      # Хардкор: без смены/чек-листа/карточек
npm run verify:h2               # H2: 5 упражнений тренажёра (83 проверки)
node scripts/verify-horizon2.mjs --exe=release/rvb-desktop.exe --label=h2-release
npm run verify:h3               # H3: курс, Post-Mortem 2.0, честное соло (77 проверок)
npm run test:course             # H3: unit-тесты маршрута/рекордов (39 проверок)
node scripts/verify-horizon3.mjs --exe=release/rvb-desktop.exe --label=h3-release
npm run test:h4                 # H4: unit-тесты replay и обмена схемами (60 проверок)
npm run verify:h4               # H4: карты, обмен, PvP, replay, реванш (71 проверка)
node scripts/verify-horizon4.mjs --exe=release/rvb-desktop.exe --label=h4-release
```

## Горизонт 4 — Карты, PvP 2.0, replay и обмен схемами (0.5.0)

Финальный прогон `node scripts/verify-horizon4.mjs --exe=release/rvb-desktop.exe
--label=h4-release` на релизном `rvb-desktop.exe` 0.5.0 — **71/71 проверка**,
0 JS-исключений (отчёт `reports/h4/verify-horizon4.json`, лог
`reports/h4/release-h4.log`). Окно 1707×960, dpr 1.5 (PNG 2561×1440).
Сценарий: свежий профиль → «Соло»: карта «Сегментация с ловушками», архетип
«Старый бэкап», seed 9 → старт матча → «Полигон»: экспорт JSON/кода, импорт
кода, импорт файла, отказ чужому коду → «Хост»: карта «Тихий четверг»,
архетип «Периметр», seed 5 → второе окно-клиент → PvP Red vs Blue → результат
→ Post-Mortem хоста: Replay (лента, экспорт, импорт, битый файл) → реванш в
той же комнате → новая партия у обоих. Живой замер H4 на людях
**не проводился** (см. HORIZON-4.md).

### Карта в соло, обмен схемами, настройка комнаты

| Файл | Что видно |
|---|---|
| [h4-01-solo-map-lobby.png](screenshots/h4-01-solo-map-lobby.png) | Вкладка «Соло» 0.5.0: Red, Specialist, «Честное соло» включено, сводка «тренировка: открытая карта · Blue AI: открытая карта» (оверлей подготовки уже поверх); выбор карты — в раскрытом блоке «Дополнительные параметры смены» (`#solo-blueprint-map`) |
| [h4-02-solo-map-match.png](screenshots/h4-02-solo-map-match.png) | Оверлей подготовки соло-матча: сценарий карты «Сегментация с ловушками» с архетипом «Старый бэкап» (seed 9), Red, стандартный туман |
| [h4-03-sandbox-exchange.png](screenshots/h4-03-sandbox-exchange.png) | «Полигон»: секция «Обмен схемами · JSON или компактный код» — кнопки «Экспорт JSON», «Экспорт кода», «Импорт из файла…», «Импортировать из поля», поле для кода/JSON |
| [h4-04-sandbox-imported.png](screenshots/h4-04-sandbox-imported.png) | После импорта кода: зелёное подтверждение «Схема … импортирована: узлов …, приманок …, инъектов …», черновик заменён |
| [h4-05-sandbox-import-error.png](screenshots/h4-05-sandbox-import-error.png) | Чужой код отклонён: красная ошибка `[data-sandbox-exchange-error]` с причиной; черновик не затёрт |
| [h4-06-host-room-config.png](screenshots/h4-06-host-room-config.png) | Вкладка «Хост»: блок «КАРТА И АРХЕТИП КОМНАТЫ · SCENARIOBLUEPRINT» — карта «Тихий четверг», архетип «Периметр», seed 5, подсказка про lure-portal/8080 и наследование параметров клиентом |
| [h4-07-host-waiting.png](screenshots/h4-07-host-waiting.png) | Экран ожидания лобби: код комнаты, адрес подключения и параметры «карта · архетип · seed» |

### PvP 2.0: два окна, наследование параметров и реванш

| Файл | Что видно |
|---|---|
| [h4-08-pvp-host-connected.png](screenshots/h4-08-pvp-host-connected.png) | Хост (Red) после подключения клиента: оверлей подготовки «ТИХИЙ ЧЕТВЕРГ // Северный порт · Периметр», «СТАНДАРТНЫЙ ТУМАН · ОЦЕНКА ПО УЛИКАМ», таймер 00:19, главная цель `db-internal` |
| [h4-09-pvp-client-connected.png](screenshots/h4-09-pvp-client-connected.png) | Клиент (Blue) в той же партии: собственное окно, Blue-сторона; в preparation-оверлее унаследованные карта/архетип комнаты |
| [h4-10-pvp-result-host.png](screenshots/h4-10-pvp-result-host.png) | Результат у хоста: «ПОБЕДА RED TEAM», строка «Комната · ТИХИЙ ЧЕТВЕРГ // Северный порт · Периметр · seed 5 · туман Standard», кнопка «ПОВТОРИТЬ МАТЧ» (`data-rematch-host="same-room"`) и «РАЗБОР ПОЛЁТОВ» |
| [h4-11-pvp-result-client.png](screenshots/h4-11-pvp-result-client.png) | Результат у клиента: тот же победитель и та же строка параметров комнаты; кнопки реванша нет (реванш инициирует только хост) |
| [h4-12-replay-start.png](screenshots/h4-12-replay-start.png) | Post-Mortem хоста и окно «Replay · v1 · ЛОКАЛЬНЫЙ ФАЙЛ»: «Повтор матча · ТИХИЙ ЧЕТВЕРГ // Северный порт · Периметр», «Текущий матч · … · оператор red · событий 41 · видно 0», кнопки экспорта/импорта/текущего матча, «Играть», «В начало», шкала 00:00.0 / 13:00.0 |
| [h4-13-replay-end.png](screenshots/h4-13-replay-end.png) | Replay в конце шкалы: показаны все 41 событие (команды Red, не-фоновые логи, итог), в том числе эксфильтрация; скрытых Blue-событий нет |
| [h4-14-replay-imported.png](screenshots/h4-14-replay-imported.png) | Импортированный replay: источник «импортированный», заголовок «ИМПОРТ REPLAY H4», подтверждение с matchId и стороной; исходный (текущий) повтор не изменился |
| [h4-15-pvp-rematch-host.png](screenshots/h4-15-pvp-rematch-host.png) | Хост после реванша: новый running-матч `-rematch-1` в той же комнате, экран результата закрыт, карта/архетип/seed те же |
| [h4-16-pvp-rematch-client.png](screenshots/h4-16-pvp-rematch-client.png) | Клиент после реванша: получил тот же новый матч без переподключения, экран результата закрыт; Blue-команда снова исполняется |

### Релиз 0.5.0 и регрессия Хардкора

| Файл | Что видно |
|---|---|
| [h4-release-portable-01-lobby.png](screenshots/h4-release-portable-01-lobby.png), [h4-release-portable-02-match.png](screenshots/h4-release-portable-02-match.png) | Portable release-exe 0.5.0: лобби и матч после `release:verify` (portable, сеть) |
| [h4-release-installed-01-lobby.png](screenshots/h4-release-installed-01-lobby.png), [h4-release-installed-02-match.png](screenshots/h4-release-installed-02-match.png) | Установленная NSIS-копия 0.5.0: лобби и матч |
| [h4-hardcore-regression-01-start.png](screenshots/h4-hardcore-regression-01-start.png), [h4-hardcore-regression-02-mid.png](screenshots/h4-hardcore-regression-02-mid.png), [h4-hardcore-regression-03-result.png](screenshots/h4-hardcore-regression-03-result.png), [h4-hardcore-regression-04-postmortem.png](screenshots/h4-hardcore-regression-04-postmortem.png) | Регрессия Хардкора на release-exe 0.5.0: старт, середина цепочки, результат и Post-Mortem (21/21; регрессия H4) |

## Горизонт 3 — Честное соло, курс и Post-Mortem 2.0 (0.4.0)

Финальный прогон `node scripts/verify-horizon3.mjs --exe=release/rvb-desktop.exe
--label=h3-release` на релизном `rvb-desktop.exe` 0.4.0 — **77/77 проверок**,
0 JS-исключений (отчёт `reports/h3/verify-horizon3.json`, лог
`reports/h3/release-after.log`). Окно 1707×960, dpr 1.5 (PNG 2561×1440).
Сценарий: свежий профиль → «Кампания» с маршрутом 12 миссий → R1 (два nmap) →
результат с «Следующий шаг курса → B1» → Post-Mortem 2.0 первой попытки →
лобби с выбранной B1 → B1 (iptables + ufw) → Post-Mortem B1 со ссылкой на
упражнение → «Полигон» с фокусом на упражнении → повтор R1 → сравнение с
предыдущей попыткой, дельты, рекорд и личный рекорд в лобби → вкладка «Соло»
с включённым «Честным соло» → матч Solo Red vs AI в Standard-тумане.
Живой замер H3 на людях **не проводился** (см. HORIZON-3.md).

### Маршрут курса и следующий шаг

| Файл | Что видно |
|---|---|
| [h3-01-lobby-course.png](screenshots/h3-01-lobby-course.png) | Лобби 0.4.0, «Кампания»: полоса маршрута 12 миссий R1→B1→…→B6, «освоено 0 из 12», «следующий шаг: R1 · Red», R1 выбран и рекомендован; по миссиям — «личного рекорда пока нет»; вкладки и «после первой смены» сохранены |
| [h3-02-result-course-next.png](screenshots/h3-02-result-course-next.png) | Результат R1: «МИССИЯ R1 ОСВОЕНА», прежняя кнопка «СЛЕДУЮЩАЯ МИССИЯ → R2» и новый блок «СЛЕДУЮЩИЙ ШАГ КУРСА · BLUE B1 · Периметр под огнём» с кнопкой «СЛЕДУЮЩИЙ ШАГ → B1» и пометкой, что маршрут — рекомендация |
| [h3-03-postmortem2-first.png](screenshots/h3-03-postmortem2-first.png) | Post-Mortem 2.0, первая попытка R1: секция «ПОПЫТКА В МАРШРУТЕ» — оценка A · 89/100 · 25.0 с · шум 40, «Сравнение с предыдущей попыткой: это первая завершённая попытка», личный рекорд, кнопка «К следующему шагу курса → B1» |
| [h3-04-lobby-after-next-task.png](screenshots/h3-04-lobby-after-next-task.png) | Возврат из Post-Mortem по «К следующему шагу»: лобби «Кампания», активна Blue-ветка, B1 выбрана, прогресс 1/12, R1 отмечен освоенным; карточка B1 без рекорда |

### B1, упражнение и повтор с рекордами

| Файл | Что видно |
|---|---|
| [h3-05-postmortem2-b1.png](screenshots/h3-05-postmortem2-b1.png) | Post-Mortem 2.0 после B1: попытка S · 100/100 · 5.3 с · шум «—» (у Blue нет пика шума Red), сравнение — первая попытка, ссылки «К следующему шагу курса → R2» и «К упражнению → Ложный скан подрядчика» |
| [h3-06-lobby-exercise-focus.png](screenshots/h3-06-lobby-exercise-focus.png) | Переход по ссылке на упражнение: лобби «Полигон», карточка `contractor-false-positive` (4) прокручена и в фокусе (`data-exercise-focused="true"`, фокус на кнопке «Начать») |
| [h3-07-lobby-course-mastered.png](screenshots/h3-07-lobby-course-mastered.png) | Лобби «Кампания», Red-ветка, выбран R1: прогресс 2/12, R1 и B1 освоены, следующий шаг R2, у R1 уже есть личный рекорд (A · 89/100 · 25.0 с · шум 40 · попыток 1) |
| [h3-08-postmortem2-compare.png](screenshots/h3-08-postmortem2-compare.png) | Post-Mortem 2.0 повтора R1: «Было: победа · оценка A · 89/100 · 25.0 с · шум 40», дельты «Оценка: 0 · Время: 0.0 с · Шум: 0», «Эта попытка не лучше предыдущей», рекорд держится за первой попыткой (попыток 2) |
| [h3-09-lobby-bests.png](screenshots/h3-09-lobby-bests.png) | Лобби после повтора R1: прогресс 2/12, Red-ветка, у R1 «Лучшее: оценка A · 89/100 · 25.0 с · шум 40 · попыток 2», у остальных Red-миссий рекорда нет |

### Честное соло

| Файл | Что видно |
|---|---|
| [h3-10-solo-honest-toggle.png](screenshots/h3-10-solo-honest-toggle.png) | Вкладка «Соло» 0.4.0: Red, Specialist, переключатель «Честное соло: Blue AI играет по уликам (Standard)» снят; сводка «тренировка: открытая карта · Blue AI: открытая карта» |
| [h3-11-solo-honest-on.png](screenshots/h3-11-solo-honest-on.png) | «Честное соло» включено: сводка «стандартный туман · Blue AI: честный (по уликам)»; тот же экран с пояснением, что без галочки — прежняя тренировка с открытой картой |
| [h3-12-solo-honest-match.png](screenshots/h3-12-solo-honest-match.png) | Матч Solo Red vs AI Specialist, запущенный с «Честным соло»: `get_game_view(red)` показывает `mode.type="solo"`, `player.team="red"`, `fog_mode="standard"`, `hardcore=false`; на экране — рабочий стол, терминал, «Цели и брифинг», наставник |

### Релиз 0.4.0 и регрессия Хардкора

| Файл | Что видно |
|---|---|
| [h3-release-portable-01-lobby.png](screenshots/h3-release-portable-01-lobby.png) | Portable `release/rvb-desktop.exe` 0.4.0: лобби (устав F1, метрики, порядок вкладок первого входа) |
| [h3-release-portable-02-match.png](screenshots/h3-release-portable-02-match.png) | Portable 0.4.0: матч после реальной команды в терминале |
| [h3-release-installed-01-lobby.png](screenshots/h3-release-installed-01-lobby.png) | Установленная из NSIS-установщика копия 0.4.0: лобби |
| [h3-release-installed-02-match.png](screenshots/h3-release-installed-02-match.png) | Установленная копия 0.4.0: матч |
| [h3-hardcore-regression-01-start.png](screenshots/h3-hardcore-regression-01-start.png) … [h3-hardcore-regression-04-postmortem.png](screenshots/h3-hardcore-regression-04-postmortem.png) | Регрессия Хардкора на release-exe 0.4.0 (21/21): старт без Дебютной смены, Bare Terminal, результат, Post-Mortem; контекстные «?» и разборы на месте |

Релизная проверка: `reports/h3/release-verify.json` — **39/39 PASS**
(SHA, portable, silent NSIS install, установленная копия, сеть на обеих).
Регрессии на release-exe: H1 **141/141**, H2 **83/83**, a11y **24/24**,
Хардкор **21/21**. Unit-тесты курса: `reports/h3/course-unit.json` — **39/39**.
Доказательства 0.4.0 лежат в `reports/h3/`; отчёты H0/H1/H2 восстановлены под
свои версии.

## Горизонт 2 — Полигон-тренажёр (0.3.0)

Финальный прогон `node scripts/verify-horizon2.mjs --exe=release/rvb-desktop.exe
--label=h2-release` на релизном `rvb-desktop.exe` 0.3.0 — **83/83 проверок**,
0 JS-исключений (отчёт `reports/h2/verify-horizon2.json`, лог
`reports/h2/release-h2.log`). Окно 1707×960, dpr 1.5 (PNG 2561×1440). Сценарий:
свежий профиль → вкладка «Полигон» → блок тренажёра → E1 (улика → revoke) →
E2 (spoof → tcpdump/CounterProof) → E3 (тихая сессия → revoke) → E4 (намеренный
бан подрядчика → провал → «Повторить» → SIEM → ложное срабатывание) → E5
(закладка → restore --clean-backdoors) → журнал/статистика/экспорт/очистка.
Живой замер на 5–7 новичках **не проводился** (см. HORIZON-2.md).

### Тренажёр в лобби и учебная сеть

| Файл | Что видно |
|---|---|
| [h2-01-lobby-trainer.png](screenshots/h2-01-lobby-trainer.png) | Вкладка «Полигон» 0.3.0: блок «Тренажёр · 5 коротких упражнений» над «Быстрым стартом» — 5 карточек с терминами и кнопками «Начать», сводка «Пройдено 0 из 5», честная пометка о живом замере |
| [h2-02-e1-opening.png](screenshots/h2-02-e1-opening.png) | E1, фаза вводной: HUD «ТРЕНАЖЁР · 1/5 · Сначала улика, потом действие», статус «Red готовит вводную… 1/1», SandboxBar с «Тренажёр · сторона Blue · переключение недоступно» и «Сбросить упражнение» |
| [h2-03-e1-running-hint.png](screenshots/h2-03-e1-running-hint.png) | E1, «Ваш ход · вы — Blue»: первая подсказка открыта (ps aux --node web-public), таймер и цель в HUD |

### Пять упражнений и разборы

| Файл | Что видно |
|---|---|
| [h2-04-e1-debrief-done.png](screenshots/h2-04-e1-debrief-done.png) | E1 «Сначала улика, потом действие»: разбор «Упражнение пройдено», ProcessSeen (вес 85) → Revoke, время 30.4 с, подсказок 1 из 3, статья Evidence с контекстным «?», кнопки «Повторить / Следующее упражнение / В Полигон» |
| [h2-05-e2-debrief-done.png](screenshots/h2-05-e2-debrief-done.png) | E2 «Ложный след»: разбор «пройдено» — tcpdump на db-internal дал CounterProof, поддельный след отозван, ложного бана не было (34.6 с), термин Spoof |
| [h2-06-e3-debrief-done.png](screenshots/h2-06-e3-debrief-done.png) | E3 «Тихая сессия»: разбор «пройдено» — точечный revoke, Red без доступа, web-public остаётся Online (29.9 с), термин Containment |
| [h2-07-e4-debrief-failed.png](screenshots/h2-07-e4-debrief-failed.png) | E4 «Ложный скан подрядчика», первая попытка: разбор «Есть над чем поработать» — бан подрядчика 198.51.100.23, self-inflicted SLA +15, кнопка «Повторить» |
| [h2-08-e4-incident-confirm.png](screenshots/h2-08-e4-incident-confirm.png) | E4 повтор: SIEM → «Инциденты», карточка инцидента подрядчика с подтверждением «Ложное срабатывание» → «Да, ложное»; HUD 4/5, цель упражнения |
| [h2-09-e4-debrief-done.png](screenshots/h2-09-e4-debrief-done.png) | E4 «пройдено»: инцидент подрядчика закрыт как FalsePositive, IP не забанен, SLA 0 (7.1 с), термин False positive |
| [h2-10-e5-running.png](screenshots/h2-10-e5-running.png) | E5 «Закрепление в системе», ход Blue: sessions показывает процесс reverse shell и закладку; HUD 5/5 |
| [h2-11-e5-debrief-done.png](screenshots/h2-11-e5-debrief-done.png) | E5 «пройдено»: restore --clean-backdoors завершён, закладка удалена, Red потерял доступ, узел Online (1 мин 13 с), термин Restore |

### Журнал тренажёра и экспорт

| Файл | Что видно |
|---|---|
| [h2-12-lobby-trainer-stats.png](screenshots/h2-12-lobby-trainer-stats.png) | Лобби после смены: «Пройдено 5 из 5 · попыток 6 · успех 83%», среднее 30.5 с, медиана 30.1 с, «Терминов освоено: 5 из 5», карточки выполнены, кнопки «Экспорт JSON», «Экспорт CSV», «Очистить журнал» |

### Релиз 0.3.0 на реальном exe

| Файл | Что видно |
|---|---|
| [h2-release-portable-01-lobby.png](screenshots/h2-release-portable-01-lobby.png) | Portable `release/rvb-desktop.exe` 0.3.0: лобби (пункты «Устав F1», «Метрики», порядок вкладок первого входа сохранены) |
| [h2-release-portable-02-match.png](screenshots/h2-release-portable-02-match.png) | Portable 0.3.0: матч после реальной команды в терминале |
| [h2-release-installed-01-lobby.png](screenshots/h2-release-installed-01-lobby.png) | Установленная из NSIS-установщика копия 0.3.0: лобби |
| [h2-release-installed-02-match.png](screenshots/h2-release-installed-02-match.png) | Установленная копия 0.3.0: матч |

Релизная проверка: `reports/h2/release-verify.json` — **39/39 PASS**
(SHA, portable, silent NSIS install, установленная копия, сеть на обеих).
Доступность: `reports/h2/smoke-a11y-release.log` — **24/24 PASS**.

## Горизонт 1 — Дебютная смена (0.2.0)

Полный прогон `npm run verify:h1` на `release/rvb-desktop.exe` 0.2.0 — **141/141
проверок**, 0 JS-исключений (отчёт `reports/h1/verify-horizon1.json`). Окно
1707×960, dpr 1.5 (PNG 2561×1440). Сценарий: первый вход → устав F1 →
глоссарий → R1 по шагам 1–5 → Result → Post-Mortem → возврат в лобби → ветка
Blue → B1 по шагам 1–5 → first-contact → Result → Post-Mortem → метрики и
экспорт JSON/CSV.

### Вход, устав, глоссарий

| Файл | Что видно |
|---|---|
| [h1-01-lobby-first-visit.png](screenshots/h1-01-lobby-first-visit.png) | Первый вход 0.2.0: «Кампания» первой, «Соло-матч» второй, подпись «После первой смены» перед Полигоном/Хостом/Подключением, R1 рекомендована, кнопки «Устав F1» и «Метрики» |
| [h1-02-manual-charter.png](screenshots/h1-02-manual-charter.png) | F1 → «Устав»: как читать смену, 4 правила, «Команда принята ≠ результат достигнут», горячие клавиши |
| [h1-03-manual-glossary.png](screenshots/h1-03-manual-glossary.png) | F1 → «Глоссарий»: 7 терминов (false positive, evidence, containment, ledger, spoof, restore, SLA) |
| [h1-04-manual-glossary.png](screenshots/h1-04-manual-glossary.png) | Статья глоссария, открытая контекстной кнопкой «?» (containment) |
| [h1-06-manual-over-prep.png](screenshots/h1-06-manual-over-prep.png) | F1 работает поверх подготовки к матчу; фокус-ловушка и Esc |

### R1 «Внешний контур» — Red, 5 шагов

| Файл | Что видно |
|---|---|
| [h1-05-r1-prep-step1.png](screenshots/h1-05-r1-prep-step1.png) | Подготовка R1: «Дебютная смена · R1 · шаг 1 из 5 — Прочитай задачу», точки прогресса, подсказка в 2–3 строки, кнопка «Задача прочитана — к делу →» |
| [h1-07-r1-debut-step2.png](screenshots/h1-07-r1-debut-step2.png) | Рабочий стол R1: полоса «Дебютная смена · R1», шаг 2/5 «Собери команду», кнопка «Открыть конструктор»; чек-лист и наставник не дублируют смену |
| [h1-08-r1-builder-filled.png](screenshots/h1-08-r1-builder-filled.png) | Конструктор nmap заполнен: `-sS -sV`, порты `22,80,443`, `-T2`, `--script=vuln`, цель 10.0.0.x (gateway) |
| [h1-09-r1-preview-step4.png](screenshots/h1-09-r1-preview-step4.png) | «Проверить» → прогноз: шум 40/100 (жёлтая зона ≤59), длительность 12 с; задача ещё не поставлена; шаг 4/5 «Запусти» |
| [h1-10-r1-step5-running.png](screenshots/h1-10-r1-step5-running.png) | Команда принята и выполняется; на карте видна цель; шаг 5/5 появится с Result |
| [h1-11-r1-result-step5.png](screenshots/h1-11-r1-result-step5.png) | Result R1 «МИССИЯ R1 ОСВОЕНА», оценка A; баннер «шаг 5 из 5 — Прочитай результат» и кнопка «Открыть разбор →»; Конструктор автоматически закрыт и не перекрывает Result |
| [h1-12-r1-postmortem.png](screenshots/h1-12-r1-postmortem.png) | Post-Mortem Red: короткий разбор, 3 ключевых момента, 1 урок, контекстные «?» (evidence, ledger, SLA, spoof, restore) |

### B1 «Периметр под огнём» — Blue, 5 шагов

| Файл | Что видно |
|---|---|
| [h1-13-lobby-blue-branch.png](screenshots/h1-13-lobby-blue-branch.png) | Лобби после R1: выбрана ветка Blue, рекомендована B1, прогресс ветки обновлён |
| [h1-14-b1-prep-step1.png](screenshots/h1-14-b1-prep-step1.png) | Подготовка B1: шаг 1/5 «Прочитай задачу», цель Blue, таймер |
| [h1-15-b1-debut-step2.png](screenshots/h1-15-b1-debut-step2.png) | B1: полоса Дебютной смены, шаг 2/5 «Собери команду» |
| [h1-16-b1-first-contact.png](screenshots/h1-16-b1-first-contact.png) | Карточка первого контакта «Ledger · журнал целостности»: неблокирующая, «Понятно» / «В глоссарий» |
| [h1-17-b1-context-help.png](screenshots/h1-17-b1-context-help.png) | Глоссарий открыт по контекстному «?» у containment (40 секунд без подтверждённой угрозы) |
| [h1-18-b1-preview-step4.png](screenshots/h1-18-b1-preview-step4.png) | Конструктор ufw (алиас iptables): источник 203.0.113.42, DROP, узел web-public; прогноз плана; шаг 4/5 |
| [h1-19-b1-result-step5.png](screenshots/h1-19-b1-result-step5.png) | Result B1 «МИССИЯ B1 ОСВОЕНА», оценка S (blue_objectives_completed), баннер шага 5/5; Конструктор закрыт |
| [h1-20-b1-postmortem.png](screenshots/h1-20-b1-postmortem.png) | Post-Mortem Blue: разбор, 3 момента, урок, «?» (включая containment); карточек первого контакта поверх нет |

### Метрики воронки и экспорт

| Файл | Что видно |
|---|---|
| [h1-21-metrics-before-after.png](screenshots/h1-21-metrics-before-after.png) | F1 → «Метрики» поверх Result: 8 карточек (sessions, первая команда, первый успех, цель, разбор, завершение, подсказки, дебют), таблица «до/после» (baseline 0.1.4 → 2.0), журнал из 2 миссий, сырой CSV, кнопки экспорта и сброса |
| [h1-22-metrics-export.png](screenshots/h1-22-metrics-export.png) | После экспорта JSON/CSV: статус-заметка «Экспорт CSV запущен…», содержимое перехвачено `__rvbCaptureDownload` (JSON 32 события, CSV 33 строки) |

### Релиз 0.2.0 и регрессия Хардкора

`node scripts/verify-release.mjs` — 39/39 PASS: portable + тихая установка
NSIS + установленная копия + двухоконный WebSocket-smoke (отчёт
`reports/h1/release-verify.json`). Регрессия `verify-hardcore.mjs` на
release-exe 0.2.0 — 21/21 PASS, плашка Хардкора в Result и Post-Mortem
(`reports/h1/verify-h1-hardcore-regression.json`).

| Файл | Что видно |
|---|---|
| [h1-release-portable-01-lobby.png](screenshots/h1-release-portable-01-lobby.png) | Portable 0.2.0: свежий профиль, «Кампания → R1» |
| [h1-release-portable-02-match.png](screenshots/h1-release-portable-02-match.png) | Portable 0.2.0: Соло Red → старт, `nmap` по шлюзу принят и выполнен |
| [h1-release-installed-01-lobby.png](screenshots/h1-release-installed-01-lobby.png) | Установленная через NSIS копия 0.2.0: лобби, «Кампания → R1» |
| [h1-release-installed-02-match.png](screenshots/h1-release-installed-02-match.png) | Установленная копия 0.2.0: Соло Red → старт, `nmap` принят и выполнен |
| [h1-hardcore-regression-01-start.png](screenshots/h1-hardcore-regression-01-start.png) | Хардкор 0.2.0: подготовка, без Дебютной смены/чек-листа/наставника |
| [h1-hardcore-regression-02-mid.png](screenshots/h1-hardcore-regression-02-mid.png) | Хардкор 0.2.0: цепочка команд идёт, интерфейс Bare Terminal |
| [h1-hardcore-regression-03-result.png](screenshots/h1-hardcore-regression-03-result.png) | Хардкор 0.2.0: Result с плашкой «ПРОЙДЕНО В РЕЖИМЕ ХАРДКОР…» |
| [h1-hardcore-regression-04-postmortem.png](screenshots/h1-hardcore-regression-04-postmortem.png) | Хардкор 0.2.0: Post-Mortem с плашкой, «?» и без first-contact карточек |

Подробности, «до/после», ограничения — в [HORIZON-1.md](HORIZON-1.md).

---

Ниже — снимки H0 (0.1.4), сохранённые как проверенное свидетельство Горизонта 0.

## Лобби и вход (свежий профиль)

| Файл | Что видно |
|---|---|
| [gallery-01-lobby-campaign.png](screenshots/gallery-01-lobby-campaign.png) | Чистый профиль: вкладка «Кампания», выбрана R1, бейдж «РЕКОМЕНДУЕТСЯ ДЛЯ СТАРТА», ветка Red |
| [gallery-02-lobby-solo.png](screenshots/gallery-02-lobby-solo.png) | «Соло-матч»: выбор архетипа/seed/стороны, Хардкор — отдельный переключатель, не равноправная дверь на первом экране |
| [gallery-03-lobby-polygon.png](screenshots/gallery-03-lobby-polygon.png) | «Полигон»: готовые тренировочные пресеты (Базовый периметр, Двухсегментная сеть с пивотингом, Укреплённый узел с ловушками) |

## Десктопный матч (Standard fog, Solo Red vs AI Intern)

| Файл | Что видно |
|---|---|
| [gallery-04-desktop-match.png](screenshots/gallery-04-desktop-match.png) | Старт матча «IRON HARBOR // Ночь на периметре»: терминал xterm, карта сети в тумане, конструктор команд, SIEM, наставник; внизу полоса первого матча |
| [gallery-05-desktop-terminal-output.png](screenshots/gallery-05-desktop-terminal-output.png) | Принятая команда `nmap` (job #2 выполняется), запись netflow в SIEM, пауза автопрокрутки доступна кнопкой и клавишей `P` |

## Полный Хардкор: Bare Terminal до Result и Post-Mortem (100%)

Прогон `npm run verify:hardcore` (окно 1707×960, масштаб UI 100%): вход в
матч → подготовка → цепочка команд → победа → Result → Post-Mortem. Все 22
проверки пройдены, 0 исключений страницы; фокус-ловушки в Result и Post-Mortem
подтверждены, переполнения вёрстки нет. Отчёт: `reports/h0/verify-hardcore.json`.

| Файл | Что видно |
|---|---|
| [hardcore-01-start.png](screenshots/hardcore-01-start.png) | Хардкор: подготовка к матчу, «Ввод закрыт до старта», таймер |
| [hardcore-02-mid.png](screenshots/hardcore-02-mid.png) | Середина цепочки: выполненные шаги, журнал, карта |
| [hardcore-03-result.png](screenshots/hardcore-03-result.png) | Result: победа Red, оценка и разбор |
| [hardcore-04-postmortem.png](screenshots/hardcore-04-postmortem.png) | Post-Mortem: разбор попытки, кнопки следующего шага |

## Хардкор / Result / Post-Mortem при масштабе UI 115% и 130%

Каждый масштаб — отдельный полный прогон до победы, Result и Post-Mortem,
22/22 проверок, 0 исключений. Отчёты: `reports/h0/verify-hardcore-115.json`,
`reports/h0/verify-hardcore-130.json`.

| Масштаб | Старт | Середина | Result | Post-Mortem |
|---|---|---|---|---|
| 115% | [hardcore-115-01-start.png](screenshots/hardcore-115-01-start.png) | [hardcore-115-02-mid.png](screenshots/hardcore-115-02-mid.png) | [hardcore-115-03-result.png](screenshots/hardcore-115-03-result.png) | [hardcore-115-04-postmortem.png](screenshots/hardcore-115-04-postmortem.png) |
| 130% | [hardcore-130-01-start.png](screenshots/hardcore-130-01-start.png) | [hardcore-130-02-mid.png](screenshots/hardcore-130-02-mid.png) | [hardcore-130-03-result.png](screenshots/hardcore-130-03-result.png) | [hardcore-130-04-postmortem.png](screenshots/hardcore-130-04-postmortem.png) |

## Реальные размеры окна: 1366×768 и 1180×720

Окно физически изменено через `Browser.setWindowBounds` (сначала
`windowState: normal`, затем `left/top/width/height`); проверка подтверждает
`innerWidth/innerHeight`, равные целевым. Каждый размер — полный Хардкор до
Post-Mortem, 22/22 проверок. Отчёты:
`reports/h0/verify-hardcore-1366x768.json`, `reports/h0/verify-hardcore-1180x720.json`.

| Размер | Старт | Середина | Result | Post-Mortem |
|---|---|---|---|---|
| 1366×768 | [hardcore-1366x768-01-start.png](screenshots/hardcore-1366x768-01-start.png) | [hardcore-1366x768-02-mid.png](screenshots/hardcore-1366x768-02-mid.png) | [hardcore-1366x768-03-result.png](screenshots/hardcore-1366x768-03-result.png) | [hardcore-1366x768-04-postmortem.png](screenshots/hardcore-1366x768-04-postmortem.png) |
| 1180×720 | [hardcore-1180x720-01-start.png](screenshots/hardcore-1180x720-01-start.png) | [hardcore-1180x720-02-mid.png](screenshots/hardcore-1180x720-02-mid.png) | [hardcore-1180x720-03-result.png](screenshots/hardcore-1180x720-03-result.png) | [hardcore-1180x720-04-postmortem.png](screenshots/hardcore-1180x720-04-postmortem.png) |

### Комбинации «малое окно × крупный UI»

Отдельные прогоны полного Хардкора с реальным размером окна и включённым
UI-масштабом через штатный контрол lobby; в каждом 23/23 проверки
(добавлена проверка применения масштаба). Отчёты — в `reports/h0/`.

| Окно × масштаб | Отчёт | Старт | Середина | Result | Post-Mortem |
|---|---|---|---|---|---|
| 1366×768 × 115% | `verify-hardcore-1366x768-115.json` | [01-start](screenshots/hardcore-1366x768-115-01-start.png) | [02-mid](screenshots/hardcore-1366x768-115-02-mid.png) | [03-result](screenshots/hardcore-1366x768-115-03-result.png) | [04-postmortem](screenshots/hardcore-1366x768-115-04-postmortem.png) |
| 1366×768 × 130% | `verify-hardcore-1366x768-130.json` | [01-start](screenshots/hardcore-1366x768-130-01-start.png) | [02-mid](screenshots/hardcore-1366x768-130-02-mid.png) | [03-result](screenshots/hardcore-1366x768-130-03-result.png) | [04-postmortem](screenshots/hardcore-1366x768-130-04-postmortem.png) |
| 1180×720 × 115% | `verify-hardcore-1180x720-115.json` | [01-start](screenshots/hardcore-1180x720-115-01-start.png) | [02-mid](screenshots/hardcore-1180x720-115-02-mid.png) | [03-result](screenshots/hardcore-1180x720-115-03-result.png) | [04-postmortem](screenshots/hardcore-1180x720-115-04-postmortem.png) |
| 1180×720 × 130% | `verify-hardcore-1180x720-130.json` | [01-start](screenshots/hardcore-1180x720-130-01-start.png) | [02-mid](screenshots/hardcore-1180x720-130-02-mid.png) | [03-result](screenshots/hardcore-1180x720-130-03-result.png) | [04-postmortem](screenshots/hardcore-1180x720-130-04-postmortem.png) |

## Проверка релиза 0.1.4 (portable и установленная копия)

Снимки делает `npm run release:verify` (полный прогон: SHA, portable smoke,
smoke-network, тихая установка NSIS, smoke и smoke-network установленной копии).
Отчёт: `reports/h0/release-verify.json` — PASS, 39/39. Portable
`rvb-desktop.exe` (SHA-256 `F6ECD728…54D0`) собирается детерминированно;
установленная копия — тот же билд, отличается только 3-байтным маркером
Tauri bundle type (`UNK` → `NSS`), поэтому её SHA-256 иной (`68520FA8…31DB`).

| Файл | Что видно |
|---|---|
| [release-portable-01-lobby.png](screenshots/release-portable-01-lobby.png) | Portable `release/rvb-desktop.exe`: свежий профиль, «Кампания → R1» |
| [release-portable-02-match.png](screenshots/release-portable-02-match.png) | Portable: Соло Red → старт, `nmap` по шлюзу принят и выполнен |
| [release-installed-01-lobby.png](screenshots/release-installed-01-lobby.png) | Установленная через NSIS копия: lobby, «Кампания → R1» |
| [release-installed-02-match.png](screenshots/release-installed-02-match.png) | Установленная копия: Соло Red → старт, `nmap` по шлюзу принят и выполнен |

## Исторические снимки

Файлы `stage1-…` … `stage6-…`, `red-blue-logo.png` оставлены как исторические
(ранние этапы разработки) и не описывают текущий интерфейс 0.2.0. Актуальная
галерея — раздел «Горизонт 1 — Дебютная смена» и таблицы H0 выше.
