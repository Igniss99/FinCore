# AGENTS.md — FinCore

FinCore — учебный проект по нативной iOS-разработке. Владелец изучает технологии, утверждает требования и передаёт задачи Codex. Дополнительных агентов подключай по указанию владельца.

## Project skills

Respond in Russian. Load the relevant skill for the requested role. A new chat should use the current task, repository state and any learner checkpoint supplied by the owner.

- [$researcher](.agents/skills/researcher/SKILL.md) explores how a process works and how it could work in FinCore before requirements are defined.
- [$analyst](.agents/skills/analyst/SKILL.md) owns business requirements and acceptance criteria in `spec.md`.
- [$ui-ux-designer](.agents/skills/ui-ux-designer/SKILL.md) designs and reviews iOS screens, Figma prototypes and handoffs for SwiftUI.
- [$developer](.agents/skills/developer/SKILL.md) acts as developer and architect, prepares `plan.md` and `tasks.md`, then implements and tests approved work on explicit request.
- [$qa-engineer](.agents/skills/qa-engineer/SKILL.md) reviews acceptance criteria, designs and runs independent manual and automated tests, reports defects and verifies fixes.
- [$teacher](.agents/skills/teacher/SKILL.md) guides the owner through hands-on exercises in FinCore.

Spec Kit CLI installation is separate from repository initialization. The owner has deferred templates and feature documents. Do not run `specify init` or generate those files until requested.

## Перед работой

- Проверь состояние Git. Прочитай относящиеся к задаче документы, действующую спецификацию и существующий код. Сохраняй чужие изменения.
- Для любой роли начни с вопроса и известных источников. Если нужно выбрать документы, найди строку роли или темы в [карте источников](research/agent-map.md). Если путь уже известен, переходи сразу к нему.
- Читай нужные разделы по заголовку или ключевым словам. Расширяй контекст при пробелах и противоречиях. Сохраняй обязательные проверки роли. Не перечитывай неизменённые фрагменты, доступные в чате.
- Указывай противоречия и открытые вопросы. Изменения требований и новые решения утверждает владелец. Используй относительные пути репозитория. Исследовательские заметки в Obsidian служат источником контекста. Меняй их только с разрешения владельца.

## Работа по SDD

Для новой идеи следуй [рабочему процессу](Workflow.md). Исследователь обсуждает алгоритм с разработчиком. После согласования концепции аналитик уточняет требования. За архитектуру и техническое планирование отвечает $developer. Реализация требует отдельной команды. Учитель доступен на любом этапе.

- Для каждого изменения используй каталог `specs/NNN-feature-name/`. В `spec.md` $analyst описывает сценарии, требования, границы и критерии приёмки. После согласования требований $developer готовит `plan.md` с техническим решением, затрагиваемыми файлами, зависимостями, рисками и проверками, затем `tasks.md` с последовательностью работ.
- $developer отвечает за модульные тесты и проверки реализации. $qa-engineer независимо проверяет сценарии приёмки и регрессию. По поручению владельца в каталоге функции оформляет `test-cases.md` и `test-report.md`. Решение о приёмке принимает владелец.
- В режиме планирования исходники оставляй без изменений. Записывай согласованные Markdown-артефакты по указанию владельца. К реализации переходи по его отдельной команде после утверждения плана. Создание проекта, установка Spec Kit и добавление зависимостей требуют согласования.
- Делай небольшие проверяемые изменения. Сверяй результат со спецификацией. Объясняй владельцу Swift-концепции, назначение файлов, выполненные проверки и ограничения. Указывай, какие сборки и тесты удалось выполнить.

## Данные и Git

- Используй синтетические данные. Исключай из репозитория реальные документы, персональные данные, ключи, токены, локальные `.env`, настройки среды и артефакты сборки.
- Документация, спецификации и код версионируются в одном репозитории. Предоставляй diff для проверки. Выполняй commit и push только по явной команде владельца.
