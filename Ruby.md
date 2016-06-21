### 3. Setup Ruby Environment

Setup the basics for a Ruby development environment for work using gems, Rails and other Ruby based tools.

#### 3.1  Install `rbenv`

`rbenv` is a brilliant tool for managing different versions of ruby on different projects and different gemsets (set of ruby plugins) over different projects.

First we download it by cloning the repo:
      
    $ git clone https://github.com/sstephenson/rbenv.git ~/.rbenv

Then we add it to our `zsh` path so that we can use it in terminal.

    $ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.zshrc
    $ echo 'eval "$(rbenv init -)"' >> ~/.zshrc

Finally we check that the whole process worked:

    $ type rbenv
        
#### 3.2  Install `ruby-build` and `gem-rehash`  for `rbenv`

Now we can manage different ruby versions and gems very easily though we still need an easier way to install them in the first place. Enter `ruby-build` and `gem-rehash`. 

Once again we clone the repos:
    
    $ git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
    
    $ git clone https://github.com/sstephenson/rbenv-gem-rehash.git ~/.rbenv/plugins/rbenv-gem-rehash

For a list of available ruby versions run:

    $ rbenv install -l

Pick the appropriate one and install it with:
    
    $ rbenv install 2.1.2
    $ rbenv install [version number]

To set the newly installed version as your global ruby version run:

    $ rbenv global 2.1.2
    $ rbenv global [version number]

Installing gems globally should now be equally easy.
 For example to install Rails (one of the our favourite web frameworks) simply run:

    $ gem install rails