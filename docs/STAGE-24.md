# Stage 24 — финальный релиз: behavior-деревья BotProfile, синхронизация документации, новый логотип

> **Исторический снимок.** Отчёт об этапе 24 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

Итерация 31 (21.12.2026). Завершающий релизный этап: описательные паспорта
BotProfile превращены в живые коэффициенты RedAi/BlueAi; README и проектная
документация приведены к реальному состоянию сборки; логотип RED//BLUE заменён
новым знаком во всех местах приложения.

## 1. BotProfile → behavior-деревья (rvb-live/src/ai.rs)

`RedAi::new(difficulty)` / `BlueAi::new(difficulty)` теперь создают профиль
через `BotProfile::for_difficulty(team, difficulty)`; добавлены `with_profile()`
и `profile()`. Поля паспорта читаются в решениях:

| Профиль | noise_tolerance | bluff | persistence | paranoia | Ключевые tool_weights |
|---|---:|---:|---:|---:|---|
| Script-Bot v4 (Red Intern) | 90 | 10 | 15 | 10 | nmap 90, hydra 65, exploit 45, exfil 30 |
| LockBit-Sim (Red Specialist) | 50 | 35 | 65 | 50 | dd 80, forkbomb 70, exfil 70, nmap 60 |
| APT-41 (Red Apt) | 15 | 85 | 90 | 75 | exfil 90, shred 85, ssh 75, exploit 65 |
| Дежурный L1 (Blue Intern) | 75 | 10 | 20 | 85 | ps 55, kill 45, iptables 35, patch 25, restore 20 |
| Параноик (Blue Specialist) | 40 | 20 | 55 | 15 | iptables 85, kill 75, patch 65, restore 55 |
| Threat Hunter (Blue Apt) | 25 | 15 | 80 | 50 | tcpdump 90, sessions 85, revoke 85, ps 85, honeypot 80, restore 75 |

### Red Team

* **Script-Bot v4 (Intern):** `noise_tolerance=90` → `nmap -sT ... -T4`, hydra
  `-t 64`; `persistence_priority=15` → после kill всегда `reverse_shell` (бэкдор
  не ставит); `bluff_probability=10` → никогда не делает `shred --spoof-ip`;
  `tool_weights` без dd/forkbomb → саботаж не запускает. Существующий шумный
  SMTP-взрыв (hydra -t 64 -s 25) сохранён как часть его высокошумного почерка и
  проверяется старым тестом; это не bluff-подмена следов.
* **LockBit-Sim (Specialist):** `noise_tolerance=50` → T3/hydra-16;
  `persistence_priority=65` → после потери foothold `--payload persistence`;
  при доступе User на второстепенном DMZ-узле вне главного пути (`mail-relay`
  и т.п.) `sabotage_candidate` выбирает dd (вес 80) или forkbomb (70) и бьёт
  только его, не трогая main target и узлы пути. Один удар на узел
  (`sabotage_done`), успех фиксируется по NodeStatus::Down. Главная цель
  продолжается; квитанция dd — каноническая `dd if=/dev/zero of=/dev/sda bs=1M`.
* **APT-41 (Apt):** `noise_tolerance=15` → T2/hydra-2; `persistence_priority=90`
  → persistence после kill + существующий timed re-pivot (RESTORE_RETRY_LEAD_MS);
  `bluff_probability=85`, shred 85 → после `linpeas` на web-public `shred -u
  /var/log/nginx/access.log ... --spoof-ip 192.168.1.20` (ложный Warning на
  соседний внутренний узел).
  * **Документальная разведка:** `apt_intel_exfil_candidate` на Root-узле DMZ
    выбирает только актуально выглядящие документы (topology/ansible/handover/
    inventory; .old/legacy/draft/migration/2023/2024 игнорируются), делает
    exfil в Заметки; `apt_intel_root_candidate` поднимает sudo на DMZ только
    после сопротивления Blue (kill/block/restore), чтобы пассивный baseline
    остался прежним и старые тесты не ломались.
  * **Blind Targeting:** `intel_strike_pairs()` разбирает строки успешно
    выгруженных документов, где на одной строке есть IPv4 и CVE; для пары
    формируется `exploit --cve ... --rhost <ip> --payload reverse_shell` без
    предварительного nmap. Уже известные узлы с access User пропускаются;
    повторы — в `blind_attempted`. Ответ на CVE/условия — через существующий
    `resolve_red_target_blind`/`red_intel_mentions_cve` (Stage 23).

