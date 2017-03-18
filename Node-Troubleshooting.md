### Troubleshooting
Only do these if your node isn't working the way it should be. These will re-install your node and wipe all your settings.

#### Step 1
    $ sudo npm cache clean -f
    $ sudo npm install -g n
    $ sudo n stable
    $ node -v
    $ nvm use v6.0.0
    $ nvm current
#### Step 2 - Extra Dangerous, if nothing works:
    $ n=$(which node);n=${n%/bin/node}; chmod -R 755 $n/bin/*; sudo cp -r $n/{bin,lib,share} /usr/local
    
