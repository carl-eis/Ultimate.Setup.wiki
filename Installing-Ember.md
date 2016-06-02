###6. Install Ember
###6.1 Install Ember Globally
    $ sudo npm install -g ember-cli

###7. Troubleshooting
Only do these if your node isn't working the way it should be. These will re-install your node and wipe all your settings, especially 7.2

####7.1
    $ sudo npm cache clean -f
    $ sudo npm install -g n
    $ sudo n stable
    $ node -v
    $ nvm use v6.0.0
    $ nvm current
####7.2 Extra Dangerous, if nothing works:
    $ n=$(which node);n=${n%/bin/node}; chmod -R 755 $n/bin/*; sudo cp -r $n/{bin,lib,share} /usr/local
    
###DONE!