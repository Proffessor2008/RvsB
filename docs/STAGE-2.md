# Этап 2 — движок, ИИ и WebSocket

> **Исторический снимок.** Отчёт об этапе 2 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

**Статус:** завершён и принят. Дата среза: 20.12.2026. Контракт этапа —
[STAGE-2-CONTRACT.md](STAGE-2-CONTRACT.md); UI — [STAGE-3.md](STAGE-3.md).

## 1. Что добавлено

| Область | Результат | Тесты |
|---|---|---:|
| `crates/rvb-core` (команды) | Все 21 утилиты из `ToolId`; `ufw` — алиас iptables; новые `ParsedCommand`, строгая грамматика, канонизация, `EffectIntent`, время/ресурсы/шум/логи | **138** всего (93 Этапа 1 + 45 новых: `stage2_commands` 17, `stage2_planners` 28) |
| `crates/rvb-live` | `MatchEngine`: тик 100 мс, FIFO-планировщик, эффекты, SLA, restore/backdoors, honeypot, победы, RedAi/BlueAi | **86** (`engine_core` 19, `red_effects` 32, `blue_effects` 17, `ai` 16, unit-тесты AI 2.0 2) |
| `crates/rvb-net` | `HostSession`/`ClientSession`, JSON-протокол, лобби, host authority, team binding, снимки, preview/submit RPC, ping/pong | **25** (`host_client` 11, `protocol` 10, `raw_protocol` 1, `timeouts` 3) |
| `src-tauri` | `AppState`: solo/host/client сессии, фоновый тик, tutorial hints, IPC | **10** (4 session + 3 hints + 3 catalog) |

`cargo test --workspace` → **259 passed, 0 failed** (после итерации 4: AI 2.0; после
Этапа 1 кампании — **274**, см. [STAGE-5.md](STAGE-5.md)).
`cargo clippy --workspace --all-targets -- -D warnings` и
`cargo fmt --all -- --check` — чисто. Детали итерации — [STAGE-4.md](STAGE-4.md).

## 2. Команды и эффекты

