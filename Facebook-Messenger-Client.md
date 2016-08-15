This client implements a Web Server configured to handle communication to and from your Bot via Facebook Messenger.

```
var config = {
  client: new BotKit.FacebookMessengerClient({
    appSecret: <Your App Secret>,
    pageAccessToken: <Your Page Access Token>,
    validationSecret: <Create Validation Secret For Validating Web Hooks>
  })
}
```

<p align="center">
<img alt="BotKit" src="https://raw.githubusercontent.com/jcampbell05/BotKit.js/master/assets/chat.png" height="300" />
</p>