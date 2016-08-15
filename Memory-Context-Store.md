This creates an in memory object for storing and retrieving contexts for your users. This is only recommended for development on a local machine since services like Heroku can spin down causing anything in memory to be lost.

```
var config = {
  contextStore: new BotKit.MemoryContextStore()
}
```