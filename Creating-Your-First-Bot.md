For this guide we will be building a simple bot that repeats what the user sends to it. Before we begin you will need to use the ["Creating A New Project" Guide](Creating-a-new-project), to create a new `EchoBot` project.

All of the code for our bot will belong in the `index.js` this is the default entry point when node is ran. Before we can write can start building anything we will need to pull in BotKit.js, to do that add this to the start of your index.js file:

```
var BotKit = require('./lib/botkit');
```

This will load the BotKit.js library into the global variable `BotKit`. Now we've done this we need to construct a Bot and tell it to start.

To do that we need to add these lines to the file:

```
var config = {};
var bot = new BotKit.Bot(config);
bot.start();
```

Now if you tried to run `node .` you will be given an assertion error, this is because we are missing three key components the `Client`, the `Router` and a `Dispatcher`.

All we need to do is update the configuration object we passed into the Bot to provide these.

## Client

The client is the interface for the outside world, it handles receiving input from the user and sending feedback back from the bot.

For this example we are going to use the built in command line client which provides a simple REPL interface for testing our bot. 

To provide this client to the bot we just need to provide a `client` key with a newly constructed `CLIClient` object:

```
var config = {
  client: new BotKit.CLIClient()
};
```

1 down, 2 to go

## Router

Out next step is to provide a router, this is a function which will take input received from a user and will inform the bot as to what it should do next.

Since all our bot will be doing is repeating the user, we can implement a basic router ourselves. Here we have added a simple router function to our configuration.

```
var config = {
  ...
  router: function(bot, request, callback) {

      var action = {
        "type": "speak",
        "request": request,
        "message": request.message
      }

      var newContext = bot.dispatch(action, request)
      callback(newContext)
  }
};
```

This router creates a new action to be performed containing the type and the text the bot should say.

We tell the bot to dispatch this action (using the dispatcher) and we trigger the callback to say we are finished routing. Ignore the references to the context for now as we will cover them in a future guide.

## Dispatcher

The dispatcher like it's name is in charge of dispatching or handling actions that the router has decided the bot needs to perform.

You can implement as many actions as you like but you should at least implement the "speak" action as it is part of the standard set of actions triggered by the built in Routers of BotKit.js.

For this example we will implement this speak action so that the bot can send back the repeated text to the user. This would look something like this.

```
var config = {
  ...
  dispatch: function(action, request) {
      this.client.speak(action.message, request.user)
      return request.context
  }
};
```

Here we tell the client to speak the message provided to us in the action and then we return a context back to the bot (again ignore this for now).

And thats it.

## Testing it out

If you followed this guide correctly your `index.js` should now look like this:

```
var BotKit = require('./lib/botkit');

var config = {
  client: new BotKit.CLIClient(),
  router: function(bot, request, callback) {

      var action = {
        "type": "speak",
        "message": request.message
      }

      var newContext = bot.dispatch(action, request)
      callback(newContext)
  },
  dispatch: function(action, request) {
      this.client.speak(action.message, request.user)
      return request.context
  }
};

var bot = new BotKit.Bot(config);
bot.start();
```

If you now run `node .` you should get a REPL prompt which when you type in a message and hit enter, the bot should repeat it.

<p align="center">
<img alt="BotKit" src="https://raw.githubusercontent.com/jcampbell05/BotKit.js/master/assets/repl.png" height="200" />
</p>

To see our list of built in Routers, read our [documentation](Home#routers).

Next: [Deploying Your Bot](Deploying-Your-Bot)