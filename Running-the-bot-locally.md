# Run your own personal version of A2 

**Note: You should have already set up your environment, if you have not done this, please go to the wiki page that has instructions for your specific operating system**

First things first, you should create your own discord server. In the sidebar all the way to the left where all your servers are, scroll to the bottom and click the `+` sign to create a new server.

First you need to create your own bot on Discord itself, which will run A2's code. To do this, you'll need to be logged into your Discord account on the browser and then navigate to [My Apps](https://discordapp.com/developers/applications/me).  
1. Click the button "New App", enter any name you wish for your bot and click "Create App".
2. Scroll down and click "Create a Bot User" and confirm.
3. You need to keep track of the bot user token which can be shown by clicking the "click to reveal" next to the token field. Save the token (the long string of characters) somewhere.
4. Create your own Discord server using the Discord application.
5. Follow [this short guide](https://github.com/jagrosh/MusicBot/wiki/Adding-Your-Bot-To-Your-Server) to add the bot to your own server.

### Configuring and running the bot on your server.
1. Navigate to the directory containing the files cloned from the [A2 repository](https://github.com/fiskenslakt/A2).
The folder structure should look like this:
```
A2/
  .git/
  .gitignore
  LICENSE
  README.MD
  A2/
    plugins/
      __init__.py
      core.py
```
2. Inside the inner folder `A2` that contains the `plugins` folder create a new file named `config.json`.
Like so:
```
A2/
  plugins/
    config.json
    __init__.py
    core.py
```
3. Open `config.json` and paste the following code to it.
```
{
    "token": "MY_TOKEN",
    "bot": {
    "plugins": [
        "plugins.core"
    ],
    "commands_require_mention": false,
    "commands_prefix": "$",
    "commands_allow_edit": true
    }
}
```
4. Modify the line `"token": "MY_TOKEN",` by substituting `MY_TOKEN` with your previously saved bot user token.
5. Type `python -m disco.cli --config config.json` in your terminal to start up the bot. If everything is working the bot should appear online.
6. Further reading and example command code snippets: https://b1naryth1ef.github.io/disco/