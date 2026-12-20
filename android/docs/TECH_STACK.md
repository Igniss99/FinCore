# Технологический стек Android

Для первого экрана согласованы Kotlin и Jetpack Compose. Остальные строки — варианты для обсуждения. В последний столбец владелец записывает аналоги, вопросы и решения. BDD и SDD описаны в [рабочем процессе](../Workflow.md).

| Область | Технология | Ответ разработчика |
| --- | --- | --- |
| Язык | Kotlin | |
| IDE | Android Studio | |
| Интерфейс | Jetpack Compose | |
| Дизайн | Material Design 3 | |
| Сборка | Gradle Kotlin DSL | |
| Версия сборщика | Gradle Wrapper | |
| Архитектура | MVVM, UDF | |
| Состояние | ViewModel, StateFlow | |
| Асинхронность | Kotlin Coroutines | |
| Навигация | Navigation Compose | |
| Сеть | Ktor Client или Retrofit | |
| Сериализация | Kotlinx Serialization | |
| Локальная БД | Room или SQLDelight | |
| Настройки | DataStore | |
| Внедрение зависимостей | Koin или Hilt | |
| Модульные тесты | JUnit, kotlin.test | |
| UI-тестирование | Compose UI Test | |
| Документы | Storage Access Framework | |
| Камера | CameraX | |
| QR-коды | ML Kit | |
| Уведомления | Firebase Cloud Messaging | |

Gradle Wrapper запускает закреплённую в проекте версию Gradle и при необходимости скачивает её.

[Серверный стек](../../docs/TECH_STACK.md) общий. Kotlin Multiplatform отложен.
