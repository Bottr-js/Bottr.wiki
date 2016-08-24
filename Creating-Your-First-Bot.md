For this guide we will be building a simple bot that repeats what the user sends to it. Before we begin you will need to use the ["Creating A New Project" Guide](Creating-a-new-project), to create a new `EchoBot` project.

All of the code for our bot will belong in the `index.js` this is the default entry point when node is ran. Before we can write can start building anything we will need to pull in Pozi, to do that add this to the start of your index.js file:

```
var Pozi = require('pozi');
```

This will load the Pozi library into the global variable `Pozi`. Now we've done this we need to construct a Bot and tell it to start.

To do that we need to add these lines to the file:

```
var bot = new Pozi.Bot();
bot.spawn();
```

Now if we run `node .` we should be shown a prompt in the command line where we can enter in messages, however nothing will happen just yet.

## Hello World

In order to get our bot to respond to our messages we need to define an action it can perform. In this example we will get it to reply with 'Hello World' for each message the user sends.

```
bot.on('message_received', function(bot) {
  bot.reply('Hello World')
})
```

## Testing it out

If you followed this guide correctly your `index.js` should now look like this:

```
var Pozi = require('pozi');
var bot = new Pozi.Bot();

bot.on('message_received', function(bot) {
  bot.reply('Hello World')
})

bot.spawn();
```

If you now run `node .` you should get a REPL prompt which when you type in a message and hit enter, the bot should repeat it.

<p align="center">
<img alt="BotKit" src="https://raw.githubusercontent.com/jcampbell05/BotKit.js/master/assets/repl.png" height="200" />
</p>

To see our list of built in Routers, read our [documentation](Home#routers).

Next: [Deploying Your Bot](Deploying-Your-Bot)