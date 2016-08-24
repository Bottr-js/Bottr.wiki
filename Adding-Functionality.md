This guide assumes you have read the ["Deploying Your Bot" Guide](https://github.com/jcampbell05/BotKit.js/wiki/Deploying-Your-Bot).

We are going to be adding our first piece of real functionality to our bot. We will tweak the bot to repeat what the user sends to it and then we will allow the user to ask the bot to send it statics about the number of words and messages the user sent.

## Adding An Action

Right now our bot is configured to send something anytime it receives a `received_message` event. We're going to change this so that we use the `hears` message to process the message itself instead.



We're going to extend our router to trigger a new `stats` action anytime the user sends the Bot the phrase `/stats`.

All we need to do is do a simple tweak to the action type we pass through to the bot.

```
var config = {
  ...
  router: function(bot, request, callback) {

      var action = {
        name: (request.message.indexOf("/stats") === 0) ? "stats" : "send",
        payload: {
          message: request.message
        }
      }

      var newContext = bot.dispatch(action, request)
      callback(newContext)
  },
```

As you can see all we do is we check if the message beings with the phrase `/stats` and if so we use the `stats` action type but if not we continue to use the `send` action like before.

Now we need to define our first custom action, like so:

```
...

bot.action('stats', function(payload, request){

  bot.send({
    message: "Total Message Count: " + request.context.messageCount
  }, request)

  bot.send({
    message: "Total Word Count: " + request.context.wordCount
  }, request)

  return request.context
})
...
```

As you can see when the "stats" action is invoked, our bot will now print out the stats. If you deploy your bot to Heroku and send `/stats` on Messenger you will see it but you may notice instead of a number we get "undefined".

## Keeping Track

So now we need to make our bot keep track of the stats for our messages and to print them out. We are going to use the context for this.

The context is an object full of the data used by your Router and Actions to make decisions about what should happen. BotKit.js automatically stores and retrieves the current context for each conversation of a user for you.

Right now our bot prints "undefined" because we don't yet store anything in that context.

When an action is triggered it is given this context and then given the opportunity to return a new context full of new data for any future actions with that user. 

In our existing actions we've chosen to leave the context as is and just return it, instead to pull off calculating the stats we are going to use Middleware.

### Middleware

Middleware is a function that is called before any action is triggered in the Bot, it also allows us to return a new context like an action would.

This behaviour is a great fit for our `stats` functionality, so lets look at how we would use middleware to finish implementing our `stats` action.

```
bot.use(function(action, request){
  var defaults = {
    messageCount: 0,
    wordCount: 0
  }

  var context = Object.assign({}, defaults, request.context)

  var messageCount = context.messageCount + 1;
  var wordCount = context.wordCount + request.message.split(" ").length;

  return Object.assign({}, context, {
    messageCount: messageCount,
    wordCount: wordCount
  })
})
...
```

The snippet above is pretty long so lets start breaking it down:

```
var defaults = {
   messageCount: 0,
   wordCount: 0
}
```

On the first line we declare some default properties to use when the Context doesn't contain them. We declare a default value of 0 for the number of messages and words for a conversation with a user.

```
var context = Object.assign({}, defaults, request.context)
```

Next we merge our defaults with the current context for the user, so we either get our default values we set above or the last values that were stored in the context.

```
var messageCount = context.messageCount + 1;
var wordCount = context.wordCount + request.message.split(" ").length;
```

We calculate the new number of messages and words the user sent.

```
return Object.assign({}, request.context, {
  messageCount: messageCount,
  wordCount: wordCount
})
```

Finally we return merge the new values for the context so that they are stored for the next action that is ran. This allows us to keep a rolling counter of the messages and words a user has sent.

Now the `stats` action should now have these values in the context and should stop printing "undefined".

### Adding A Context Store

Right now though if you ran your Bot it would keep reporting that you had only sent 1 message which is obviously wrong. This is because right now our Contexts are transient, the Bot creates a fresh one for each message you send and the changes our actions and middleware make are discarded once the Bot has finished.

In order to persist the Context the Bot needs a way of storing and retrieving it. To enable this we just need to pass an additional value to our configuration. 

We will instantiate a `MemoryContextStore`, like it's name suggests it will store the context for each user directly in an object in memory.

```
var config = {
  contextStore: new BotKit.MemoryContextStore(),
  ...
}
```

## Testing It Out

Now if you send `/stats` to the bot it should tell you how many messages and words you have sent it.

We don't recommend using `MemoryContextStore` for production if you can. To see other options for Context Stores, you can see a list of all of our implementations in our [documentation](Home#context-stores).