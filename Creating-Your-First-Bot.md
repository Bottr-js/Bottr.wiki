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
        name: "speak",
        payload: {
          message: request.message
        }
      }

      var newContext = bot.dispatch(action, request)
      callback(newContext)
  }
};
```

This router prepares for the built in "speak" action to be triggered and passes the message that should be sent to the user via the payload.

We tell the bot to dispatch this action and we trigger the callback to say we are finished routing. Ignore the references to the context for now as we will cover them in a future guide.

## Testing it out

If you followed this guide correctly your `index.js` should now look like this:

```
var BotKit = require('./lib/botkit');

var config = {
  client: new BotKit.CLIClient(),
  router: function(bot, request, callback) {

      var action = {
        name: "speak",
        payload: {
          message: request.message
        }
      }

      var newContext = bot.dispatch(action, request)
      callback(newContext)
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