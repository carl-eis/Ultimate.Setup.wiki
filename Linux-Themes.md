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

### Configuration
- [Switching Ubuntu Time Format](http://ubuntuhandbook.org/index.php/2015/12/time-date-format-ubuntu-panel/)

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

    $ wget http://raw.github.com/caiogondim/bullet-train-oh-my-zsh-theme/master/bullet-train.zsh-theme $ZSH_CUSTOM/themes/

Then change your theme in `~/.zshrc` to `bullet-train`.

    $ nano ~/.zshrc
    $ source ~/.zshrc

Done!

### Mouse Acceleration

Note the following text:
```
Section "InputClass"
    Identifier "My Mouse"
    MatchIsPointer "yes"
    Option "AccelerationProfile" "-1"
    Option "AccelerationScheme" "none"
    Option "AccelSpeed" "-1"
EndSection
```

Copy this and make a file at `/usr/share/X11/xorg.conf.d/50-mouse-acceleration.conf` with this content.

#### If this does not work, then try these:
    $ xinput list
    $ xinput list-props <id>
    $ xinput set-prop 'Microsoft Microsoft 3-Button Mouse with IntelliEye(TM)' 'Device Accel Profile' -1
    $ xinput set-prop 'Microsoft Microsoft 3-Button Mouse with IntelliEye(TM)' 'Device Accel Constant Deceleration' 2

More info [can be found here.](https://askubuntu.com/questions/698961/disable-mouse-acceleration-in-ubuntu-15-10)
