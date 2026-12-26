# STAGE-5 — Сюжетный режим, Этап 1

> **Исторический снимок.** Отчёт об этапе 5 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

> Исторический отчёт: на момент Этапа 1 были доступны только R1/B1. Сейчас
> реализованы все 12 миссий, фоновый трафик, man-страницы, черновики
> Конструктора и автопрокрутка SIEM — актуальное состояние и цифры в
> [STAGE-6.md](STAGE-6.md), [STAGE-7.md](STAGE-7.md) и [CAMPAIGN.md](CAMPAIGN.md).

**Статус на момент итерации:** Этап 1 сюжетного режима реализован и проверен. Добавлены модель
кампании в rvb-core, прогрессия/сюжетные логи в rvb-live, кураторские подсказки
в src-tauri, две полные миссии (R1, B1) и UI кампании в лобби/Конструкторе/
Objectives/ResultOverlay. R2–R6 и B2–B6 — Этап 2, в этой сборке их нет.

Сюжетная библия, распределение всех 21 утилит по 12 миссиям и описание механики —
[CAMPAIGN.md](CAMPAIGN.md).

## 1. Что сделано

### rvb-core

* Новый модуль model/campaign.rs: CampaignBranch, CampaignMeta, CampaignState,
  CampaignMissionInfo, campaign_catalog(), campaign_definitions(),
  campaign_scenario(id); константы CAMPAIGN_R1_ID, CAMPAIGN_B1_ID.
* ScenarioDefinition.campaign: Option<CampaignMeta> (serde default; у обычного
  iron-harbor отсутствует). Поля: branch, mission_number, code, operation_title,
  curator, briefing, debrief, unlocked_tools, required_tools, new_tools,
  initial_known_nodes, opponent.
* Валидация CampaignMeta: код = префикс ветки + номер; только утилиты своей
  стороны; required ⊆ unlocked, new ⊆ required, без дублей; briefing/debrief/
  curator непустые; initial_known_nodes существуют. Для кампанейских сценариев
  допускается 0..2 ложных целей (R1 — 0); обычные сценарии по-прежнему требуют
  ровно 2.
* GameState.campaign: Option<CampaignState>; GameView.campaign — flat-объект
  (+ used_tools, recon_done). initial_known_nodes добавляются Red при старте.
  GameState::is_tool_unlocked(team, tool) ограничивает только сторону оператора.
* Новый CommandErrorCode::ToolNotUnlocked (tool_not_unlocked). plan_command /
  plan_parsed проверяют открытость; raw-программа ufw проверяется отдельно до
  нормализации AST в iptables (алиас нельзя применить без явного открытия).
* ObjectiveKind::ReconTargets { nodes, max_noise } — main-цель R1; добавлена в
  is_main_objective и валидацию (непустой список, существующие узлы с открытым
  TCP-сервисом и CVE, max_noise ≤ 100).
* Сценарии scenarios/campaign/r1-external-contour.json и
  b1-perimeter-under-fire.json (полные 7-узловые сценарии на базе Iron Harbor;
  R1: 600 с, 2 стартовых известных узла, 0 диверсий; B1: 600 с, 2 диверсии).
* tests/campaign.rs — 6 тестов: каталог не содержит топологии/скрытых целей;
  валидация сценариев и обратная совместимость обычного Iron Harbor; gating
  только оператора; raw ufw; невалидные tool-списки; flat GameView.

### rvb-live

* MatchEngine.requested_tools: job_id → исходная программа. Завершение
  задачи операторской стороны засчитывает used_tools; ufw становится used_tools
  = ufw при job.tool = Iptables.
* record_campaign_progress(): first-use любой утилиты → сюжетная реплика
  куратора; первое закрытие всех required_tools → реплика об освоении; задачи
  AI-противника в прогресс не идут; у Red-реплик visibility = RedConsole, у
  Blue — SIEM/System/source=curator; IP-адресов в репликах нет.
* Тихий recon: после эффекта ScanPorts (service_detection && vulnerability_script,
  job.noise_score ≤ max_noise) узлы попадают в recon_done; когда закрыты все
  узлы ReconTargets, main-цель становится Completed → Red побеждает
  (MainObjectiveCompleted).
* tests/campaign.rs — 3 теста: R1 тихая разведка → победа и сюжетные логи
  (в реальных UI-прогонах 44.8 с и 53.9 с — оба до таймера); шумный скан
  (T4) не закрывает recon; B1 iptables + ufw на gateway/web-public → победа
  Blue/TimeExpired, integrity 100, used_tools = [iptables, ufw].

### src-tauri

* SessionMode::Campaign; SoloRuntime.campaign; start_campaign(scenario_id)
  загружает сценарий, определяет сторону/сложность из CampaignMeta, запускает
  локальный MatchEngine с AI-противником, тик 100 мс; общая сессия прав
  (view_for/preview/submit только своя сторона). start_solo не изменён по
  поведению (общий helper start_local_vs_ai).
* Команды get_campaign_catalog() -> Vec<CampaignMissionInfo> (без топологии) и
  start_campaign(scenario_id) -> SessionInfo; зарегистрированы в lib.rs.
* hints.rs: кураторский режим при view.campaign:
  - завершённый матч → «миссия освоена» / «не освоена» с недостающими tools;
  - недостающий required_tool → синтаксис/назначение/пример, заголовок
    «Куратор: …» / «Руководитель SOC: …»;
  - R1 после nmap → следующий узел ReconTargets и напоминание о шуме ≤ 59;
  - после required шагов → обычный наставник только с открытой утилитой, иначе
    безопасная сводка;
  - учебные тексты и примеры для всех 21 ToolId; контекстные примеры для
    nmap/iptables/ufw (текущий узел, известный атакующий только после раскрытия).
