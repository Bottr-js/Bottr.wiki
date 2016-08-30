It should only take three simple steps to get up and running with Pozi.

Install Node & NPM using Homebrew
```
$ brew install node
```

Install the Pozi command line tool

```
npm install -g pozi-cli
```

Create a new project folder and initialise a new project
```
$ mkdir <YourBotName> && cd !$ && pozi-cli init
```

Your project should have a `index.js` which declares a basic bot.

If you run `pozi-cli test` and send it something the bot should reply with a response that indicates we haven't taught it to do anything yet.

Next: [Creating Your First Bot](Creating-Your-First-Bot).