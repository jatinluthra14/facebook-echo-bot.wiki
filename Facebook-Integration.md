## Developer Account

Start by creating a developer facebook account. Create a new App which includes Facebook's Messenger Product.

## WebHook

Everything that happens to your Messenger bot is sent as an event to your webhook. This is where your code lives, and is the core of your Messenger Platform integration, where you will receive, process, and send messages.

Facebook-echo-bot serves as webhook on a certain port. This port must be visible through the internet i.e. It must not be hidden behind a firewall.

## Setting up the app

Now configure the app by generating an access token for the page you want the bot to work on. An access token is an opaque string that identifies a user, app, or Page and can be used by the app to make graph API calls. Configure the app to see your webhook. There is also a verify token which is a string of your choice. This token makes sure that only Facebook app is communicating with your webhook. Save the changes to your app.

## Done

Congratulations, Your app is configured successfully with your bot. Now start conversing on the Facebook Page and start developing it for more situations.