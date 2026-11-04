### Диаграмма поведения (Activity Diagram)
```mermaid
graph TD
    A[GET /recommendation/id] --> B{Валидация UUID}
    B -->|Валиден| C[RecommendationService]
    B -->|Невалиден| D[HTTP 400 / 500]
    C --> E[Вызов List Ролей/Стратегий]
    E --> F[Сбор непустых Optional]
    F --> G[Возврат HTTP 200 JSON]
``` (закройте тремя обратными кавычками)