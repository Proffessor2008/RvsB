# Stage 20 — Согласованность логов exploit: неудачная эксплуатация больше не оставляет «успех» и ложный прогресс

> **Исторический снимок.** Отчёт об этапе 20 на момент его завершения; детали и числа могут не соответствовать версии 0.5.0. Актуальный срез — [README](../README.md), [GAME-OVERVIEW](GAME-OVERVIEW.md) и [HORIZON-4](HORIZON-4.md); навигатор — [карта документации](README.md).<!-- history-banner -->

Итерация 27 (21.12.2026). Исправлено логическое противоречие на 02:24 из
скриншота: успешная строка exploit + следом «не удалось — трафик … заблокирован
межсетевым экраном Blue (DROP)» + куратор «CVE сработала. Foothold получен».

## Причина

<code>plan_exploit</code> строит прогноз на момент постановки в очередь:
RedConsole-строку «exploit: CVE … — payload …: получен foothold User, узел
скомпрометирован», SIEM/forensic-черновики и (для кампании) историю
«CVE сработала. Foothold получен…». Однако <code>finish_job</code> применял
эффекты только в момент завершения задачи. За время выполнения Blue успевает
поставить DROP на порт / пропатчить CVE / air-gap, и <code>effect_exploit</code>
завершается фактом «не удалось — трафик к порту N заблокирован…».

До исправления <code>finish_job</code> сначала безусловно публиковал
<code>plan.logs</code> (оптимистичный «успех» и forensic/SIEM-прогноз), затем
<code>result_logs</code> (фактический отказ), а <code>record_campaign_progress</code>
всё равно засчитывал инструмент: <code>used_tools</code>, обязательный чек-лист,
история куратора и даже победа R2 могли быть засчитаны за провалившийся exploit.
Именно поэтому старый тест R2 «проходил»: Blue AI блокировал порт 22, exploit
фактически проваливался, но кампания всё равно закрывалась.

## Исправление (<code>crates/rvb-live/src/engine.rs</code>, <code>finish_job</code>)

* После применения эффектов определяется <code>exploit_failed</code>:
  <code>plan.tool == ToolId::Exploit</code> и в result_logs нет фактической
  строки <code>«успешно эксплуатирована»</code> (её выдаёт только реальный
  успешный <code>effect_exploit</code>).
* При <code>exploit_failed</code>:
  * <b>все</b> <code>plan.logs</code> подавляются — нет ни «получен foothold»,
    ни «payload 'reverse_shell'», ни сырого forensic «RAW: аномальный запрос»,
    ни ложного SIEM-алерта; остаётся только фактический результат
    (<code>не удалось …</code>; алерт honeypot при ловушке сохраняется);
  * <code>record_campaign_progress</code> не вызывается: инструмент не попадает
    в <code>used_tools</code>, не закрываются обязательные шаги, куратор не
    произносит «CVE сработала», R2 не получает победу по ложному чек-листу;
    запись <code>requested_tools</code> для этого job очищается.
* Успешный exploit работает как раньше: фактические result-логи +
  <code>plan.logs</code> (SIEM/forensic/прогнозная строка) + прогресс кампании.
* Hydra-ловушка (canary) сохраняет прежнюю специальную фильтрацию
  оптимистичной строки.

### Что теперь видно в Red-консоли при блокировке

Только: <code>exploit CVE-2023-44487 на web-public: не удалось — трафик к
порту 443 заблокирован межсетевым экраном Blue (DROP).</code> Без строки
«получен foothold», без RAW/SIEM-следа и без реплики куратора; доступ не
выдаётся, узел остаётся Online.

## Тесты

* Новый <code>crates/rvb-live/tests/stage20_exploit_consistency.rs</code> (2):
  1. <code>blocked_exploit_mid_job_emits_only_failure_not_forecast_success</code>
     — exploit CVE-2023-44487 на web-public запущен, Blue во время задачи
     ставит DROP 443; после завершения: нет доступа, статус Online, есть
     фактический отказ, отсутствуют «payload 'reverse_shell'», «получен
     foothold User», «успешно эксплуатирована», RAW-запись;
     <code>unrevealed_forensic == 0</code>.
  2. <code>failed_required_exploit_does_not_complete_r2_or_trigger_curator_success</code>
     — R2 без AI: sqlmap → nmap → hydra → exploit, Blue ставит DROP 22;
     <code>campaign.has_used(Exploit) == false</code>, <code>used_tools</code>
     не изменился, матч не завершён, среди новых логов нет «CVE сработала»,
     «payload 'reverse_shell'», «получен foothold User», «успешно
     эксплуатирована», «обязательные инструменты миссии R2 применены».
* Существующий <code>r2_required_tools_gate_the_gain_access_victory</code>
  переведён на <code>campaign_engine_without_ai</code>: старый вариант с Blue
  AI маскировал баг (эксплойт блокировался, но засчитывался). Теперь тест
  проверяет именно успешный обязательный exploit без вмешательства AI.
* Итого: <b>354</b> теста (core 161, live 141, net 27, desktop 25) — все
  проходят; <code>cargo fmt --check</code>, <code>clippy -D warnings</code> чисты.
* <code>npm run smoke:network</code> — PASS на финальной сборке.

## Сборка и документы

* Exe: <b>22 126 080 Б</b>, 21.12.2026 19:21:12, SHA-256
  <b>78E911602DF97B5DC61499E92986CDB0BE3ABEF937C67AB88AE8614936A059FC</b>;
  runtime-копия совпадает. UI-сборка не менялась (65 модулей; JS 880.7/240.7
  КБ gzip, CSS 69.4/14.3 КБ).
* Документы: этот файл, README, ARCHITECTURE, ENTRY-AUDIT; 28 md-файлов.
