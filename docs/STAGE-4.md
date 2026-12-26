# Итерация 4 — AI 2.0 и оптимизация

> **Исторический снимок.** Отчёт об этапе 4 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

**Статус:** завершена. Дата среза: 20.12.2026. Продолжение Этапов 2–3:
[STAGE-2.md](STAGE-2.md), [STAGE-3.md](STAGE-3.md).

## 1. AI 2.0: адаптивный Red и честный баланс AI-vs-AI

До итерации все 9 пар AI-vs-AI заканчивались `Blue/TimeExpired`: Blue успевал
заблокировать IP Red или убить reverse shell раньше, чем Red завершал следующий
шаг, а Red бесконечно повторял одну и ту же попытку. Теперь Red учится на
собственных наблюдаемых результатах, а Intern Blue имеет ограниченную модель
угроз (alert-driven).

### Red AI — обратная связь только из своего `GameView`

В `crates/rvb-live/src/ai.rs` добавлены приватные множества/время:

| Поле | Что означает | Как используется |
|---|---|---|
| `blocked` | узлы, где в RedConsole был DROP или сработала ловушка | `foothold_candidate` больше не тратит попытки на этот узел |
| `killed` | узлы, где Red терял foothold (kill или clean-restore) | следующий `exploit` идёт с `--payload persistence`, чтобы backdoor пережил kill |
| `ever_had`, `ever_pivoted`, `pivot_lost_at` | история foothold/pivot и момент потери pivot при сохранённом доступе | пауза до +40 с, затем `chisel` завершается после 45-с restore (пока узел ещё Restoring, не дёргается) |

* `observe(view, now)` вызывается каждый тик: читает только RedConsole-логи
  (`"заблокирован межсетевым экраном Blue"`, `"сработала ловушка Blue"`) —
  никакого доступа к `GameState` или логам Blue.
* `think` для транзитных узлов пути требует foothold только если следующий
  сегмент пересекает trust boundary (`requires_pivot`); чистый waypoint (например,
  очищенный gateway) не стопорит продвижение к цели.
* Nmap-список сокращён до сфокусированных CVE/админ-портов
  (`21,22,25,80,443,445,587,993,3389,5432,8000`) — сканирование быстрее при том же
  профиле шума по сложностям.
* **`crates/rvb-live/src/engine.rs`**: успешный honeypot-скан теперь пишет
  RedConsole-предупреждение `nmap: на <node>:<port> сработала ловушка Blue ... —
  порт-приманка, не атаковать.` — это и есть источник обучения `blocked`.
  Остальная семантика эффектов не менялась.

### Blue AI — Intern alert-driven

* Intern не коррелирует Compromised по одному статусу: ему нужны evidence —
  alert/SIEM-запись, известный IP атакующего (`known_attackers`) или видимый
  backdoor. Тихий reverse-shell без следов он не замечает. Down-узлы он
  по-прежнему восстанавливает.
* Specialist/Apt, как и раньше, коррелируют на статус Compromised; после alert
  Intern также реагирует (block → kill → restore).
* Интервал опроса Blue изменён: Intern 2200 → 9000 мс, Specialist 1000 мс,
  Apt 500 мс. Реакция на шумный T4-скан: Apt/Specialist ≈ 2.1 с, Intern ≈ 9.1 с.

### Матрица AI-vs-AI (9 пар, финальный код)

| Red \ Blue | Intern | Specialist | Apt |
|---|---|---|---|
| **Intern** | Blue / TimeExpired | Blue / TimeExpired | Blue / TimeExpired |
| **Specialist** | Blue / TimeExpired | Blue / TimeExpired | Blue / TimeExpired |
| **Apt** | **Red / MainObjectiveCompleted, 297.1 с** | Blue / TimeExpired | Blue / TimeExpired |

Победная пара Apt Red → Intern Blue проверена отдельным тестом
`apt_red_beats_intern_blue_with_stealth_and_a_clean_main_objective`:

* `winner=Red`, `reason=MainObjectiveCompleted`, `finished_at_ms=297100`;
  `objectives.red_main.status=Completed`; файл
  `/srv/postgres/dumps/clients_dump.sql` реально помечен `exfiltrated=true`.
* integrity 100; 14 Red-команд и 2 Blue-команды; 0 firewall-правил; 0 известных
  атакующих; 2 pivot-узла; Red-цепочка: nmap → exploit → chisel → … →
  `sudo --node db-internal` → `exfil --node db-internal`.
* Blue не бездействует: он реагирует на видимый backdoor (`kill -9`), но цепочка
  уже прошла. Повторный прогон побайтно детерминирован (результат, время,
  Red/Blue команды).

Остальные 8 пар по-прежнему `Blue/TimeExpired`; Blue AI не разворачивает
honeypot, Red AI не использует `sqlmap`/`shred`/`dd`/`forkbomb` в Iron Harbor —
эти механики полностью доступны игроку и покрыты тестами. Это осознанно
зафиксированное ограничение.

### Замеры Red против пассивного Blue

| Сложность Red | Было (итер. 3) | Стало (AI 2.0) |
|---|---:|---:|
| Intern | 167.1 с | **132.1 с** |
| Specialist | 338.1 с | **268.1 с** |
| Apt | 397.1 с | **297.1 с** |

Во всех трёх случаях — `Red/MainObjectiveCompleted`, integrity 100.

### Новые тесты (live: 80 → 86; workspace: 253 → 259)

`crates/rvb-live/tests/ai.rs` (+4):

