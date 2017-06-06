Some useful hints and tips when using cordova, a web wrapper for android / iOS / apps on other platforms .

### Getting Started

Make sure you have nodejs etc installed. Then, install **Cordova Version Manager**:

    $ npm install -g version-manager-cordova-software

Then, add cvm to your path:

Linux / Cygwin users do `export PATH="$HOME/.cvm:$PATH"`

Windows users add `c:\users\myaccount\.cvm;c:\users\myaccount\AppData\roaming\npm` to your path, ABOVE node_modules. Make sure you replace `myaccount` with your account name.

### Install Cordova

cvm works similarly to nvm by creationix. To use it, simply use

    $ cvm install 6.0.0       (or any other version you desire)
    $ cvm list
    $ cvm use 6.0.0

