### Диаграмма поведения (Activity Diagram)
```mermaid
graph TD
    A[GET /recommendation/id] --> B{Валидация UUID}
    B -->|Валиден| C[RecommendationService]
    B -->|Невалиден| D[HTTP 400 / 500]
    C --> E[Вызов List Ролей/Стратегий]
    E --> F[Сбор непустых Optional]
    F --> G[Возврат HTTP 200 JSON]

markdown
## 📂 3. Локальная структура компонентов и пакетов (Package Structure)

Финальный исходный код проекта нормализован и разделен на изолированные доменные слои:

```text
src/main/java/com/starbank/recommendation
│
├── config/                // Конфигурационный слой (Михаил)
│   └── DataSourceConfig.java      -> Разделение и управление бинами двух баз данных (H2/Postgres)
│
├── controller/            // Слой веб-интерфейсов REST API (Диана / Михаил)
│   ├── RecommendationController.java -> Выдача предложений для фронтенда / мобильного банка
│   ├── RuleController.java           -> CRUD-операции над динамическими правилами маркетологов
│   ├── StatsController.java          -> Выгрузка аналитики срабатываний кампаний
│   └── ManagementController.java     -> Системные DevOps-эндпоинты (кэш, build-info)
│
├── dto/                   // Слой объектов обмена данными (Диана)
│   └── RecommendationDto.java     -> Пакетирование ответа полей (id, name, text) по ТЗ
│
├── model/                 // Слой сущностей СУБД PostgreSQL (Михаил)
│   ├── RecommendationRuleEntity.java -> Модель хранения метаданных продукта
│   ├── QueryConditionEntity.java     -> Модель вложенных предикатов (USER_OF, ACTIVE_USER_OF и т.д.)
│   └── RuleStatsEntity.java          -> Модель атомарных счетчиков аналитики
│
├── repository/            // Слой доступа к данным и кэширования (Михаил)
│   ├── TransactionRepository.java    -> Параметризованный JdbcTemplate к H2 + 3 кэша Caffeine
│   └── DynamicRuleRepository.java    -> Spring Data JPA репозиторий для PostgreSQL
│
└── service/               // Слой бизнес-логики и выполнения правил (Михаил / Диана)
    ├── RecommendationService.java    -> Координатор гибридного сбора статических и динамических правил
    ├── DynamicRuleEvaluator.java     -> Движок парсинга, сопоставления знаков сравнения и расчета JSON-правил
    └── StarBankBot.java              -> Реализация Proof of Concept Telegram-бота (Диана)
```
```