* 6 новых тестов: 3 session (R1/B1 старт/гейтинг/подсказки, неизвестный id) и
  3 hints (R1 переход к web-public, B1 iptables→ufw, mastered/incomplete).

### UI

* src/lib/types.ts, ipc.ts, labels.ts: кампания, SessionMode.campaign,
  CampaignMeta/State/Info, ObjectiveKind.recon_targets, tool_not_unlocked,
  getCampaignCatalog/startCampaign.
* LobbyModal: вкладка «КАМПАНИЯ», ветки RED/BLUE, карточки миссий, брифинг
  куратора, [NEW], список новых/обязательных/открытых утилит, сложность AI,
  «НАЧАТЬ МИССИЮ · R1/B1».
* store/CommandBuilder/completion/TerminalWindow: фильтр по unlocked_tools,
  бейджи [NEW], Tab/help не предлагают закрытые утилиты, кампанейские
  Session/Result-лейблы; rematch поддерживает startCampaign; localStorage
  rvb.campaign.v1 (completed).
* ObjectivesWindow: блок «КАМПАНИЯ · R1 · КУРАТОР», брифинг, чек-лист required
  tools (NEW/ПРИМЕНЕНО), прогресс ReconTargets (gateway/web-public, шум ≤ 59).
* ResultOverlay: «МИССИЯ R1 ОСВОЕНА», дебриф, шаги 1/1; для recon-победы
  нейтральная причина «Разведка контура завершена: главная цель миссии
  выполнена»; при нехватке required — «не освоена»; hint обновляется на шаг 100.

### Документация и скриншоты

* docs/CAMPAIGN.md — концепция, 12 миссий, покрытие 21 утилит, механика.
* docs/STAGE-5.md (этот файл); обновлены README, ARCHITECTURE.
* docs/screenshots/stage5-campaign-lobby.png — кампания, R1 «ОСВОЕНО»;
  stage5-campaign-b1.png — B1 после iptables+ufw; stage5-campaign-r1-result.png —
  финальный результат R1 с исправленным текстом и шагом 100.

## 2. Проверка

* cargo test --workspace — **274 passed, 0 failed**:
  rvb-core 144 (138 + 6 campaign), rvb-live 89 (86 + 3), rvb-net 25, Tauri 16
  (10 + 6).
* cargo clippy --workspace --all-targets -- -D warnings — чисто;
  cargo fmt --all -- --check — чисто.
* npm run build — exit 0; 58 modules; eager JS 768.5 КБ / 210.9 КБ gzip, CSS
  64.4 КБ / 13.5 КБ gzip (кампания добавила ~19 КБ JS); lazy chunks
  Objectives/Operations/Notes.
* npm run smoke:network — **24/24** после UI кампании (solo/host/join не
  сломаны, lazy-чанки в embedded работают).
* Реальный campaign CDP-smoke (embedded exe, чистый профиль):
  - R1 из вкладки «КАМПАНИЯ»: SessionInfo mode=campaign/red/intern; 2 известных
    узла; Конструктор 1/1 — только nmap [NEW]; hint шаг 10 «Куратор: nmap: тихая
    разведка»; hydra из терминала → отказ tool_not_unlocked; Tab: hy не
    дополняется, nm → nmap; скан gateway (noise 40) → used_tools=[nmap],
    recon_done=[gateway], Objectives 1/2, сюжетные реплики; hint шаг 21 →
    web-public; скан web-public → победа Red/MainObjectiveCompleted (44.8 с),
    overlay «МИССИЯ R1 ОСВОЕНА», причина «Разведка контура завершена…»,
    hint шаг 100, localStorage rvb.campaign.v1 = completed:[R1]; в лобби R1
    помечен «ОСВОЕНО»; JS-исключений 0.
  - B1 из вкладки «КАМПАНИЯ»: mode=campaign/blue/intern; 7 узлов;
    unlocked/required=[iptables,ufw]; hint шаг 10 «Руководитель SOC: iptables»
    (example null до раскрытия IP); после SIEM-алерта hint даёт конкретный
    пример на gateway; iptables из терминала → used_tools=[iptables], firewall
    rule 1, сюжетная реплика; hint шаг 11 «алиас ufw»; ufw из терминала →
    used_tools=[iptables,ufw], firewall rules 2, hint шаг 90; сюжетные логи
    видны в SIEM. Победа Blue/TimeExpired с integrity 100 и освоением обеих
    утилит подтверждена engine-тестом (реальные 600 с в UI не выжидались).
* Найдены и исправлены в UI: (1) причина MainObjectiveCompleted показывала
  «данные эксфильтрированы» для recon-миссии → нейтральный текст кампании;
  (2) карточка наставника не обновлялась на результате → теперь шаг 100.
  Оба исправления перепроверены на финальном exe.
* Финальный embedded exe: **20 134 912 B**, 22:39:10. Временные профили,
  процессы, порты и тестовые файлы убраны.

## 3. Границы и следующий этап

* В сборке только R1 и B1 (2 из 12 миссий); освоены 3 из 21 утилит (nmap,
  iptables, ufw). Полное покрытие 21 утилиты требует R2–R6/B2–B6 — это Этап 2;
  их JSON-файлов пока нет.
* Последовательное открытие миссий (следующая после освоения предыдущей) не
  включено: по одной миссии на ветку; прогресс освоения уже сохраняется.
* Кампания — локальный solo-режим против AI; HOST/JOIN остаются обычными
  сценариями (в сетевом режиме кампания не заявлена).
* Для будущих миссий required_tools — уже общий механизм; дополнительные
  условия мастерства (patch/honeypot/restore-специфика) при необходимости
  добавляются в engine/helpers на Этапе 2.
* План, сюжет и распределение всех 21 утилит — [CAMPAIGN.md](CAMPAIGN.md).

