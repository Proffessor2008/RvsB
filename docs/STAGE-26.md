# Stage 26 — UI-scale 115/130% без обрезаний и «лёгкая» рандомизация IP узлов

> **Исторический снимок.** Отчёт об этапе 26 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

Статус: исправлено и проверено 25.12.2026. Надстройка над Stage 25;
логика матча и протокол не менялись.

> **Erratum Stage 27:** `#root width/height: calc(100%/scale)` в этой итерации
> ещё оставлял оболочку шириной ~77% viewport (`1313×738` visual при `1707×960`;
> маскировал полноэкранный fixed-лобби). В Stage 27 заменено на
> `width:100%; height:100%; zoom:scale` — теперь при 130% visual `1707×960`, а
> desktop workspace `1313×605` (а не 1010×435, как в таблице ниже). Также в
> Stage 27 добавлена точная бесшовная сетка 2×2 и `layoutMode grid|custom`.
> См. [STAGE-27.md](STAGE-27.md). Актуальные артефакты — installer **3 997 268 Б**
> (`A6448D74…0E08`), portable **6 476 800 Б** (`A1732C77…24AD`), debug
> **23 589 376 Б** (`84A5F365…EA09`).

## 1. UI-scale 115/130%: что было сломано

Корень — `zoom` на `#root` и смешение систем координат:

* `.app-root` имел `height: 100vh/100dvh`, а `#root` — `width/height: calc(100%/scale)` + `zoom: scale`.
  При 130% `.app-root` получался 1248 Б высотой при viewport 960 Б; нижняя часть
  оболочки обрезалась, а workspace (`getBoundingClientRect` → 1313×1074) не совпадал
  с layout-пикселями окон (1010×826).
* `.lobby-panel`, `.builder-modal`, `.result-panel` использовали `max-height: calc(100vh - …)`;
  `100vh` внутри zoom-контекста не делится на scale → панель 916 layout-пикселей
  превращалась в 1191 visual px. На 130% лобби имело top −115 / bottom 1075;
  футер с переключателем масштаба уезжал на y≈1280.
* `CommandBuilder` делал `createPortal(..., document.body)`: `body` вне `#root` не
  наследовал zoom — модалка оставалась 1:1 (960 px), пока приложение было 130%.
* `WindowManager` двигал окно на `event.clientX - drag.startX` layout-пикселей,
  тогда как курсор проходит visual-пиксели: на 130% окно обгоняло курсор в 1.3 раза
  (и resize тоже).
* При смене масштаба `setWorkspace` пропорционально сжимал окна (x/w × 1010/1707),
  то есть при увеличении UI окна визуально уменьшались.
* Свитчер масштаба был в самом низу `.lobby-panel`; на вкладке «Кампания» при 130%
  до него нельзя было доскроллить/увидеть.

### Исправления

* `.app-root { height: 100%; }` — размер задаёт `#root` (`100%/scale`, затем zoom).
* Все `vh`-высоты контейнеров заменены на проценты от zoom-контейнера:
  `.lobby-panel` и `.result-panel` — `max-height: calc(100% - 44px)`,
  `.builder-modal` — `width: min(960px, calc(100% - 40px))`, `max-height: calc(100% - 40px)`;
  `PostMortem` — `max-h-[94%] w-[min(1240px,97%)]`; `modal-backdrop` получил `overflow-y:auto`.
* Оба `createPortal` в `CommandBuilder` перенесены в `document.getElementById("root") ?? document.body` —
  модалка масштабируется вместе с оболочкой и получает те же layout-координаты.
* `App`: workspace измеряется через `element.clientWidth/clientHeight` (layout-пиксели),
  а не `getBoundingClientRect`/`contentRect`; сохранённый scale применяется **до** первого
  `initLayout`. При изменении только UI-scale вызывается новый `clampWorkspace(w,h)` —
  геометрия окон сохраняется и только зажимается в новый workspace; при обычном
  изменении размера окна по-прежнему работает `setWorkspace` с пропорциональным resize.
* `WindowManager`: `dx = (clientX - startX) / scale`, `dy = (clientY - startY) / scale`
  (scale из `--rvb-ui-scale`) для move и resize. `NetworkGraph` проверен: его
  `getScreenCTM()` уже учитывает zoom, поэтому `clientToView` менять не потребовалось.
