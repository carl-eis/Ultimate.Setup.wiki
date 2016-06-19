#Setting Up Windows
We usually like to do most of our development on linux, but there are some instances where it will be quicker to run your apps on windows.

This guide will take you through installing 
- chocolatey
- git
- node.js
- Sublime Text 3
- Node package manager
- Bower 
- Grunt

You can do most other npm related things from git bash.

###1. Git Gud
Install [Git for Windows](https://git-scm.com/download/win)

###2. Setting Up Git
Make sure you choose "use git only from git bash" in the install.  

>You can open Git Bash by searching for it in the windows start menu. All the commands prefixed with a $ sign are typed in git bash, and the dollar sign is not typed.

Then, open git bash and type these:

    $ git config --global user.name "Your name goes here"
    $ git config --global user.email "you@youremailaddress.com"

This will tell git who you are committing as.

###3. Node
Before you install node.js, you'll want to install the windows version of Node Version Manager. This will help you switch between different versions of node if you need to do this later.

[Node Version Manager](https://github.com/coreybutler/nvm-windows/releases)

After installing, do 

    $ nvm install 6.2.2
    $ nvm use 6.2.2

Version 6.2.2 is the latest version at the time this guide was written. Hooray! You now have node!

###4. Bower
Installing bower on windows is simple. 

    $ npm install -g bower

That's it!