### GTK Themes
- [OSX Arc Shadow](https://github.com/LinxGem33/OSX-Arc-Shadow)
- [Windows 10 Icons - B00merang](http://b00merang.weebly.com/icon-themes.html)
- [Windows 10 Icons - Github](https://github.com/B00merang-Project/Windows-10-Icons/)
- [SURFN Icons (My personal favourite: green)](https://github.com/erikduboi)

### Must-have apps
```
Variety - Wallpaper Slideshow & Downloader
    $ sudo apt install variety -y

Gnome Tweak Tool
    $ sudo apt install gnome-tweak-tool

Chrome Gnome Shell Extensions
    $ sudo apt-get install chrome-gnome-shell
```


### Fonts
- `sudo apt install ttf-mscorefonts-installer`
- `sudo apt install cabextract`
- `cd ~ && mkdir .fonts`
- `wget -qO- http://plasmasturm.org/code/vistafonts-installer/vistafonts-installer | bash`

### Creating custom desktop launchers
- `sudo add-apt-repository ppa:diesch/testing`
- `sudo apt update`
- `sudo apt install arronax`
- `arronax`
- [Guide & Further instructions](https://askubuntu.com/questions/64222/how-can-i-create-launchers-on-my-desktop)

### ZSH Themes
My favourite ZSH theme is now [bullet-train](https://github.com/caiogondim/bullet-train.zsh).
Make sure you've installed nodeJS first, as this theme integrates with your node installation.

    $ cd $ZSH_CUSTOM 
    $ mkdir themes && cd themes
    $ wget http://raw.github.com/caiogondim/bullet-train-oh-my-zsh-theme/master/bullet-train.zsh-theme

Then change your theme in `~/.zshrc` to `bullet-train`.

    $ nano ~/.zshrc
    (Change theme from robbyrussell to bullet-train)
    $ source ~/.zshrc

Done!


### Gnome Shell Tweaks 
- First, `sudo apt install chrome-gnome-shell` << you will need this if you use chrome.
- [Wifi Refresh Button](https://extensions.gnome.org/extension/905/refresh-wifi-connections/)
