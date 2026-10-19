```mermaid
flowchart TD
    Start((Начало)) --> GetID[Получение UUID пользователя]
    GetID --> StaticCheck[Проверка статических правил из кода]
    StaticCheck --> DBFetch[Запрос всех динамических правил из PostgreSQL]
    
    DBFetch --> LoopStart{Есть правила?}
    LoopStart -->|Да| EvalRule[Проверка условий динамического правила]
    EvalRule --> CheckResult{Правило выполнено?}
    
    CheckResult -->|Да| IncStat[Увеличить счетчик статистики правила]
    IncStat --> AddRec[Добавить в список рекомендаций]
    CheckResult -->|Нет| NextRule[Перейти к следующему правилу]
    
    AddRec --> NextRule
    NextRule --> LoopStart
    LoopStart -->|Нет| Combine[Объединить статические и динамические рекомендации]
    Combine --> Return[Вернуть ответ REST API / Отправить сообщение]
    Return --> End((Конец))
```