## Info

Для создания нового connector'a необходимо создать структуру, реализующую интерфейс [Caller](https://github.com/Rightech/ric-edge/blob/master/pkg/jsonrpc/jsonrpc.go#L36).

Метод Call экземпляра данной структуры будет вызываться при каждом запросе. Возвращаемые значение будут подставляться в поля result и error в соответствии со спецификацие JSON-RPC.

### error

Спецификация JSON-RPC определяет [объект ошибки](https://www.jsonrpc.org/specification#error_object). 
В проекте для данных целей существует структура [Error](https://github.com/Rightech/ric-edge/blob/master/pkg/jsonrpc/error.go#L40) и глобальные переменные для каждого типа ошибки (см. таблицу в спецификации).

Если в результате вызова метода Call возвращается ошибка, то она заворачивается в переменную [ErrServer](https://github.com/Rightech/ric-edge/blob/master/pkg/jsonrpc/error.go#L37). Однако из метода можно возвращать другие переменные-ошибки, тогда дополнительного заворачивания происходить не будет.

### notification

Для отправки нотификаций необходимо использовать метод [NewNotification](https://github.com/Rightech/ric-edge/blob/master/pkg/jsonrpc/jsonrpc.go#L156). 

Данный метод вернет экземпляр структуры NotificationService:

1. Данный экземпляр необходимо вернуть в качестве результата выполнения метода
2. У данного экземпляра есть метод Send*, который служит для отправки новых сообщений

> *Метод Send можно вызывать из другой горутины

## Connect

Для подключения к core необходимо [установить WebSocket соединение](https://github.com/Rightech/ric-edge/blob/master/internal/pkg/ws/ws.go#L39) и вызвать метод [ServeWithReconnect](https://github.com/Rightech/ric-edge/blob/master/pkg/jsonrpc/serve.go#L31), передав ему экземпляр WebSocket клиента и экземпляр структуры handler, реализующей интерфейс Caller. 

Данный метод будет следить за разрывами соединения и производить переподключение.