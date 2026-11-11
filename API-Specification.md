markdown
# 🌐 Интерактивная спецификация REST API (OpenAPI 3.0)

Ниже представлено полное описание всех доступных эндпоинтов рекомендательного сервиса банка «Стар» в формате Swagger/OpenAPI.

```yaml
openapi: 3.0.3
info:
  title: Recommendation Service — Стар Банк MVP
  version: 1.0.0
  description: Спецификация REST API для выдачи персональных предложений, динамического управления маркетинговыми правилами и сбора системной статистики.
paths:
  /recommendation/{user_id}:
    get:
      summary: Получить персональные рекомендации для клиента (Актор: Пользователь)
      parameters:
        - name: user_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
            example: cd515076-5d8a-44be-930e-8d4fcb79f42d
      responses:
        '200':
          description: Успешный расчет гибридных рекомендаций
          content:
            application/json:
              schema:
                type: object
                properties:
                  user_id:
                    type: string
                    format: uuid
                  recommendations:
                    type: array
                    items:
                      \$ref: '#/components/schemas/RecommendationDto'

  /rule:
    post:
      summary: Создать новое динамическое правило маркетинга (Актор: Менеджер)
      requestBody:
        required: true
        content:
          application/json:
            schema:
              \$ref: '#/components/schemas/RecommendationRuleEntity'
      responses:
        '200':
          description: Правило успешно сохранено в СУБД PostgreSQL
          content:
            application/json:
              schema:
                \$ref: '#/components/schemas/RecommendationRuleEntity'
    get:
      summary: Выгрузить список всех активных динамических правил (Актор: Менеджер)
      responses:
        '200':
          description: Список правил, обернутый в объект data
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items:
                      \$ref: '#/components/schemas/RecommendationRuleEntity'

  /rule/{product_id}:
    delete:
      summary: Удалить маркетинговое правило и очистить статистику (Актор: Менеджер)
      parameters:
        - name: product_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '204':
          description: Правило и его счетчики успешно удалены (No Content)

  /rule/stats:
    get:
      summary: Собрать аналитику срабатываний динамических правил (Актор: Менеджер)
      responses:
        '200':
          description: Статистика по всем правилам
          content:
            application/json:
              schema:
                type: object
                properties:
                  stats:
                    type: array
                    items:
                      type: object
                      properties:
                        rule_id:
                          type: string
                          format: uuid
                        count:
                          type: string

  /management/clear-caches:
    post:
      summary: Принудительный сброс оперативной кэш-памяти Caffeine (Актор: Внешняя система)
      responses:
        '200':
          description: Все три кэша репозитория успешно очищены

  /management/info:
    get:
      summary: Получить информацию о названии и версии сборки из pom.xml (Актор: Внешняя система)
      responses:
        '200':
          description: Вывод данных BuildProperties
          content:
            application/json:
              schema:
                type: object
                properties:
                  name:
                    type: string
                    example: recommendation
                  version:
                    type: string
                    example: 0.0.1-SNAPSHOT

components:
  schemas:
    RecommendationDto:
      type: object
      properties:
        id:
          type: string
          format: uuid
        name:
          type: string
        text:
          type: string
    RecommendationRuleEntity:
      type: object
      properties:
        id:
          type: string
          format: uuid
        product_name:
          type: string
        product_id:
          type: string
          format: uuid
        product_text:
          type: string
        rule:
          type: array
          items:
            type: object
            properties:
              query:
                type: string
              negate:
                type: boolean
              arguments:
                type: array
                items:
                  type: string
```