Ознакомиться с методами api сервиса можно [здесь](https://github.com/leontartykov/UserSegmentationService/tree/master/docs).

Примеры методов:
Добавление сегмента
```
curl -X POST localhost:8080/api/v1/segments -H 'Content-Type: application/json' -d '{"name": "AVITO_VOICE_MESSAGES", "percent": 0}'
```
Удаление сегмента
```
curl -X DELETE localhost:8080/api/v1/segments/AVITO_VOICE_MESSAGES
```

Изменение сегментов пользователя (добавление/удаление). Убедиться в существовании сегмента как отдельной единицы.

Добавление сегментов пользователю:
```
curl -X PUT localhost:8080/api/v1/users/1/segments -H 'Content-Type: application/json' -d '{"to_add": ["AVITO_VOICE_MESSAGES", "AVITO_PERFORMANCE_VAS", "AVITO_DISCOUNT_30"]}'
```

При отсутствии сегментов AVITO_PERFORMANCE_VAS и AVITO_DISCOUNT_30:
```
curl -X POST localhost:8080/api/v1/segments -H 'Content-Type: application/json' -d '{"name": "AVITO_PERFORMANCE_VAS", "percent": 0}'
```
```
curl -X POST localhost:8080/api/v1/segments -H 'Content-Type: application/json' -d '{"name": "AVITO_DISCOUNT_30", "percent": 0}'
```

Удаление сегментов:
```
curl -X PUT localhost:8080/api/v1/users/1/segments -H 'Content-Type: application/json' -d '{"to_delete": ["AVITO_VOICE_MESSAGES", "AVITO_PERFORMANCE_VAS", "AVITO_DISCOUNT_30"]}'
```

Получение активных сегментов пользователя:
```
curl -X GET localhost:8080/api/v1/users/1/segments/active
```

Получение отчета о пользователях за определенный период времени (с заданного по настоящий день).
```
curl -X GET localhost:8080/api/v1/reports/usersSegs/2023-08
```
Здесь 2023-08 идет как тестовый пример, можно задать другой.