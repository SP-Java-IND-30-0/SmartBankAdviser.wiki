## Документация API в формате OpenAPI:

```yml
openapi: "3.1.0"
info:
  title: "SmartBankAdviser API"
  description: "SmartBankAdviser API"
  version: "1.0.0"
servers:
  - url: "https://SmartBankAdviser"
tags:
  - name: "Recommendation"
    description: "API получения рекомендаций для пользователя"
  - name: "DynamicRule"
    description: "API для работы с динамическими правилами"
  - name: "Admin"
    description: "API администратора системы"
paths:
  /recommendation/{user_id}:
    get:
      tags:
        - "Recommendation"
      summary: "GET recommendation/{user_id}"
      description: "Получить рекомендации для пользователя по его ID"
      operationId: ""
      parameters:
        - name: "user_id"
          in: "path"
          required: true
          schema:
            type: "string"
      responses:
        "200":
          description: "OK"
          content:
            '*/*':
              schema:
                $ref: "#/components/schemas/PersonalRecommendationDto"
  /recommendation/username/{username}:
    get:
      tags:
        - "Recommendation"
      summary: "GET recommendation/username/{username}"
      description: "Получить рекомендации для пользователя по значению 'username'"
      operationId: ""
      parameters:
        - name: "username"
          in: "path"
          required: true
          schema:
            type: "string"
      responses:
        "200":
          description: "OK"
          content:
            '*/*':
              schema:
                $ref: "#/components/schemas/PersonalRecommendationTgDto"
  /management/clear-caches:
    post:
      tags:
        - "Admin"
      summary: "POST management/clear-caches"
      description: "Очистка кэшей"
      operationId: "clearCaches"
      responses:
        "200":
          description: "OK"
  /management/info:
    get:
      tags:
        - "Admin"
      summary: "GET management/info"
      description: "Получение информации о приложении"
      operationId: "getInfo"
      responses:
        "200":
          description: "OK"
          content:
            '*/*':
              schema:
                type: "string"
  /rule:
    post:
      tags:
        - "DynamicRule"
      summary: "POST rule"
      description: "Новое динамическое правило для пользователя"
      operationId: ""
      requestBody:
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/DynamicRuleDto"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            '*/*':
              schema:
                $ref: "#/components/schemas/DynamicRuleDto"
    get:
      tags:
        - "DynamicRule"
      summary: "GET rule"
      description: "Получить список всех динамических правил"
      operationId: ""
      responses:
        "200":
          description: "OK"
          content:
            '*/*':
              schema:
                type: "array"
                items:
                  $ref: "#/components/schemas/DynamicRuleDto"
  /rule/{ruleId}:
    delete:
      tags:
        - "DynamicRule"
      summary: "GET rule/{ruleId}"
      description: "Удалить динамическое правило по его ID"
      operationId: ""
      parameters:
        - name: "ruleId"
          in: "path"
          required: true
          schema:
            type: "string"
      responses:
        "200":
          description: "OK"
          content:
            '*/*':
              schema:
                $ref: "#/components/schemas/Void"
  /rule/stats:
    get:
      tags:
        - "DynamicRule"
      summary: "GET rule/stats"
      description: "Получить статистику срабатывания правил рекомендаций"
      operationId: ""
      responses:
        "200":
          description: "OK"
          content:
            '*/*':
              schema:
                $ref: "#/components/schemas/StatsDto"
components:
  schemas:
    Product:
      type: "object"
      properties: 
        id:
          type: "string"
          format: "uuid"
        name:
          type: "string"
        text:
          type: "string"
      description: "Банковский продукт, который может быть рекомендован пользователю"
    PersonalRecommendationDto:
      type: "object"
      properties:
        userId:
          type: "string"
        recommendations:
          type: "array"
          items:
            $ref: "#/components/schemas/Product"
    PersonalRecommendationTgDto:
      type: "object"
      properties:
        firstName:
          type: "string"
        lastName:
          type: "string"
        recommendations:
          type: "array"
          items:
            $ref: "#/components/schemas/Product"
    SimpleRuleDto:
      type: "object"
      properties:
        query:
          type: "string"
          enum:
            - "USER_OF"
            - "ACTIVE_USER_OF"
            - "TRANSACTION_SUM_COMPARE"
            - "TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW"
        negate:
          type: "boolean"
        arguments:
          type: "array"
          items:
            type: "string"
    DynamicRuleDto:
      type: "object"
      properties:
        product_id:
          type: "string"
          format: "uuid"
        product_name:
          type: "string"
        product_text:
          type: "string"
        rule:
          type: "array"
          items:
            $ref: "#/components/schemas/SimpleRuleDto"
    Void:
      type: "object"
      properties: { }
    ProductStat:
      type: "object"
      properties:
        rule_id:
          type: "string"
        count:
          type: "integer"
          format: "int32"
    StatsDto:
      type: "object"
      properties:
        stats:
          type: "array"
          items:
            $ref: "#/components/schemas/ProductStat"
```