# Running the bot after following all other instructions

So you've followed all the instructions but now you don't remember how to run the bot outside the context of those instructions. Simply do the following:

note: These instructions are catered to people who are using the WSL, if you didn't, you may have to do something slightly different. If you're unsure, you can get support in the discord.

1. Navigate to the inner A2/ directory.

    `cd ~/home/A2/A2/`
1. Activate the virtual environment.

    `source ~/home/A2/venv/bin/activate`
1. Start the server.

    `python3.5 -m disco.cli --config config.json`

### Tip (adding an alias)

You can combine all these commands into one command called `a2` by doing the following:

    echo "alias a2='cd ~/home/A2/A2/; source ~/home/A2/venv/bin/activate; python3.5 -m disco.cli --config config.json'" >> ~/.bash_aliases

**Note: The command above is ONE command, copy paste then entire thing.**

After running that last command, you can close your WSL and then open it again and you will now have a command called `a2` that will do everything required to run the bot. Thus you can use this single command to run the bot from now on.

### Example config.json:
```
{
    "token": "YOUR BOT TOKEN HERE",
    "bot": {
	"plugins": [
	    "plugins.core",
	    "plugins.util",
	    "plugins.fun"
	],
	"commands_require_mention": false,
	"commands_prefix": "$",
	"commands_allow_edit": true,
	"levels": {
	    "170208380739256320": 500,
	    "115041170790416388": 500
	}
    }
}
```