### Blue Team

* **Дежурный L1 (Intern, paranoia 85):** просыпается только по Critical SIEM,
  известному атакующему (`known_attackers`) или видимому backdoor; Warning-only
  улика/spoof/скан подрядчика игнорируются. В `tool_weights` нет tcpdump,
  sessions, revoke, honeypot — не использует. Патчит только атакованные узлы
  (порог ≥70). Обычный restore → при неудаче --clean-backdoors (старое поведение).
* **Параноик (Specialist, paranoia 15):** `active_evidence_suspects()` (активные
  Evidence/Incident, не retracted/FalsePositive) — немедленный `iptables DROP`
  по первому подозрению на gateway, **без tcpdump**. Включает внутренний
  fake-IP из `shred --spoof-ip` и доверенный IP подрядчика (`is_contractor`),
  что даёт self-inflicted SLA и делает характер тактически уязвимым. Прямое
  kill подозрительных процессов, обычный/clean restore по существующей логике;
  патч Edge/DMZ/атакованных (порог ≤30).
* **Threat Hunter (Apt, paranoia 50):** активные подозрения:
  * доверенный/подрядчиковый IP игнорируется (распознаёт легитимный скан);
  * внутренний IP (входит в node_ips) сначала проверяется `tcpdump -i any -n
    --node <узел>`; CounterProof ретрактит spoof-evidence и переводит инцидент в
    FalsePositive — фейковый IP не банится; повторного tcpdump нет
    (`spoof_checks`);
  * при suspicious-процессах/backdoor: `sessions --node` → `revoke --node
    --session <pid>` для каждого подозрительного PID (warning/backdoor-
    подсказки от sessions) → `restore --node --clean-backdoors`; kill не
    используется как первый шаг (kill остаётся fallback для прочих профилей);
  * при затяжной атаке (now ≥ 60 с и есть seen_attacked/инциденты) — один
    `honeypot --deploy --port <2222|8080|8443|9001> --fake-service ... --node
    <DMZ Online-узел со свободным портом>`;
  * форензика: proactive tcpdump при весе ≥60 и отсутствии атакующего/алертов;
    патчит все узлы (50 — сбалансированный порог).
* **Совместимость тумана:** Evidence-зависимые профили проявляются в Standard
  fog (где существует слой улик). В обычном Solo с человеком-Red Blue AI, как
  и раньше, остаётся в Training (инвариант Stage 16); в тестах Stage 24 Blue
  Standard задаётся явно. Stage 16-инвариант «human Red always leaves Blue AI in
  Training» не изменён.

### Синхронизация лобби/паспортов

* `BotProfile.summary` для всех шести паспортов переписаны под реальные действия
  (T4/T2, persistence, dd/forkbomb, spoof-log/заметки, Critical-only L1,
  gullible Параноик, tcpdump/sessions/honeypot Threat Hunter).
* `src/lib/labels.ts` BOT_PASSPORT (числа + summary) синхронизирован с backend;
  `LobbyModal` больше не пишет «пассивный портрет / параметры не управляют AI»:
  вместо этого «живой паспорт поведения… сырые числа скрыты».

## 2. Тесты и проверка

