markdown
# 🏛️ Архитектура приложения и Диаграммы процессов

## 📊 1. Диаграмма компонентов (Component Diagram)

Диаграмма описывает внутренние слои приложения и направления вызовов со стороны внешних акторов, а также распределение данных по двум СУБД.

```mermaid
graph TD
    %% Акторы
    User[Клиент / Пользователь]
    Manager[Менеджер / Маркетолог]
    Sys[Внешняя система / DevOps]

    %% Веб-слой и интерфейсы
    subgraph Web_Layer [Слой веб-интерфейсов приложения]
        Controller[RecommendationController]
        RuleController[RuleController]
        StatsController[StatsController]
        MgmtController[ManagementController]
        Bot[StarBankBot / Telegram API]
    end

    %% Сервисный слой
    subgraph Service_Layer [Бизнес-логика системы]
        Service[RecommendationService]
        Evaluator[DynamicRuleEvaluator]
        StaticRules[List-RecommendationRuleSet / Паттерн Стратегия]
    end

    %% Слой данных
    subgraph Data_Layer [Слой доступа к данным]
        Repo[TransactionRepository / Caffeine Cache]
        JPA[DynamicRuleRepository / JPA]
    end

    %% Базы данных
    H2[(H2 Database: transaction.mv.db <br> Режим: READ_ONLY)]
    Postgres[(PostgreSQL: starbank_rules <br> Режим: READ/WRITE)]

    %% Направления вызовов
    User -->|GET /recommendation/id| Controller
    User -->|Команда /recommend| Bot
    Manager -->|POST, GET, DELETE /rule| RuleController
    Manager -->|GET /rule/stats| StatsController
    Sys -->|POST /management/clear-caches| MgmtController
    Sys -->|GET /management/info| MgmtController

    %% Связи слоев
    Controller & Bot --> Service
    RuleController & StatsController --> JPA
    MgmtController --> Repo

    Service --> StaticRules
    Service --> Evaluator
    Evaluator --> JPA
    
    StaticRules & Evaluator --> Repo

    Repo -->|Параметризованные SQL запросы| H2
    JPA -->|ORM / Liquibase миграции| Postgres
```

---

## 🚦 2. Диаграмма деятельности алгоритма выдачи (Activity Diagram)

Схема иллюстрирует гибридный процесс вычисления предложений: параллельный опрос статических предикатов из первого ТЗ и парсинг динамических JSON-структур из PostgreSQL.

```mermaid
graph TD
    Start([Начало расчета: Получен UUID пользователя]) --> InitList[Инициализация пустого списка результатов Recommendations]
    InitList --> Step1[Шаг 1: Запуск статических правил из 1-го ТЗ]
    
    %% Цикл статических правил
    Step1 --> CheckStatic{Опрошены все фиксированные стратегии?}
    CheckStatic -->|Нет| CallStatic[Вызов метода check у текущего RecommendationRuleSet]
    CallStatic --> ExecSQL1[Запрос в H2 через TransactionRepository с Caffeine]
    ExecSQL1 --> IsValidStatic{Условие выполнено?}
    IsValidStatic -->|Да| AddStatic[Добавить продукт Invest 500 / Top Saving / Кредит в список]
    IsValidStatic -->|Нет| NextStatic[Перейти к следующему статическому правилу]
    AddStatic --> NextStatic
    NextStatic --> CheckStatic

    %% Переход к динамическим правилам
    CheckStatic -->|Да| Step2[Шаг 2: Загрузка всех динамических правил из PostgreSQL]
    Step2 --> FetchJPA[dynamicRuleRepository.findAll]
    FetchJPA --> CheckDynamic{Обработаны все динамические правила из списка?}
    
    %% Цикл динамических правил
    CheckDynamic -->|Нет| CallEvaluator[Вызов движка DynamicRuleEvaluator.evaluate]
    CallEvaluator --> LoopCond{Все Query-объекты внутри правила вернули true?}
    
    LoopCond -->|Да| IncStats[Инкремент счетчика правила в rule_stats]
    IncStats --> AddDynamic[Добавить динамический продукт в список результатов]
    
    LoopCond -->|Нет| NextDynamic[Перейти к следующему динамическому правилу]
    AddDynamic --> NextDynamic
    NextDynamic --> CheckDynamic

    %% Выход
    CheckDynamic -->|Да| ReturnJSON[Формирование итогового JSON / Текста для бота]
    ReturnJSON --> End([Конец: Возврат HTTP 200 OK])
```

---

## 📂 3. Локальная структура компонентов и пакетов (Package Structure)

```text
src/main/java/com/starbank/recommendation
│
├── config/                // Конфигурационный слой
│   └── DataSourceConfig.java      -> Разделение и управление бинами двух баз данных (H2/Postgres)
│
├── controller/            // Слой веб-интерфейсов REST API
│   ├── RecommendationController.java -> Выдача предложений для фронтенда
│   ├── RuleController.java           -> CRUD-операции над динамическими правилами
│   ├── StatsController.java          -> Выгрузка аналитики срабатываний
│   └── ManagementController.java     -> Системные DevOps-эндпоинты (кэш, build-info)
│
├── dto/                   // Слой объектов обмена данными
│   └── RecommendationDto.java     -> Структурирование полей ответа (id, name, text) по ТЗ
│
├── model/                 // Слой сущностей СУБД PostgreSQL
│   ├── RecommendationRuleEntity.java -> Модель хранения метаданных продукта
│   ├── QueryConditionEntity.java     -> Модель вложенных предикатов (USER_OF, ACTIVE_USER_OF)
│   └── RuleStatsEntity.java          -> Модель атомарных счетчиков аналитики
│
├── repository/            // Слой доступа к данным и кэширования
│   ├── TransactionRepository.java    -> Параметризованный JdbcTemplate к H2 + 3 кэша Caffeine
│   └── DynamicRuleRepository.java    -> Spring Data JPA репозиторий для PostgreSQL
│
└── service/               // Слой бизнес-логики и выполнения правил
    ├── RecommendationService.java    -> Координатор гибридного сбора правил
    ├── DynamicRuleEvaluator.java     -> Движок парсинга и расчета знаков сравнения
    └── StarBankBot.java              -> Реализация Proof of Concept Telegram-бота
```