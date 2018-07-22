# How to set up your environment in Windows 10

### Install the linux subsystem

1. Follow the instructions here for installing the linux subsystem and make sure to pick ubuntu as your distro: [Windows 10 Installation Guide](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

1. Now that you have the WSL (windows subsystem for linux) installed, you must point your home directory to your C Drive. To do that, run the following command (replacing <your windows username> with your windows username):

    `ln -s /mnt/c/Users/<your windows username>/ home`

    **EXAMPLE IF MY WINDOWS USERNAME WAS `Fisk`:** `ln -s /mnt/c/Users/Fisk/ home`

    _note: there is a space between `Fisk/` and `home`_

1. Navigate to your home directory: `cd home`

### Installing pip3 and virtualenv

1. Run the command `sudo apt update`
1. Run the command `sudo apt install python3-pip` and type `y` when prompted.
1. Run the command `sudo pip3 install virtualenv`

### Cloning the your fork

By now you should have forked this repo. If not, go back here: [Forking the repo](https://github.com/fiskenslakt/A2/wiki/How-to-contribute#forking-the-repo)

Navigate to your fork of the repo and and click the **Clone or download** drop down button on the right.
**Make sure you use HTTPS unless you've set up ssh.**

![Example](https://i.imgur.com/GSVzrhe.png)

Click the clipboard button to the right of the URL to copy it and run the following command in your WSL terminal:
`git clone <URL>`

_For example if I were cloning the above link I would run:_

`git clone https://github.com/fiskenslakt/A2.git`

### Setting up the repo

1. Navigate to your cloned repo: `cd ~/home/A2/`
1. Add the original repo as your upstream so your fork can continue to be up to date with it:

    `git remote add upstream https://github.com/fiskenslakt/A2.git`
1. Download objects and refs from upstream:

    `git fetch upstream`
1. Update your fork with any changes that have been made to the main repo:

    `git pull upstream master`

Note: The command in step 4 should be repeated often to keep up to date with any changes that are made. You can run it every time before you start making your own changes to make sure you're up to date. If no changes have been made, nothing will happen, so you might as well just do it as often as possible to avoid conflicts.

### Pushing your changes

Note: If in step 4 above, there were changes and executing `git status` shows that your local files are ahead of your forked repo, you would also push these changes (even though you yourself didn't make them).

You can do that with: `git push origin master`

When you add, delete, or modify any files, you have to push those local changes to your fork on github. While you should learn how to use `git` on your own from here, this is a brief overview of what you'll be doing:

1. Check if your local files are ahead your fork:

    `git status`
1. If they are, stage your changes with:

    `git add <file>` or `git add .` (to add everything)

1. Commit your changes (Please provide a meaningful commit message: [How to write a commit message](https://gist.github.com/robertpainsi/b632364184e70900af4ab688decf6f53))

    `git commit -m "Your commit message here"`
1. Push your changes:

    `git push origin master`

Alternatively you can combine steps 2 and 3 with the following command:

`git commit -am "Your commit message"`

_Note: This will stage all **modified** files and not new files you have yet to add with `git add <file>`_

### Installing the disco library

**Before doing step 1, make sure you are in the A2/ directory.  
If you're unsure, execute `cd ~/home/A2/`**

1. First you must create your virtual environment:

    `virtualenv venv`
1. Now activate your virtual environment by doing:

    `source venv/bin/activate`

    _Note: You'll know the previous command worked if the prompt is now prefixed with `(venv)`_
1. Install the disco library and its dependencies:

    `pip3 install -r requirements.txt`

Congratualtions! Your environment has been successfully set up. Refer to **Running the bot locally** page to continue.