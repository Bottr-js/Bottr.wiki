This uses Redis for storing and retrieving contexts for your users.
```
var config = {
  contextStore: new BotKit.RedisContextStore()
}
```