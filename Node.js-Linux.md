
# Setup Node Environment

Setup the basics for a Node.js development environment.

## Install Node Version Manager

Node version manager keeps your node environments contained, and allows you to switch between multiple different versions of NodeJS on demand.

#### If you are using Bash,

    $ curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.34.0/install.sh | bash

#### If you are using zsh ([highly recommended!](https://ohmyz.sh/))

    $ curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.34.0/install.sh | zsh

Alternatively, install it manually:

    $ git clone https://github.com/creationix/nvm.git ~/.nvm
    $ source ~/.nvm/nvm.sh

## Install Node.js
#### Grab latest node.js version in terminal

    $ nvm install v10.15.1
    
#### List all installed node.js versions 

    $ nvm ls
    
#### Select the latest version of node for use

    $ nvm use v10.15.1

#### Alias the latest version of node as your default

	$ nvm alias default v10.15.1
    
## Troubleshooting 

If something goes wrong, run these commands

    $ nvm ls
    $ nvm use stable
    $ nvm install stable

