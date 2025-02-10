# Обработка ошибок

Сервис обрабатывает следующие исключения:

- `RulesNotFoundException`: Когда не найдено ни одного подходящего правила.
- `RecommendationNotFoundException`: Когда не найдено ни одной рекомендации для пользователя.
- `NoTransactionsFoundException`: Когда у пользователя нет транзакций.
- `NullArgumentException`: Когда передан null аргумент.
- `UnknownQueryTypeException`: Когда тип запроса неизвестен.
- `UnknownTransactionType`: Когда тип транзакции неизвестен.
- `UnknownComparisonTypeException`: Когда тип сравнения неизвестен.
- `RepositoryNotInitializedException`: Когда произошла ошибка при инициализации репозитория.
- `Exception`: Для всех непредвиденных ошибок.

Подробности об обработке ошибок можно посмотреть в классе `GlobalExceptionHandler`.

[Вернуться к содержанию](README.md)