### 2.5. REST API (API)
```markdown
## Документация REST API

Приложение использует SpringDoc OpenAPI.
При локальном запуске сервиса документация доступна по адресу:
👉 **`http://localhost:8080/swagger-ui.html`**

### Основные эндпоинты:
- `GET /recommendation/{userId}` — получить рекомендации.
- `POST /rule` — создать динамическое правило.
- `GET /rule` — получить список правил.
- `DELETE /rule/{productId}` — удалить правило.
- `GET /rule/stats` — статистика срабатываний.
- `POST /management/clear-caches` — сброс кеша.
- `GET /management/info` — информация о сервисе.