* Футер лобби получил класс `.lobby-footer` (`position: sticky; bottom: 0; z-index: 30;`
  с фоном) и `data-lobby-footer` — переключатель 100/115/130% всегда виден, даже если
  контент вкладки «Кампания» прокручен.
* В `App`/store: после переключения масштаба `clampWorkspace`; `initLayout` по-прежнему
  зажимает сохранённую раскладку в актуальный workspace.

### Замеры CDP (окно 1707×960, DPR 1.5)

| Метрика | До (130%) | После (130%) |
|---|---:|---:|
| `.app-root` visual | 1313×1248 (обрезан) | 1707×960 |
| `.lobby-panel` top…bottom | −115…1075 | 57…903 |
| свитчер масштаба | y 1321…1353 (вне экрана) | y 861…892, виден |
| `.builder-modal` | 960 px (не масштабирован) | 1248×856 внутри 1707×960 |
| `.desktop` workspace (layout) | 1313×1074 (неверно) | 1010×435 (layout) |

* 115%: `.lobby-panel` 51…909; свитчер виден; workspace 1291×592.
* Малое окно 1180×720 при 130%: панель 57…663; свитчер 621…652 видим; скролл
  контента работает (панель 1241 vs 465 layout).
* Перетаскивание: после перемещения курсора на +130/+65 px visual окно
  переместилось ровно на +130/+65 px (left 12→112 layout, top 95→145).
* 130→100→130: `left` окна остался 112, размер — 760×340 layout; `top` зажат
  в новый workspace (145→95), а не сжат пропорционально; 100/130/115 переключаются
  без JS-исключений.

## 2. Лёгкая рандомизация IP узлов

Проблема: все 12 кампаний, Solo, Host и 3 бонусные миссии использовали одинаковые
`10.0.0.1 / 10.0.1.10 / 10.0.1.11 / 192.168.1.20` и т.д. — одинаковые имена узлов
имели одинаковые адреса почти во всех сценариях.

`ScenarioDefinition::randomize_node_ips(seed)` (rvb-core):

* меняет **только последний октет** IPv4: +0…=9; при коллизии с уже занятым адресом
  или старым адресом другого узла берётся следующий вариант из 0…=19;
* сохраняет /24 (10.0.0.x, 10.0.1.x, 192.168.1.x), порядок и «короткие» номера —
  адреса по-прежнему быстро читаются и вводятся (макс. 10.0.1.x / 192.168.1.x);
  ни один узел не получает адрес другого;
* после смены `Node.ip` переписывает **все упоминания старых адресов** в строках
  сценария (briefing, цели, файлы/разведданные, blueprint-заметки) — подсказки и
  документы не расходятся с картой;
* детерминирован: одинаковый seed → одинаковая сеть; другой seed → другие адреса;
  для `ScenarioBlueprint` seed рандомизации выводится из `blueprint.seed`, так что
  один и тот же blueprint seed по-прежнему воспроизводит сеть;
* применяется в production (`lib.rs` → `AppState::new_randomized()`):
  * Solo (builtin) — новый seed на матч;
  * Campaign (все 12), бонусные миссии (3), Host — новый seed на запуск;
  * клиент получает уже готовые адреса хоста (снимок/брифинг);
  * Полигон (песочница) не трогаем — там IP задаёт пользователь;
  * `AppState::new()` (unit-тесты/детерминированные вызовы) сохраняет канонические
    адреса — старые тесты не меняются;
  * rematch/новая сессия получают новый seed (адреса могут смениться).

Примеры пяти случайных Solo Blue-запусков (только последний октет меняется):

```
gateway=10.0.0.1  web-public=10.0.1.15 mail-relay=10.0.1.12 jump-01=192.168.1.28 db-internal=192.168.1.55 backup-vault=192.168.1.65 dc-01=192.168.1.70
gateway=10.0.0.6  web-public=10.0.1.10 mail-relay=10.0.1.16 jump-01=192.168.1.25 db-internal=192.168.1.54 backup-vault=192.168.1.68 dc-01=192.168.1.77
gateway=10.0.0.10 web-public=10.0.1.14 mail-relay=10.0.1.19 jump-01=192.168.1.25 db-internal=192.168.1.54 backup-vault=192.168.1.68 dc-01=192.168.1.78
gateway=10.0.0.2  web-public=10.0.1.13 mail-relay=10.0.1.19 jump-01=192.168.1.28 db-internal=192.168.1.54 backup-vault=192.168.1.67 dc-01=192.168.1.78
gateway=10.0.0.2  web-public=10.0.1.15 mail-relay=10.0.1.16 jump-01=192.168.1.27 db-internal=192.168.1.58 backup-vault=192.168.1.68 dc-01=192.168.1.77
```

