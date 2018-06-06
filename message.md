# Message Api

## Add message
- Path: /message/add?
- Request: HTTP
- Method: POST
- Auth Token: true -> [How to pass token?](token)
- Params: 

|name|type|required|description|comment|
|---|----|-------|----|----|
|name|string|true|message name||
|comment|string|true|message comment||
|durable|string|true|message is durable|"1" true "0" false|
|is_need_token|string|true|message is need check token when publish message|"1" true "0" false|
|mode|string|false|publish token|if is_need_token = "1", token is not empty|
|mode|string|true|rabbitmq exchange type|"topic", "direct", "fanout"|

- Success：
```
{
    "code": 1,
    "message": "add message success",
    "data": {}
}
```
- Failed：
```
{
    "code": 0,
    "message": "error",
    "data": {}
}
```