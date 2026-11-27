# Работа команды, Git и календарь

Сокращения раскрыты при первом употреблении; [полный словарь терминов](GLOSSARY.md).

## Ответственность подгрупп

| Подгруппа | Основная ответственность | Интеграционная обязанность |
|---|---|---|
| G1 | Локализация, карта, симулятор и датчики | Согласовать состояние робота, системы координат, время и сброс |
| G2 | Геометрическое и обучаемое восприятие | Передать карту препятствий планировщику и контроллеру |
| G3 | Классическое и обучаемое планирование | Согласовать путь, отмену задачи и перепланирование |
| G4 | Классическое и обучаемое управление, безопасность | Обеспечить защитную остановку и обратную связь о движении |
| G5 | Миссии и диспетчеризация | Передать события заявок, интерфейсы запуска/отмены и метрики миссии |
| [G6](../projects/06_integration.md) | Общая сборка, системные испытания и приёмка | Объединить компоненты, автоматизировать сценарии, подготовить матрицу требований и общую защиту |

Обязанности распределяются внутри каждой группы. Участники G1–G5 должны понимать оба метода своего подпроекта, участники G6 — устройство и проверки общей системы. Все участвуют в интеграции. Координацию ведёт G6 совместно с владельцами компонентов; запуск системы и диагностика должны быть доступны всей команде.

## Milestones на 14 недель

| Неделя | Результат и критерий готовности |
|---|---|
| 1 | Команды, research questions, literature review, clone/build starter, учёт доступных CPU (Central Processing Unit — центральный процессор)/GPU (Graphics Processing Unit — графический процессор) |
| 2 | Freeze интерфейсов v1, simulator choice, sensors/limits, split и scenario manifests, budget на обучение |
| 3–4 | Robot/sensors + все classical stubs заменены рабочими методами; первая C0 доставка; CI (Continuous Integration — непрерывная интеграция; автоматическая сборка и проверки) и replay |
| 5–6 | Устойчивый C0, train data, correctness tests, baseline metrics; никаких ожиданий готовности чужой модели |
| 7–8 | Все пять learned variants работают из C++; model cards и первые isolated comparisons |
| 9–10 | C1…C6, fault tests, полный reset, profiler; freeze dataset/model selection по validation |
| 11 | Code/config freeze, final benchmark rehearsal, capacity check; smoke не считается итоговым экспериментом |
| 12 | Final 560 system runs, isolated comparisons и training-seed evaluation; только documented reruns |
| 13 | Analysis, CI (Confidence Interval — доверительный интервал)/effect sizes, failure cases, five reports + integration draft, воспроизведение другой группой |
| 14 | Release, демонстрация C0/C6, fault demo и индивидуальная защита |

Объём работы и расписание преподаватель согласует с группами до старта. Время GPU и длительность прогонов резервируются заранее. Дополнительные архитектуры/симуляторы допустимы только после выполнения core requirements.

## Git-процесс

- Один общий репозиторий с пакетами `capstone_localization`, `capstone_perception`, `capstone_planning`, `capstone_control`, `capstone_safety`, `capstone_mission`, `capstone_benchmark`. В starter существует только `capstone_bringup`; остальные пакеты создают группы.
- Branch `gN/issue-description`, короткие PR (Pull Request — запрос на включение изменений в репозиторий) в `main`. Один review внутри группы; для интерфейса — review группы-потребителя. В PR: задача, изменения, проверки, reproduction command и связанные issues.
- Issues имеют group, milestone и owner. Чисто документальная правка не требует симуляции, но изменение интерфейса требует contract test.
- Не коммитить bags/checkpoints/secrets/build products. Малые fixtures — с происхождением и лицензией; модели — release assets с SHA256 (Secure Hash Algorithm, 256-bit — алгоритм хеширования с результатом длиной 256 бит).
- Теги: `v0.1-contracts`, `v0.2-classical`, `v0.3-learned`, `v1.0-submission`. Starter публикуется как `v0.1.0-assignment`, чтобы не путать его с результатами студентов.
- Защитить `main` и включить required CI (Continuous Integration — непрерывная интеграция; автоматическая сборка и проверки)/review в настройках при запуске учебной команды. Эти настройки должен включить владелец; наличие текста здесь не означает, что branch protection уже настроен.

## Совместная разработка без блокировок

Каждая группа предоставляет небольшой bag/input fixture и reference outputs. До live integration consumers работают с replay. G1 подготавливает simulator adapter, G4 — safety, G5 — управление миссиями, G6 — общий запуск и исполнитель экспериментов; остальные поставляют свои launch/config и зависимости. На integration meeting показывать один воспроизводимый дефект и его regression check, а не только slides.

Изменение контракта: issue → запись причины/альтернатив/миграции в `docs/adr/` → review producer+consumer → обновление tests → merge. Новый learned method не должен ломать classical path.