Где смотреть актуальные адреса: Карта сети, `view.nodes[].ip`, брифинг/документы, SIEM.
Канонические адреса в старых примерах (`10.0.0.1` и т.п.) — только примеры синтаксиса;
в матче используйте адрес из карты/подсказки. `scripts/smoke-network.mjs` обновлён: перед
`nmap` он читает IP gateway из `get_game_view`.

## 3. Проверка

* **386 Rust-тестов, 0 failed:** core 170 (+3 в `tests/ip_randomization.rs`), live 159,
  net 28, desktop 29 (+1 `randomized_sessions_vary_node_ips_and_rewrite_text`).
  Новые тесты проверяют: диапазон/уникальность/seed-детерминизм, отсутствие коллизий
  на 64 seed, переписывание брифинга/файлов/blueprint-текста, все 12 кампаний + 3 бонуса,
  solo/host/client/campaign в production-рандомизации, сохранение канонических IP
  в `AppState::new()`, наследование адресов клиентом.
* `cargo fmt --all -- --check` и `cargo clippy --workspace --all-targets -- -D warnings` — чисто.
* `npm run build`: 69 модулей; JS 935.9 КБ / 256.1 КБ gzip (index 387.39/105.65,
  react 219.76/68.63, state 0.35/0.25, xterm 328.41/81.52), CSS 72.0/14.7 КБ;
  lazy: Notes 2.98/1.49, Operations 15.55/4.97, Objectives 28.20/7.10 КБ.
* **CDP/UI (debug + release):** 100/115/130% — лобби не обрезается, свитчер виден
  (включая 1180×720), модалка Конструктора масштабируется (1248×856 при 130%),
  drag/resize совпадает с курсором, смена масштаба не сжимает окна; 0 JS-исключений.
* **CDP/IP:** 5 Solo-запусков дали разные наборы адресов; `briefing` содержит новый
  gateway IP; release exe (ASCII-путь) повторил проверку; `AppState::new()` сохранил
  `10.0.0.1`; host/client unit-тест подтверждает одинаковый брифинг и адреса у клиента.
* **Ограничение среды:** `npm run smoke:network` не смог подключиться по CDP к
  WebView2 159.0.4402.78 в elevated-сессии (новый runtime игнорирует
  `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS`); для ручной проверки CDP временно
  использовалась HKLM-политика, затем удалена. Скрипт smoke обновлён под
  рандомизированный gateway IP; сетевой hardcore/Stage 25 проверен ранее, а
  host/client-рандомизация — unit-тестом.
* **Не проверено через CDP:** экран Result/PostMortem на 130% (трудно быстро
  завершить матч); их контейнеры переведены на проценты и собираются; остальные
  модалки проверены.

## 4. Артефакты

* Installer **3 996 339 Б (3,81 МиБ)**, SHA-256
  `B403E112715AE313E24D44221DC05E127406FA0837D4954A100476B652D79E32`;
* portable release **6 476 288 Б**, SHA-256
  `C6507DF9C122E793F820265D2A2C1188EF06BED38889C1DCFF106BC3FED4A7F4`;
* debug exe **23 588 864 Б**, SHA-256
  `8DD14B0B8ABC2395A7D3F4BDCD66A553204A6F8B155BF4AAACEE23EB66776FC5`;
  runtime-копия обновлена и совпадает.

## 5. Основные изменённые файлы

`src/App.tsx`, `src/store/gameStore.ts`, `src/components/{WindowManager,CommandBuilder,LobbyModal,PostMortem}.tsx`,
`src/index.css`, `crates/rvb-core/src/model/scenario.rs`, `crates/rvb-core/tests/ip_randomization.rs`,
`src-tauri/src/{session.rs,lib.rs}`, `scripts/smoke-network.mjs`,
`README.md`, `docs/{STAGE-26.md,STAGE-25.md,STAGE-24.md,STAGE-17.md,ARCHITECTURE.md,ENTRY-AUDIT-3.md}`.
