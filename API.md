## JavaScript API
```js
var api = require('api');
api.read(namespace, id, options, callback, scope);
api.write(namespace, id, options, callback, scope);
api.request(options);
```

## URL'ы
### GET /api/place/42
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