Полная грамматика и семантика — в [STAGE-2-CONTRACT.md](STAGE-2-CONTRACT.md#3-грамматика-новых-команд-и-эффекты).

**Red Team:** `nmap`, `hydra`, `sqlmap`, `exploit`, `ssh`, `chisel`, `linpeas`,
`sudo`, `exfil`, `shred`, `rm`, `dd`, `forkbomb`. **Blue Team:** `tcpdump`,
`iptables`, `ufw` (алиас), `ps`, `kill`, `patch`, `honeypot`, `restore`.

Ключевые механики:

* **Reachability/pivoting.** Red может сканировать/атаковать только известные и
  достижимые узлы. Рёбра с `requires_pivot` проходятся лишь из узла, где поднят
  `ssh`/`chisel`-туннель. Взятие foothold раскрывает соседей узла (но не их порты).
* **Foothold → root → exfil.** `hydra`/`exploit` дают `User` (с процессом reverse
  shell), `sudo` — `Root` + backdoor, `exfil` требует Root и существующий файл;
  совпадение с main-целью завершает матч. `exploit` перепроверяет CVE, доступ,
  firewall и honeypot в момент завершения задачи.
* **Защита.** `iptables` ставит правило; SLA-штраф считается только для
  доверенных сетей/бизнес-портов. Точечный DROP по IP атакующего бесплатен и
  блокирует соответствующие Red-действия. `tcpdump` раскрывает Forensic-логи и
  учит Blue IP атакующего; `known_attackers` доступен Blue AI. `patch` закрывает
  CVE сервиса за `patch_seconds`. `kill -9` убирает reverse shell, но не root/
  backdoor. `honeypot` даёт критический SIEM-лог с IP и сигнатурой при атаке.
* **Restore.** 45 секунд, статус `Restoring` на старте, `Node.restore`; при
  завершении: backdoors без `--clean-backdoors` возвращают доступ Red
  (`Compromised`), с очисткой — `Online` и доступ снят. Целостность возвращает вес
  узла, SLA-урон остаётся.
* **Целостность.** `integrity = max(0, outage_integrity() − sla_damage)`;
  `outage_integrity()` уже равен `100 − веса упавших/восстанавливающихся узлов`.
  SLA копится в милли-пунктах: `rate × ms`, 60 000 = 1 п.п., остаток сохраняется.
* **Победа.** main-цель → `Red/MainObjectiveCompleted`; целостность 0 →
  `Red/IntegrityDepleted`; таймер 0 при целостности >0 → `Blue/TimeExpired`.

## 3. `rvb-live::MatchEngine`

```rust
MatchEngine::new(state)                     // фаза сохраняется
MatchEngine::new_solo(human_team, difficulty) // Lobby, AI у противоположной стороны
MatchEngine::new_ai_match(red_diff, blue_diff)
engine.start_match();                        // Lobby -> Running
engine.submit_command(team, "nmap -sS -T1 10.0.0.1")
engine.advance(200);                         // тик; AI, очередь, эффекты, SLA, победа
engine.view_for(team)                        // только team-filtered GameView
```

* **Планировщик.** Задачи Running резервируют `ResourceDemand` в
  `PlayerResources` (CPU 100%, RAM, канал). Очередь строго FIFO: голова стартует,
  когда её полный запрос помещается; следующие не перескакивают. При завершении
  резервы освобождаются, применяются эффект и логи.
* **Время.** Внутренний шаг 100 мс; остаток копится. `advance` игнорирует Lobby и
  Finished. Задачи после финиша отклоняются.
* **AI.** `rvb_live::ai::{RedAi, BlueAi}`; `poll(&GameView) -> Option<String>`
  раз в тик, не более одной команды; ошибки и успешные отправки возвращаются в
  бота (`on_command_error`/`on_submitted`) для смены тактики. `GameState` в AI не
  передаётся. Включение: `enable_ai(team, difficulty)` / `set_ai`.

### Поведение ботов

* **Red (AI 2.0):** nmap с `--script=vuln` по сфокусированному списку
  CVE/админ-портов (Intern `-sT -T4`, Specialist `-sS -sV -T3`, Apt `-sS -T2`) →
  `exploit` известной CVE или `hydra` → `chisel` на pivot-ребре пути → следующий
  узел → `sudo` → `linpeas` → `exfil`. Диверсия: SMTP-брутфорс `mail-relay` у
  Intern (`-t 64`) и Specialist (`-t 16`); Apt тише и без диверсии.
  `DisruptNode`-диверсия запускается только для узла не на пути к цели.
  **Адаптивность:** Red читает собственный RedConsole и запоминает узлы с DROP/
  honeypot (больше не повторяет туда foothold); после kill/clean-restore меняет
  exploit на `--payload persistence`; при восстановлении узла Blue выжидает
  40 с и переподнимает pivot к финализации 45-секундного restore.
* **Blue:** строит картину из `view.logs` + `known_attackers`; точечно блокирует
  IP атакующего на поражённом узле (`/32`, без trusted-сетей и SLA); убивает
  reverse shell; восстанавливает Down, затем Compromised (clean-backdoors у
  Specialist/Apt, Intern сначала без очистки); патчит CVE (Apt — проактивно,
  Specialist — атакованные/периметр, Intern — только увиденные); Apt/Specialist
  периодически запускают `tcpdump`. **Intern — alert-driven:** тихую компромиссию
  без SIEM/раскрытых forensic-следов, известного IP атакующего или видимого
  backdoor он не замечает; Specialist/Apt дополнительно реагируют на сам статус
  Compromised. Интервал опроса Blue: Apt 0.5 с, Specialist 1 с, Intern 9 с.
* **Замеры (тесты `tests/ai.rs` и AI 2.0):** Red против пассивного Blue завершает
  main за **132.1 с** (Intern), **268.1 с** (Specialist), **297.1 с** (Apt) при
  целостности 100. Реакция Blue на шумный T4-скан: Apt ≈ Specialist ≈ **2.1 с**,
  Intern ≈ **9.1 с**. AI-vs-AI: все 9 пар доходят до `Finished`; **Apt Red
  побеждает Intern Blue** (`Red/MainObjectiveCompleted`, **297.1 с**, integrity 100,
  14 Red / 2 Blue job, 0 firewall-правил, 0 известных атакующих, 2 pivot) — честная
  тихая цепочка; остальные 8 пар — `Blue/TimeExpired`. Intern/Intern детерминирован
  побайтно. Новые тесты: `apt_red_beats_intern_blue_with_stealth_and_a_clean_main_objective`,
  `intern_blue_is_alert_driven_for_silent_compromises`,
  `red_ai_switches_to_persistence_after_its_foothold_is_killed`,
  `red_ai_stops_retrying_a_firewall_blocked_node_instead_of_looping` + 2 unit-теста.
* **Баланс:** активный Blue (Specialist/Apt, а также Intern после alert) по-прежнему
  обычно удерживает матч до `Blue/TimeExpired`; Red побеждает пассивного Blue на
  всех сложностях и Intern Blue — на Apt. Solo доступен за обе стороны;
  подробный разбор — [STAGE-4.md](STAGE-4.md).

## 4. WebSocket: `rvb-net`

* `HostSession::start(host_team, state, bind_addr)` — bind `127.0.0.1:0` по
  умолчанию, 7-символьный код комнаты, фоновый поток: принимает одного клиента,
  при валидном `hello` атомарно занимает место, назначает противоположную сторону
  и запускает матч; тикает 200 мс и рассылает каждой стороне только её `GameView`.
* `ClientSession::connect(url, code)` — ждёт `welcome` + первый `snapshot`;
  синхронные `preview`/`submit` с request-id; `shutdown` идемпотентен.
* Протокол: `hello/welcome/lobby_state/snapshot/preview_request/preview_response/
  submit_request/submit_response/ping/pong/goodbye/error`; JSON `type`-tag.
* **Авторитет и изоляция:** `HostSession` доверенный; remote-клиент привязан к
  своей стороне. Запрос с чужой `team` → `team_mismatch`; чужой `GameView` не
  отправляется. Неверный код не занимает место; второй клиент → `room_full`.
  После отключения первого клиента место закрыто (`room_closed`), хост продолжает
  матч; `shutdown` закрывает слушатель и будит ожидающие RPC.
* **Ошибки RPC:** `SessionError` сериализуется как `{code, message, argument?,
  hint?}`; core-коды сохраняются, транспортные — `timeout`, `connection_closed`,
  `transport_error`, `session_not_ready`, `team_mismatch`, `protocol_error`.
* Документация API/протокола: `crates/rvb-net/README.md`.

## 5. Tauri-сессия и проверки

`src-tauri/src/session.rs` — `AppState` с одним активным режимом:

| Команда | Поведение |
|---|---|
| `start_solo(team, difficulty)` | `MatchEngine::new_solo` → `start_match`; фоновый поток тикает `advance`; играет только human-сторона; AI — противоположная |
| `get_game_view(team)` | `Result<GameView,string>`: solo — только human; host — только host team; client — только назначенная сторона; иначе ошибка |
| `preview_command` / `submit_command` | `IpcError {code,message,argument?,hint?}` (core-коды + транспортные строки); preview ничего не меняет |
| `host_game(team)` | Создаёт `GameState` в Lobby, поднимает `HostSession`; `match_ready=false` до подключения клиента |
| `join_game(url, code)` | `ClientSession::connect`; снимки приходят по WS |
| `leave_game()` | Останавливает поток/сессию и возвращает `idle` |
| `get_tutorial_hint(team)` | `TutorialHint`, вычисленный только по `GameView` |

Проверено `cargo test -p rvb-desktop` (10): solo запускается и тикает, Blue-матч
даёт полную карту, host+client синхронизируются через настоящий WebSocket, клиент
отправляет команду хосту, чужая сторона отклоняется, listener останавливается
при выходе. `session::tests::host_and_client_share_one_authoritative_match_over_websocket`.

## 6. Ограничения и заметки

* Нет отмены уже поставленных задач; runtime-состояние `MatchEngine` не
  сериализуется (сохраняется/передаётся только `GameState`/`GameView`).
* SLA-правила действуют до конца матча (команды удаления правила нет); при
  падении узла дренаж активного правила продолжается.
* Blue AI не использует honeypot; Red AI не использует `sqlmap`, `shred`, `dd`,
  `forkbomb` в Iron Harbor — эти команды полностью работают для игрока и покрыты
  тестами эффектов.
* WebSocket — `ws://` на localhost/LAN, без TLS и аккаунтов; предназначен для
  доверенной локальной сети. Tauri-команды local solo/host используют ту же
  авторитетную модель; клиент Tauri не создаёт `GameState`.
* CUA-доступ к окну не выдавался (APP_ACCESS_TIMED_OUT), поэтому UI проверялся
  через WebView2 CDP на собственном embedded debug-билде (см. [STAGE-3.md](STAGE-3.md)).

