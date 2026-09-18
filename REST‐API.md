# REST API

Документация API сгенерирована через springdoc-openapi и доступна в двух форматах.

## Swagger UI

После запуска приложения открывается по адресу:

```
http://localhost:8080/swagger-ui.html
```

![Скриншот Swagger UI](ссылка-на-картинку.png)

## Спецификация OpenAPI

- YAML: `docs/openapi.yaml` в репозитории
- Endpoint: `GET /recommendation/{userId}`

## Эндпоинты

### GET /recommendation/{userId}

Возвращает список рекомендаций банковских продуктов для пользователя.

**Параметры:**
- `userId` (path, UUID, обязательный) — идентификатор пользователя.

**Ответы:**
- `200 OK` — список рекомендаций (может быть пустым)
- `400 Bad Request` — некорректный UUID

**Пример запроса:**

```
GET /recommendation/cd515076-5d8a-44be-930e-8d4fcb79f42d
```

**Пример ответа:**

```json
{
  "user_id": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
  "recommendations": [
    {
      "name": "Invest 500",
      "id": "147f6a0f-3b91-413b-ab99-87f081d60d5a",
      "text": "Откройте свой путь к успеху..."
    }
  ]
}
```