# Setting Up Windows
We usually like to do most of our development on linux, but there are some instances where it will be quicker to run your apps on windows.

This guide will take you through installing the things you'll need to get started.

### 1. Install Git
Install [Git for Windows](https://git-scm.com/download/win).
Make sure you allow the git command to show up in your Windows Path. This will allow Powershell and other applications to be able to use git commands. ("Use git from CMD")

### 2. Setting Up Git

You can open Git Bash by searching for it in the windows start menu. All the commands prefixed with a $ sign are typed in git bash, and the dollar sign is not typed.

Open git bash and type these:

    $ git config --global user.name "Your name goes here"
    $ git config --global user.email "you@youremailaddress.com"

This will tell git who you are committing as.

### 3. Node
Before you install node.js, you'll want to install the windows version of Node Version Manager. This will help you switch between different versions of node if you need to do this later.

[Node Version Manager](https://github.com/coreybutler/nvm-windows/releases)

- Download the one called "nvm-setup.zip"
- Extract to a folder, and run the installer.

After installing, **close git bash** and **open it again** to refresh it. After opening again, type

    $ nvm install 7.10.0
    $ nvm use 7.10.0

> Note: If these commands do not work, you may need to restart your PC for nvm to be detected.

Version 7.10.0 is the latest version at the time this guide was written. Hooray! You now have node!

### 4. Bower, Yarn
Installing bower and yarn on windows is simple. 

    $ npm install -g bower
    $ npm install -g yarn

That's it!

========================

###  [5. Bonus - Install Chocolatey](Windows-Chocolatey)

Follow the above link for an easier installation.