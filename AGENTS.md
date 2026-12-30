# AGENTS.md — FinCore

FinCore — учебный проект по нативной iOS-разработке. Владелец изучает технологии, утверждает требования и передаёт задачи Codex. Дополнительных агентов подключай по указанию владельца.

## Project skills

Respond in Russian. Load the relevant skill for the requested role. A new chat should use the current task, repository state and any learner checkpoint supplied by the owner.

- [$researcher](.agents/skills/researcher/SKILL.md) explores how a process works and how it could work in FinCore before requirements are defined.
- [$analyst](.agents/skills/analyst/SKILL.md) clarifies requirements and acceptance criteria.
- [$developer](.agents/skills/developer/SKILL.md) implements approved tasks and tests them.
- [$teacher](.agents/skills/teacher/SKILL.md) guides the owner through hands-on exercises in FinCore.

Spec Kit CLI installation is separate from repository initialization. The owner has deferred templates and feature documents. Do not run `specify init` or generate those files until requested.

## Перед работой

- Проверь состояние Git. Прочитай относящиеся к задаче документы, действующую спецификацию и существующий код. Сохраняй чужие изменения.
- Сверь цель и границы с [PRODUCT.md](docs/PRODUCT.md) и [MVP.md](docs/MVP.md). Для правил модели и сценария используй [DOMAIN.md](docs/DOMAIN.md), [AS_IS.md](docs/AS_IS.md) и [TO_BE.md](docs/TO_BE.md).
- Сверь статус технологий и архитектурных решений с [TECH_STACK.md](docs/TECH_STACK.md) и [ARCHITECTURE.md). Очерёдность исследований и цели обучения описаны в [ROADMAP.md](docs/ROADMAP.md) и [LEARNING.md](docs/LEARNING.md).
- Указывай противоречия и открытые вопросы. Изменения требований и новые решения утверждает владелец. Используй относительные пути репозитория. Исследовательские заметки в Obsidian служат источником контекста. Меняй их только с разрешения владельца.

## Работа по SDD

Для новой идеи следуй [рабочему процессу](Workflow.md). Исследователь обсуждает алгоритм с разработчиком. После согласования концепции аналитик уточняет требования и готовит план. Реализация требует отдельной команды. Учитель доступен на любом этапе.

- Для каждого изменения используй каталог `specs/NNN-feature-name/`. В `spec.md` опиши сценарии, требования, границы и критерии приёмки. После уточнения и согласования требований подготовь `plan.md` с техническим решением, затрагиваемыми файлами, зависимостями, рисками и проверками, затем `tasks.md` с последовательностью работ.
- В режиме планирования исходники оставляй без изменений. Записывай согласованные Markdown-артефакты по указанию владельца. К реализации переходи по его отдельной команде после утверждения плана. Создание проекта, установка Spec Kit и добавление зависимостей требуют согласования.
- Делай небольшие проверяемые изменения. Сверяй результат со спецификацией. Объясняй владельцу Swift-концепции, назначение файлов, выполненные проверки и ограничения. Указывай, какие сборки и тесты удалось выполнить.

## Данные и Git

- Используй синтетические данные. Исключай из репозитория реальные документы, персональные данные, ключи, токены, локальные `.env`, настройки среды и артефакты сборки.
- Документация, спецификации и код версионируются в одном репозитории. Предоставляй diff для проверки. Выполняй commit и push только по явной команде владельца.