* **378 тестов, 0 failed:** core 166, live 159, net 27, desktop 26. Новый
  `crates/rvb-live/tests/stage24_bot_profiles.rs` — 10 тестов:
  1. passport values/summaries соответствуют поведению;
  2. Intern: T4/hydra-64, без spoof/shred/dd/forkbomb;
  3. Specialist: dd-саботаж доступного mail-relay, не трогает web-public;
  4. APT: пассивный spoof-log; seeded Root+intel → exfil → blind exploit db-internal
     из пары CVE/IP заметки (без nmap db-internal между ними);
  5. Параноик: банит fake 192.168.1.50 без tcpdump;
  6. Threat Hunter: tcpdump --node db-internal → spoof retracted → fake не забанен;
  7. Threat Hunter: sessions → revoke → restore --clean-backdoors, без kill -9;
  8. Threat Hunter: honeypot на DMZ при затяжной атаке;
  9. Intern Blue игнорирует Warning spoof (никаких Blue jobs);
  10. Intern Red после kill не переходит на persistence (повторное восстановление доступа через hydra/reverse_shell).
* `cargo fmt --all -- --check` и `cargo clippy --workspace --all-targets -- -D
  warnings` чисты; все прежние AI-тесты (16) и кампания/сеть/desktop проходят без
  изменения ожиданий.
* `npm run build` — 69 модулей; eager JS 929.2 КБ / 254.5 КБ gzip (index
  380.69/104.08, react 219.76/68.63, state 0.35/0.25, xterm 328.41/81.52),
  CSS 71.7/14.7; PNG логотипа 50.75 КБ; ленивые файлы – 2.68/1.35, 15.55/4.97,
  28.20/7.10 КБ; text-[Npx] <10 = 0 (626 inline-объявлений).
* `npx tauri build --debug --no-bundle` — финальный debug exe **22 943 232 Б**,
  21.12.2026 22:30:55, SHA-256
  **87007E2B455ACEA0010973A29308039A979343849B49F4E9CE489475C945C303**;
  копия в `%LOCALAPPDATA%\RvB\runtime\rvb-desktop.exe` совпадает.
  `npm run smoke:network` — PASS на финальной сборке (24 проверки, без JS-исключений).
* **Установщик (release, NSIS):** `npx tauri build` с release-профилем
  (`opt-level="s"`, `lto="thin"`, `codegen-units=1`, `strip="symbols"`,
  `panic="abort"`) и `bundle.targets=["nsis"]`: release exe **6 277 120 Б**
  (SHA-256 `18E661CED388DC5DE889102DB30F12440ACFC79AB756F42E3F820079706E66A4`),
  NSIS-установщик **3 958 732 Б / 3,78 МиБ** (SHA-256
  `9E61AC2FA58E602F31F7D783CF2A4B92B8ACC261DD019A12EEA6DD8D9995B3B5`),
  currentUser (`%LOCALAPPDATA%\RvB Console`), RU/EN, LZMA-solid,
  embedBootstrapper WebView2, ярлык «RED BLUE». Артефакты — в
  `release/RVB-Console_0.1.0_x64-setup.exe`, `release/rvb-desktop.exe`,
  `release/SHA256SUMS.txt`, `release/README.txt`. Release exe прошёл
  `npm run smoke:network -- --exe=release/rvb-desktop.exe` (PASS).
  Установщик не подписан — возможен SmartScreen «Неизвестный издатель»;
  тихая установка `/S` (в нашем тесте её остановил системный SmartScreen).
  **Актуальные артефакты после Stage 27:** exe **6 476 800 Б** (SHA-256
  `A1732C7781EC317870B3023430B4137CD0E916083A2E2D0BD3F5830068B524AD`),
  установщик **3 997 268 Б** (SHA-256
  `A6448D74274A24E5AA3EF8E6287EF7C2FD6943E4B5D68A78E0965F678A380E08`);
  debug exe **23 589 376 Б** (SHA-256
  `84A5F3650B85E15DDF2B973F9C09C63D4579CD24BC9CA5C6BC5C59EB013AEA09`).
  Изменения и проверка — [STAGE-25.md](STAGE-25.md), [STAGE-26.md](STAGE-26.md), [STAGE-27.md](STAGE-27.md).
