# Карта источников FinCore

Пути от корня проекта. Выбери строку по роли и при необходимости уточни тему. Проверяй вывод по первоисточнику.

## Роли

- `$teacher` — для следующего упражнения найди тему в `docs/LEARNING.md` и «Ближайшие темы» в `docs/ROADMAP.md`. Для разбора попытки начни с кода ученика.
- `$researcher` — исходный случай в `docs/AS_IS.md`, цель в `docs/TO_BE.md`, текущий отчёт в `research/education-payment-scenario.md`, остальные исследования в `research/README.md`. Для платежей проверь модель и MVP.
- `$analyst` — для первой спецификации начни с `research/fincore-ui.md` и `research/education-payment-scenario.md`. Далее проверь цель в `docs/PRODUCT.md`, границы в `docs/MVP.md`, «Открытые вопросы» в `docs/TO_BE.md`, требования функции в её spec.md.
- `$ui-ux-designer` — начни с `research/fincore-ui.md` и спецификации функции, если она есть. Проверь границы показа в `docs/MVP.md`, маршрут в `docs/TO_BE.md`, состояния в `docs/DOMAIN.md` и примеры расчёта в `research/education-payment-scenario.md`. Для разбора референсов проверь наличие и обезличивание файлов в `docs/screenshots/`.
- `$developer` — для реализации найди утверждённые spec.md, plan.md и tasks.md в `specs/NNN-feature-name/`, затем затронутый код и тесты. Для диагностики начни с ошибки.

## Темы

- Платежи и состояния — «Этапы, которые различает модель» и «Правила модели» в `docs/DOMAIN.md`. Границы — `docs/MVP.md`.
- Стек — `docs/TECH_STACK.md`. Архитектура — `docs/ARCHITECTURE.md`, история решений — `docs/DECISIONS.md`, выбор Swift — `docs/adr/0001-native-ios.md`.
- Процесс и передача между ролями — `Workflow.md`. Порядок исследований — `docs/ROADMAP.md`.

## Obsidian

Только для личного контекста при соседнем расположении репозиториев. При отсутствии заметки укажи пробел. Вакансии дают ориентир для обучения, архивы и диалоги — историю обсуждений. Решения проверяй в FinCore.

- Карта технологий — `../Obsidian/banking, finance/FinCore project/Technology Map.md`
- Вакансии — `../Obsidian/banking, finance/Требования в вакансиях.md`
- Обсуждение Kotlin — `../Obsidian/banking, finance/Dialog with ai/Переходим на Kotlin.md`
- Идея — `../Obsidian/banking, finance/Pet Project/Идея.md`

Обновляй карту при изменении путей, структуры или назначения источников.
