# Run your own personal version of A2 

**Note: You should have already set up your environment, if you have not done this, please go to the wiki page that has instructions for your specific operating system**

### Create your own server

First things first, you should create your own discord server. In the sidebar all the way to the left where all your servers are, scroll to the bottom and click the `+` sign to create a new server.

### Create a bot user

The next step is to create a bot user. Go [here](https://discordapp.com/developers/applications/) and click **Create an application**, and then follow these steps:

1. Give your bot user a name, this can be anything, even A2. Then hit **Save Changes** at the bottom right.

    _note: If too many people have used a specific name, you'll have to chose something else_
1. Navigate to the **Bot** tab in the left sidebar and then click the **Add Bot** button, and then **Yes, do it!** button to confirm.
1. Now navigate to the **OAuth2** tab in the left sidebar.
    
    In the **scopes** section, check the **bot** option. Then in the newly appeared **Bot Permissions** section, check **Administrator**.
1. Now in the **scopes** section, click the **Copy** button to the right of the URL, and then open a new tab in your browser and paste in the URL and go to it.
1. Select your newly made server from the drop down menu.
1. Click the **Authorize** button and then close the tab when prompted.

Congrats! When you go back to your new server, you should see your bot has joined.

_note: The bot will be offline_


***

### Setting up A2

**Note: The following steps will have linux commands for examples. If you would like to do it another way, feel free.**

1. Open up your WSL (or terminal, depending on what OS you're using) and navigate to the `A2/` directory.

    WSL users: `cd ~/home/A2/`
1. Inside will be another `A2/` directory, we will call this the "inner" `A2/` directory, and the parent directory the "outer" `A2/` directory. Navigate to the inner `A2/` directory which should currently only contain the `plugins/` directory.

    WSL users: `cd A2/`
    You may run `ls` afterwards to confirm you only see the `plugins/` directory.
1. Create a file called `config.json` in the current directory (inner `A2/` directory).

    WSL users: `touch config.json`
    You may run `ls` to confirm the file was created if you want.
1. Now open your favorite editor/IDE and open the `config.json` file we just created. Then paste in the following json code:

***

    {
        "token": "YOUR BOT TOKEN HERE",
        "bot": {
            "plugins": [
                "plugins.core"
            ],
            "commands_require_mention": false,
            "commands_prefix": "$",
            "commands_allow_edit": true
        }
    }