### 4. Setup Node Environment

Setup the basics for a Node.js development environment for work using npm packages, Meteor, Express.js, Harp.js and other Node based tools.

#### 4.1  Install `nvm`

If you are using Bash,

    $ curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.31.0/install.sh | bash

If you are using Zsh (PLEASE use it!)

    $ curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.31.0/install.sh | zsh

Alternatively, install it manually:

    $ git clone https://github.com/creationix/nvm.git ~/.nvm
    $ source ~/.nvm/nvm.sh

### 5. Install Node.js
#### 5.1 Grab latest node.js version in terminal
    $ nvm install node
#### 5.2 List all installed node.js versions 
    $ nvm ls
#### 5.3 Select the latest version of node for use
    $ nvm use v6.0.0
    (or whichever version it is you desire)
#### 5.4 Troubleshooting node install
    $ nvm ls
    $ nvm use stable
    $ nvm install stable

### Other packages to install

    $ npm install -g bower yarn pm2 