1. `apt_red_beats_intern_blue_with_stealth_and_a_clean_main_objective` — честная
   победа, проверка objective/file state, stealth, Blue-реакции и детерминизма.
2. `intern_blue_is_alert_driven_for_silent_compromises` — silent не замечается;
   с `known_attackers` или backdoor — block/kill.
3. `red_ai_switches_to_persistence_after_its_foothold_is_killed` — после kill
   повторный exploit использует `--payload persistence`, затем main завершён.
4. `red_ai_stops_retrying_a_firewall_blocked_node_instead_of_looping` — после
   DROP Red останавливается (2 job'а, а не бесконечный цикл).

`crates/rvb-live/src/ai.rs` (+2 unit): timed re-pivot после потери pivot и
обучение `blocked` только для названного узла. `tests/blue_effects.rs` дополнен
проверкой нового RedConsole-предупреждения о honeypot-скане.

## 2. Оптимизация фронтенда и сборки

| Метрика | До | После | Δ |
|---|---:|---:|---:|
| Eager JS | 1 406 109 B / 284 632 B gzip | **749 894 B / 206 626 B gzip** | −46.7% raw / −27.4% gzip |
| CSS | 87 489 B / ~17.1 KB gzip | **60 706 B / 13 001 B gzip** | −30.6% raw / −24.0% gzip |
| Eager JS+CSS | 1 493 598 B / ~301.7 KB gzip | **810 600 B / 219 627 B gzip** | −45.7% raw / −27.2% gzip |
| Все чанки (вкл. ленивые) | — | 836 865 B / 228 515 B gzip | −44.0% raw / −24.3% gzip |

Что изменено (4 файла + lock):

* `vite.config.ts`: `minify: "terser"` (вместо `false`), `cssMinify: "esbuild"`,
  `terserOptions` (compress passes 3, drop_debugger, mangle, comments:false),
  `modulePreload.polyfill: false`, `rollupOptions.output.manualChunks`:
  `vendor-xterm` / `vendor-react` / `vendor-state`; `target: "esnext"` сохранён.
  JS-минификация больше не идёт через `vite:esbuild-transpile`, который давал
  Windows temp-флейк `Access is denied`.
* `package.json` / `package-lock.json`: devDependency `terser@^5.51.4` (+7
  транзитивных пакетов). Новых runtime-зависимостей нет.
* `src/components/WindowManager.tsx`: `React.lazy` + `Suspense` для стартующих
  закрытыми `OperationsWindow`, `ObjectivesWindow`, `NotesWindow`; чанк грузится
  при первом открытии из taskbar, после открытия окно остаётся смонтированным.
* `src/components/TerminalWindow.tsx`: курсорное редактирование строки —
  `←/→`, Home/End, Delete, `Ctrl+A/E/K`, вставка/Backspace в середине; курсор
  восстанавливается после логов/подсказок/истории/Tab. Tab-цикл, ↑↓-история,
  Ctrl+L и IPC-логика не менялись.

Чанки после: `index` 201 373 / 56 221 gzip; `vendor-react` 219 764 / 68 630;
`vendor-xterm` 328 408 / 81 524; `vendor-state` 349 / 251; CSS 56 577 + 4 129;
ленивые `Objectives` 10 889 / 3 361, `Operations` 12 699 / 4 173, `Notes`
2 677 / 1 354. `vendor-xterm` остаётся eager (терминал открыт по умолчанию).

### Надёжность и проверка

* **9 последовательных `npm run build`** после включения terser/ленивых окон —
  все успешны, байты/хеши одинаковы; `tsc -b` strict — чисто. Terser добавил
  ~5–6 с к сборке (9.4–10.2 с вместо ~2.3 с).
* **Embedded build:** `npx tauri build --debug --no-bundle` — exit 0; exe
  **19 761 152 B** (21:45:00). `npm run smoke:network` — **24/24 проверок**,
  включая загрузку всех трёх ленивых чанков из Tauri asset protocol в реальном
  матче; лобби/терминал/SIEM/WebSocket — без регрессий, JS-исключений 0.
* **UI-харнесс ui-dev** после оптимизации: 20/20 PASS, пустая консоль; cursor
  editing, Tab, lazy-окна, Builder, offline-геометрия 1280×800/1440×900 — без
  пересечений. До оптимизации тот же harness давал 26/26.
* **Реальный embedded 1280×800:** viewport `1280×800`, `scrollWidth=1280`,
  `scrollHeight=800`; лобби 1040×400 @ (120,200), без переполнения. Скриншот:
  [stage3-1280x800.png](screenshots/stage3-1280x800.png).
* **Rust:** `cargo test --workspace` — **259 passed, 0 failed**
  (138 core + 86 live + 25 net + 10 Tauri); clippy `-D warnings` и fmt — чисто.

## 3. Что осталось / риски

* Активный Blue (Specialist/Apt, Intern после alert) по-прежнему сильнее Red AI;
  дальнейший баланс требует пересмотра цены/времени DROP, restore или kill.
* `cssMinify: "esbuild"` остался; он ни разу не дал флейка на маленьких CSS-чанках
  (JS от него избавлен).
* Ленивые chunk'и требуют Tauri asset protocol — проверено embedded-smoke'ом;
  в обычном Vite-preview работают так же.
* Курсорный редактор однострочный; на очень длинных строках с переносом или
  экзотических wide-символах возможны визуальные неточности.
* `vendor-xterm` (81.5 КБ gzip) можно отложить только ценой изменения тайминга
  первого экрана; пока оставлен eager.
* E2E drag/resize реального окна всё ещё не автоматизирован; WM проверялся
  offline-геометрией и code review.
