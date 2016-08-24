This guide assumes you have read the ["Deploying Your Bot" Guide](https://github.com/jcampbell05/BotKit.js/wiki/Deploying-Your-Bot).

We are going to be adding our first piece of real functionality to our bot. We will tweak the bot to repeat what the user sends to it and then we will allow the user to ask the bot to send it statics about the number of words and messages the user sent.

## Adding An Action

Right now our bot is configured to send something anytime it receives a `received_message` event. We're going to change this so that we use the `hears` method to process the message itself instead.

The `hears` method allows us to specify patterns and events for the bot to listen out for.

We will define two listeners one that will listen out for when the user sends the phrase '/stats' and another which will listen out to any message the user sends.

```
bot.hears(['\/stats'], ['message_received'], function(bot, utterance, context) {
 // Send the total number of messages to the
 // user
 bot.reply("Total Message Count: " + context.user.messageCount)

 // Send the total number of words to the
 // user
 bot.reply("Total Word Count: " + context.user.wordCount)
});

bot.hears([/.+/], ['message_received'], function(bot, utterance) {
 // Repeat what the user sent us
  bot.reply(utterance.text);
});
```

The bot will trigger actions declared earlier first. For our bot we have declared the '/stats' action first since the second listener would just echo out '/stats' and prevent our statistics code from executing.

As you can see when the user sends "/stats", our bot will now print out the stats and when the user sends a norma message the Bot will repeat it.

If you deploy your bot to Heroku you can test this out but you may notice in our statistics instead of a number we get "undefined".

## Keeping Track

So now we need to make our bot keep track of the stats for our messages and to print them out. We are going to use the context for this.

The context is an object full of the data used by your Bot to make decisions about what it should do. Pozi automatically stores and retrieves the current context for each user, channel and team for you.

Right now our bot prints "undefined" because we don't yet store anything in that context. To pull off calculating and storing the stats into the context we are going to use Middleware.

### Middleware

Middleware is a function that is called before any action is triggered in the Bot, it also allows us to add additional information to the incoming message (such as natural language classification) or the context (such as user data).

This behaviour is a great fit for our `stats` functionality, so lets look at how we would use middleware to finish implementing our `stats` action.

Pozi currently supports middleware insertion in three places:

- When receiving a message, before triggering any events
- When sending a message, before the message is sent to the API
- When hearing a message

We're going to declare a simple piece of middleware which calculates the new statistics upon receiving a message. It doesn't matter where we place this as it will always execute before any of our other listeners.

```
bot.middleware.receive.use(function(bot, utterance, context, next) {

    // Default values for if this is the first time
    // communicating with the bot
    var defaults = {
      messageCount: 0,
      wordCount: 0
    }

    // Merge current context with the defaults.
    context.user = Object.assign(defaults, context.user)
    var text = utterance.text

    // Increment the message count and
    // calculate the new number of words the user has sent
    //
    var messageCount = context.user.messageCount + 1;
    var words = text.split(" ");
    var wordCount = context.user.wordCount + words.length;

    // Merge the new statistics into the context
    // and return it back to the bot
    context.user = Object.assign(context.user, {
      messageCount: messageCount,
      wordCount: wordCount
    })

    next();
});
```

The snippet above is pretty long so lets start breaking it down:

```
bot.middleware.receive.use(
```

This tells the bot to use the function we pass it as middleware when we receive a message.

```
var defaults = {
   messageCount: 0,
   wordCount: 0
}
```

On the first line of our middleware we declare some default properties to use when the Context doesn't contain them. We declare a default value of 0 for the number of messages and words for a conversation with a user.

```
context.user = Object.assign({}, defaults, request.user.context)
```

Next we merge our defaults with the current context for the user, so we either get our default values we set above or the last values that were stored in the context. We make sure that these defaults are stored into the context.

```
var messageCount = context.user.messageCount + 1;
var words = text.split(" ");
var wordCount = context.user.wordCount + words.length;
```

We calculate the new total number of messages and words the user sent.

```
context.user = Object.assign(context.user, {
   messageCount: messageCount,
   wordCount: wordCount
})
```

We store the new statistics into the context so they can be accessed when the bot sends them to the user.

```
next();
``` 

Finally we call the `next` callback to let the bot know the middleware has finished processing and it can carry on processing the message.

Now the `stats` action should now have these values in the context and should stop printing "undefined".

### Configuring A Store

Right now though if you ran your Bot whenever your server is restarted it would report that you had only sent 1 message which is obviously wrong. This is because right now our Contexts are in memory, when the server is restarted the Bot loses all of the information for the user.

In order to persist the Context the Bot needs a way of storing and retrieving it. To enable this we just need to pass an additional setting when we configure out bot to tell it use the JSON store.

Here we write out the context to a folder structure in our project called `data`, inside it will have json files for the contexts for all of the users, channels and teams

```
var bot = new Pozi.Bot({
   json_file_store: './data'
});
```

## Testing It Out

Now if you send `/stats` to the bot it should tell you how many messages and words you have sent it.

We don't recommend using the JSON store for production since some enviroments won't allow this. We support any of BotKit's storage options for the context, we recommend the [Redis Storage](https://github.com/howdyai/botkit-storage-redis) module.