FR-1. Сервис должен предоставлять REST-эндпоинт GET /recommendation/{userId}.

FR-2. По запросу сервис возвращает JSON вида { "user_id": ..., "recommendations": [...] }.

FR-3. Каждая рекомендация содержит поля name, id, text.

FR-4. Если для пользователя нет рекомендаций, массив recommendations пустой, ответ 200 OK.

FR-5. Рекомендация «Invest 500» выдаётся, если: есть продукт DEBIT; нет INVEST; сумма DEPOSIT по SAVING > 1000 ₽.

FR-6. Рекомендация «Top Saving» выдаётся, если: есть DEBIT; (DEPOSIT DEBIT ≥ 50 000 ₽ или DEPOSIT SAVING ≥ 50 000 ₽); DEPOSIT DEBIT > WITHDRAW DEBIT.

FR-7. Рекомендация «Простой кредит» выдаётся, если: нет CREDIT; DEPOSIT DEBIT > WITHDRAW DEBIT; WITHDRAW DEBIT > 100 000 ₽.

FR-8. Данные читаются из H2-базы только для чтения.