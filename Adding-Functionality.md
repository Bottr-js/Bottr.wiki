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

We need to extend our dispatcher for this action, for now we will get the bot to say a placeholder phrase until we implement the real logic.

```
  dispatch: function(action, request) {

      switch (action.type) {
        case "speak":
        this.client.speak(action.message, request.user)
        break

        case "stats":
        this.client.speak("I will show your stats for your echos", request.user)
        break
      }

      return request.context
  }
```

As you can see when the "stats" action is invoked, our bot will say the phrase "I will show your stats for your echos". If you deploy your bot to Heroku and send `/stats` on Messenger you will see it.

## Keeping Track

So now we need to make our bot keep track of the stats for our messages and to print them out. We are going to use the context for this.

The context is an object full of the data used by your Router and Actions to make decisions about what should happen. BotKit.js automatically stores and retrieves the current context for each conversation of a user for you.

When an action is triggered it is given this context and then given the opportunity to return a new context full of new data for any future actions with that user. 

Let start breaking it down.

### Updating The Stats Action

```
var config = {
  ...
  dispatch: function(action, request) {

      var defaults = {
        messageCount: 0,
        wordCount: 0
      }

      var context = Object.assign({}, defaults, request.context)
      var messageCount = context.messageCount + 1;
      var wordCount = context.wordCount + request.message.split(" ").length;

      switch (action.type) {
        case "speak":
        this.client.speak(action.message, request.user)
        break

        case "stats":
        this.client.speak("Total Message Count: " + messageCount, request.user)
        this.client.speak("Total Word Count: " + wordCount, request.user)
        break
      }

      return Object.assign({}, request.context, {
        messageCount: messageCount,
        wordCount: wordCount
      })
  }
};
```

The snippet above is pretty long so lets start breaking it down:

```
var defaults = {
   messageCount: 0,
   wordCount: 0
}
```

On the first line we declare some default properties to use when the Context doesn't contain them. For our `stats` action we declare a default value of 0 for the number of messages and words for a conversation with a user.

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
case "stats":
this.client.speak("Total Message Count: " + messageCount, request.user)
this.client.speak("Total Word Count: " + wordCount, request.user)
break
```

We send these values to the user.

```
return Object.assign({}, request.context, {
  messageCount: messageCount,
  wordCount: wordCount
})
```

Finally we return merge the new values for the context so that they are stored for the next action that is ran. This allows us to keep a rolling counter of the messages and words a user has sent.

### Adding A Context Store

Right now though if you ran your Bot it would keep reporting that you had only sent 1 message which is obviously wrong. This is because right now our Contexts are transient, the Bot creates a fresh one for each message you send and the changes our action makes are discarded once the Bot has finished.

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

This will be our last guide on Routers and Context Stores, you can see a list of all of our implementations in our [documentation](Home#routers).

Next: [Adding Analytics](Adding-Analytics)