* CDP (изолированный профиль): в DOM 3 изображения `red-blue-logo-*.png` с
  naturalWidth=256, favicon `/red-blue-logo.png`, новые лобби-тексты;
  старые «пассивный портрет» отсутствуют. Временный CDP-профиль остановлен и
  удалён; rvb-процессов после проверок нет.

## 3. Логотип

* Исходник — присланный знак RED//BLUE 1254×1254 (тёмный квадрат, красная R и
  синяя B с косой чертой, угловые скобки).
* `src-tauri/app-icon.png` заменён; `npx tauri icon src-tauri/app-icon.png -o
  src-tauri/icons` перегенерировал `icon.png`, `icon.ico`, `icon.icns`,
  `32x32/64x64/128x128/128x128@2x`, все Windows Square*/StoreLogo и мобильные
  наборы iOS/Android.
* Веб: `src/assets/red-blue-logo.png` (256×256, 50.75 КБ) используется
  компонентом `BrandMark` (HUD, лобби, таскбар) как `<img>` с фиксированным
  размером; `public/red-blue-logo.png` (64×64) — favicon `index.html`;
  `docs/screenshots/red-blue-logo.png` — для документации.
* Прежний inline SVG split-chevron удалён; старые иконки нигде не остались.

## 4. Синхронизация README и docs

* `README.md`: новый статус финального релиза; добавлено оглавление документации
  (все 32 md); описаны 4 режима (кампания 12+3, Solo/Blueprint с FogMode и
  паспортами, Полигон 1–8 узлов/3 пресета/save/Red⇄Blue без таймера, Host/Join
  Standard fog); 23 утилиты (13 Red + 10 Blue, включая sessions/revoke и
  shred --spoof-ip); Stage 10–16 механики (Синий туман, инциденты/подрядчик,
  containment 40 с, IntegrityLedger + Split Rating 55/25/20, документальная
  разведка exfil→Заметки + Blind Targeting, логотип); убраны 21/21, 75/25,
  «полная карта Blue», «описательные BotProfile» и прочие устаревшие тезисы.
* `docs/STAGE-16.md`: обновлены лобби-пассажи (живой паспорт вместо пассивного),
  список оставшегося (BotProfile снят), добавлен раздел 7 «Финальный релиз
  Stage 24 — актуализация STAGE-16».
* `docs/CAMPAIGN.md`: 23 утилиты; добавлены строки sessions/revoke (бонус
  «Личность», 3 миссии) и пояснение про 13 Red + 10 Blue; прогресс базовой
  кампании 12/21 не изменён.
* `docs/ARCHITECTURE.md`: 23 утилиты в описании ToolId/ops и кампании, обновлены
  метрики, дерево docs, ссылки; добавлен раздел Stage 24.
* `docs/ENTRY-AUDIT.md`: статус Stage 24 и запись «Снято финальным релизом»
  (BotProfile, документация, Blue-карта).
* `docs/STAGE-24.md` — этот отчёт; всего 32 md-файла (README + 31 в docs/).

## 5. Границы релиза

* `sqlmap` по-прежнему не используется ИИ (только человеком); emergency air-gap
  и canary — ручные Blue-инструменты; Blue AI не ставит canary.
* Gullibility Параноика к spoof-log и подрядчику требует Standard fog (слой
  Evidence); при Blue AI в Training этих улик нет. Инвариант Stage 16 (human-Red
  Solo → Blue AI Training) сохранён ради обратной совместимости.
* APT-41 сам поднимает Root/intel-exfil на DMZ только после сопротивления Blue;
  в сценариях с уже выданным Root (или после kill/restore/block) exfil и Blind
  Targeting работают; в пассивном baseline сохраняется прежняя тихая цепочка.
* LockBit-Sim саботирует только уже доступный второстепенный DMZ-узел вне
  главного пути (не создаёт новый foothold ради саботажа).
* Старые исторические STAGE-1…STAGE-23 остаются отчётами своего времени;
  актуальную сводку задают README, STAGE-16 (раздел 7), CAMPAIGN, ARCHITECTURE и
  этот файл. Временные файлы сборки/восстановления удалены; runtime-копия
  финального exe сохранена.
