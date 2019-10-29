## Info

Взаимодействие осуществляется по протоколу [JSON-RPC](https://www.jsonrpc.org/specification) поверх WebSocket.

При запуске connector должен подключаться к core по WebSocket по адресу `ws://localhost:<port>/<connector_name>`.

Существует два варианта взаимодействия:

- Request-Response
- Notification (только со стороны connector'a)

### Request-Response

Core отправляет запрос, connector отвечает.

### Notification

Core отправляет запрос, connector отвечает специальным сообщением, после чего начинает отправлять сообщения в соответствии со спецификацией [JSON-RPC notification](https://www.jsonrpc.org/specification#notification).

Формат специального сообщения:

```js
{
  "jsonrpc": "2.0",
  "id": "string",
  "result": {
    "process_id": "string", // уникальный идентификатор процесса
    "notification": true
  }
}
```

Формат сообщений-нотификаций

```js
{
  "jsonrpc": "2.0",
  "method": "notification",
  "params": {
    "__request_params": { /* параметры запроса, который запустил нотификации */ },
    "__process_id": "string", // идентификатор процесса, аналогичен идентификатору в специальном сообщении
    "value": 0 // данные нотификации, могут быть любого типа
  }
}
```

См. [go connector lib](Go-connector-lib).