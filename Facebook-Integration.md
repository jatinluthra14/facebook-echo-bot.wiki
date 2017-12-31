## Developer Account

Start by creating a [Facebook Developer account](https://developers.facebook.com/). Create a new App which includes Facebook's Messenger Product.

## WebHook

Everything that happens to your Messenger bot is sent as an event to your WebHook. This is where your code lives, and also the core of your Messenger Platform integration, where you will **receive**, **process** and **send** messages.

[facebook-echo-bot](https://github.com/jboss-outreach/facebook-echo-bot) serves as WebHook on a certain port. This port must be visible through the internet i.e. It must not be hidden behind a firewall.

## Setting up the app

Now configure the app by generating an access token for the page you want the bot to work on. An access token is an opaque string that identifies a user, app or Page and can be used by the app to make [Graph API](https://developers.facebook.com/docs/graph-api/) calls. Configure the app to see your WebHook. There is also a verify token which is a string of your choice. This token makes sure that only Facebook app is communicating with your WebHook. Save the changes to your app.

## Working with Bot

Congratulations, Your app is configured successfully with your bot. Now start conversation on the Facebook Page and start training it for more situations.