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

_For example if I were cloning the above link I would run `git clone https://github.com/fiskenslakt/A2.git`_

### Setting up the repo

