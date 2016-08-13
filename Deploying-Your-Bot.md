This guide assumes you have read the ["Creating Your First Bot" Guide](Creating-Your-First-Bot).

So we have a Bot that we can talk to and it can respond to us via the command line but this isn't really helpful for the real-world. Right now the user can only use this if they install it.

So lets fix this by connecting it up to a third-party service any user can use to communicate with the Bot without having to install anything. We will be updating the code for our Bot to support communication from Facebook Messenger and deploying this code on Heroku.

## Deploying to Heroku

Before we can start connecting our Bot to Facebook we need to make sure it is avaliable online. The easiest way to do this is via Heroku who make it simple to deploy a BotKit.js Bot and provide a free tier.

Visit https://www.heroku.com/, create an account and then create a new app. Once you have given your app a name you should be presented with a screen with instructions on how to upload your Bot.

![](https://github.com/jcampbell05/BotKit.js/blob/master/assets/heroku.png)

### Install the Heroku Toolbelt

We need to follow the instructions for deploying using Heroku Git, to do this you need to install the [Heroku Toolkit](https://toolbelt.heroku.com/).

Then log in to your Heroku account and follow the instructions to create a new SSH Public Key.

```
$ heroku login
```

### Create a new Git repository

Initialize a git repository for your Bot.

```
$ git init
$ heroku git:remote -a <YourHerokuAppName>
```

### Deploy your Bot

Create a `Procfile` with the following content; This tells Heroku what command to invoke to start your Bot.

```
web: node . 
```

Commit your code to the repository and deploy it to Heroku using Git.

```
$ git add .
$ git commit -am "the humans are dead"
$ git push heroku master
```

Heroku will then take your Bot, detect that is a BotKit.js project and setup the environment. It will give you a URL from where your Bot will be accessible but we still have a little more work to do before we will see anything.

## Creating our Facebook Messenger Application

### Create a Facebook Page

The first thing we need to do is create the Facebook Page the User will use to contact our bot, you can do this [here](https://www.facebook.com/pages/create/).

Skip the steps for uploading a profile picture and filling in the details of the page as you can do that later if needed.

### Create a Facebook Application

The next step is to setup a Facebook Messenger Application which will connect the Page with our Bot.

First create a new Web application [here](https://developers.facebook.com/quickstarts/?platform=web)

![](https://raw.githubusercontent.com/jcampbell05/BotKit.js/master/assets/new-facebook-app.png)

You should then be taken to a "Quick Start for Website" page, at the bottom they will ask you for the URL for your Bot. Enter the one given to you from Heroku when you deployed your Bot.

Once this is done you can then click the skip button at the top of the page which will take you to your newly created Application.

## Hooking up your Bot

### Update the client

Now we will update the configuration of our bot to use the `FacebookMessengerClient`.

```
var config = {
  client: new BotKit.FacebookMessengerClient({}),
  ...
};
```

### Get the Application Secret

Go to your Facebook Application and click the "show" button for the App Secrete. Copy the text that is displayed and add it to your FacebookMessengerClient configuration

```
var config = {
  client: new BotKit.FacebookMessengerClient({
   appSecret: '<YourAppSecret>',
  }),
  ...
};
```

### Add The Messenger Product

Click "Add Product" on the left of the screen and then click the "Get Started" button next to the Messenger option which will be displayed.

Click "Get Started" again and we will be presented with a list of options to configure.

#### Page Access Token

Token

```
var config = {
  client: new BotKit.FacebookMessengerClient({}),
  ...
};
```

#### Web Hooks

Web hook 

```
var config = {
  client: new BotKit.FacebookMessengerClient({}),
  ...
};
```

## Testing it out

```
var config = {
  client: new BotKit.FacebookMessengerClient({}),
  ...
};
```

If we deploy this to Heroku once more we will be able to visit the URL for your bot and see  "Error, wrong validation token".

Then you have successfully got your Bot to run the Facebook Messenger Client.
