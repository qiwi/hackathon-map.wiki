В настоящий момент все API заглушены статикой — одноимёнными файлами JSON.

## Подходы
* Используем простую схему REST: method + path + query.
* Method для общего действия (чтение/запись), path для обязательных параметров, query — для настроечных/необязательных.
* Каждый API живёт по своему URL и может поддерживать разные HTTP-методы.
* Все API, либо не принимают body, либо принимают его как `application/x-www-form-urlencoded`, а отдают данные в JSON.
* Каждый API сам устанавливает свои соглашения об именовании в запросах и ответах.

## JavaScript API
```js
var api = require('api');
api.read(namespace, id, options, callback, scope);
api.write(namespace, id, options, callback, scope);
api.request(options);
```

## URL'ы
### GET /api/place/{id}

GET /api/place/42
```json
{
    "id": 42,
    "name": "Зона отдыха",
    "description": "Пространство, в котором можно отдохнуть.",
    "location": [12.3456, 98.7654]
}
```
```js
api.read('place', 42, function(data) {});
```

### GET /api/search?query={query}

GET /api/search?query=foo
```json
[
    {
        "id": 42,
        "name": "Зона отдыха",
        "description": "Пространство, в котором можно отдохнуть.",
        "location": [12.3456, 98.7654]
    },
    {
        "id": 43,
        "name": "Кофе-поинт",
        "description": "Хватит ломать кофе-машину!",
        "location": [12.3456, 98.7654]
    }
]
```
```js
api.read('search', {query: 'foo'}, function(data) {});
```