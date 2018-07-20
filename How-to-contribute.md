# How to contribute to the A2 bot

### Submitting an issue

One simple way of contributing is submitting issues. Whether it's something small like a typo, or something big like a bug in the code. You can also submit issues for things like when you expect something to  have some sort of functionality but that specific thing is behaving differently than you expect. 

If you think you've encountered some sort of issue but don't want (or think you can) solve it yourself, go to the issues tab (right next to the <>Code tab) at the top and submit it.


***

### Creating a pull request

If you want to add a feature, or fix a bug or anything else directly, you can create a pull request. What this means is to have your own copy of the repository (called a fork), and make changes to it. Once you've made your changes and you're happy with them, you can go back to the original repository and click the **New pull request** button. More information here <https://help.github.com/articles/creating-a-pull-request-from-a-fork/>.


***

## Forking the repo

If you've decided to do the second option, you'll want to fork the repo. You can do that by pressing the **Fork** button on the top right. This will create a copy of the repo on your github account, and it will live alongside your other personal repositories.

### Testing your changes

Unless you're really confident with the disco-py library, you'll likely want to create your own discord bot to test out your changes and make sure they work before you try merging it with the main branch. If you want to do that, You must do the following:

1. Have a linux environment set up with python3.5 and pip3 installed (Don't worry windows and MacOS users)
1. Fork the repo
1. Install and setup virtualenv
1. Create your own discord server
1. Create a bot user account
1. Install disco-py and setup a config file with your bot token in it

This may seem daunting at first, but you only have to do it once, and then you're set to make as many contributions as you please.

If you're not currently using some distribution of linux but rather Windows or MacOS instead, you're not out of luck. Getting your environment setup will just require a few extra steps.

_Note: If you're not using either some linux distro, Windows 10, or MacOS, you're on your own._