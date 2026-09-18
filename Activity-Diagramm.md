# Activity Diagram

Ниже представлены диаграммы поведения сервиса рекомендаций.

## Общий поток обработки запроса

```mermaid
flowchart TD
    Start([Клиент отправляет GET /recommendation/userId]) --> Controller[RecommendationController]
    Controller --> Service[RecommendationService]
    Service --> Loop{Для каждого правила}
    Loop -->|Есть правило| Rule[RecommendationRule.evaluate]
    Rule --> Check{Правило прошло?}
    Check -->|Да| Add[Добавить рекомендацию в список]
    Check -->|Нет| Skip[Пропустить]
    Add --> Next{Остались правила?}
    Skip --> Next
    Next -->|Да| Loop
    Next -->|Нет| Build[Сформировать RecommendationResponse]
    Build --> Return([Вернуть 200 OK с JSON])
```

## Invest 500

```mermaid
flowchart TD
    Start([Invest500Rule.evaluate]) --> HasDebit{Есть DEBIT?}
    HasDebit -->|Нет| Empty1[Optional.empty]
    HasDebit -->|Да| NoInvest{Нет INVEST?}
    NoInvest -->|Нет| Empty2[Optional.empty]
    NoInvest -->|Да| Saving{DEPOSIT SAVING > 1000?}
    Saving -->|Нет| Empty3[Optional.empty]
    Saving -->|Да| Ok[Optional.of Recommendation]
```

## Top Saving

```mermaid
flowchart TD
    Start([TopSavingRule.evaluate]) --> HasDebit{Есть DEBIT?}
    HasDebit -->|Нет| Empty1[Optional.empty]
    HasDebit -->|Да| Sum[Посчитать суммы]
    Sum --> Enough{DEPOSIT DEBIT >= 50000<br/>ИЛИ<br/>DEPOSIT SAVING >= 50000?}
    Enough -->|Нет| Empty2[Optional.empty]
    Enough -->|Да| Balance{DEPOSIT DEBIT > WITHDRAW DEBIT?}
    Balance -->|Нет| Empty3[Optional.empty]
    Balance -->|Да| Ok[Optional.of Recommendation]
```

## Простой кредит

```mermaid
flowchart TD
    Start([SimpleCreditRule.evaluate]) --> NoCredit{Нет CREDIT?}
    NoCredit -->|Нет| Empty1[Optional.empty]
    NoCredit -->|Да| Deposits{DEPOSIT DEBIT > WITHDRAW DEBIT?}
    Deposits -->|Нет| Empty2[Optional.empty]
    Deposits -->|Да| BigWithdraw{WITHDRAW DEBIT > 100 000?}
    BigWithdraw -->|Нет| Empty3[Optional.empty]
    BigWithdraw -->|Да| Ok[Optional.of Recommendation]
```