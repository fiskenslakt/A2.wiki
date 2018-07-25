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

    __note: If you followed the Windows 10 instructions, the A2/ directory should be in your home folder on your C Drive.__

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

***

5. Now go back [here](https://discordapp.com/developers/applications/) and go to the bot user you created.
5. Navigate to the **Bot** tab in the left sidebar and near the top you should see **TOKEN** with **Click to reveal token** underneath.
5. Click the **Copy** button right below that to copy your bot's token, and replace the `YOUR BOT TOKEN HERE` on this line:

    `"token": "YOUR BOT TOKEN HERE",` with the token you just copied.

    **Do not remove the quotes, your token should still be surrounded in double quotes**
5. Save the file and then you're free to close your editor/IDE for now.
5. Finally, go back to your terminal and make sure you're in the inner `A2/` directory.

    WSL users: `cd ~/home/A2/A2/`
5. This next command will bring your bot to life:

    `python3.5 -m disco.cli --config config.json`

**If you get an error from the above command, it means your virtual environment isn't active.  
Activate it by doing `source ~/home/A2/venv/bin/activate` and then run the command in step 10 again.**

***
You can stop the bot at any time by hitting `ctrl + c` while your terminal is in focus. This keyboard shortcut will generally stop most commands/processes. So if you make changes to your bot and want to restart the bot so the changes are active, you'd hit `ctrl + c` in the terminal, and then you'd run the previous command in step 10 again to start it again.