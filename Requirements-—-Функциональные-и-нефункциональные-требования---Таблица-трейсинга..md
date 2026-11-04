| ID Требования | Описание | Компонент системы | Ссылка на GitHub Issue |
| :--- | :--- | :--- | :--- |
| **FR-1, FR-3** | Реализация эндпоинта `GET /recommendation/{user_id}` и DTO | `RecommendationController`, `RecommendationDto` | [#1] Feature: API Endpoint & DTO Layers (Диана) |
| **FR-1, FR-3** | Документирование REST API в формате Swagger/OpenAPI 3.0 | `openapi.yaml` / `static` | [#9] Documentation: Swagger/OpenAPI Specification (Михаил) |
| **FR-2, NFR-2** | Конфигурация Read-Only подключения к H2 БД | `application.properties` | [#2] Chore: Database Infrastructure Configuration (Михаил) |
| **FR-5, NFR-1** | Реализация общих параметризованных методов доступа к данным | `TransactionRepository` | [#3] Feature: Optimized JdbcTemplate Queries (Михаил) |
| **FR-5 (Rule 1)** | Разработка бизнес-логики правила «Invest 500» | `Invest500Rule` | [#4] Feature: Invest 500 Strategy (Михаил) |
| **FR-5 (Rule 2)** | Разработка бизнес-логики правила «Top Saving» (логика ИЛИ) | `TopSavingRule` | [#5] Feature: Top Saving Strategy (Михаил) |
| **FR-5 (Rule 3)** | Разработка бизнес-логики правила «Простой кредит» | `SimpleCreditRule` | [#6] Feature: Simple Credit Strategy (Михаил) |
| **NFR-3** | Автоматический сбор стратегий и фильтрация продуктов | `RecommendationService`, `RecommendationRuleSet` | [#7] Refactor: Strategy Pattern Integration (Михаил) |
| **FR-4** | Написание интеграционных тестов на эталонных UUID пользователей | `RecommendationApplicationTests` | [#8] Test: Integration Tests for Target Users (Диана) |nRepository` | Михаил | #3 |