This guide assumes you have read the ["Deploying Your Bot" Guide](https://github.com/jcampbell05/BotKit.js/wiki/Deploying-Your-Bot).

We are going to be adding our first piece of real functionality to our bot. The user will be able to ask the Bot to print out some stats about their conversation.

This will contain number of words and number of messages.

## Adding A New Action

We're going to extend our router to trigger a new `stats` action anytime the user sends the Bot the phrase `/stats`.

All we need to do is do a simple tweak to the action type we pass through to the bot.

```
var config = {
  ...
  router: function(bot, request, callback) {

      var action = {
        "type": (request.message.indexOf("/stats") === 0) ? "stats" : "speak",
        "message": request.message
      }

      var newContext = bot.dispatch(action, request)
      callback(newContext)
  },
```

As you can see all we do is we check if the message beings with the phrase `/stats` and if so we use the `stats` action type but if not we continue to use the `speak` action like before.

## Keeping Track

## Testing It Out


List Of Routers