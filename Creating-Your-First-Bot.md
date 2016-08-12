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

## Dispatcher