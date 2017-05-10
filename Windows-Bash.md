# Setting up a nice terminal in windows
We have everything set up on windows. Great! But let's make it look more like linux.

### 1. Install [CygWin](https://www.cygwin.com/setup-x86_64.exe)
CygWin is a linux terminal emulator for windows. It can do way more than git bash.
Remember to select these specifically:
- Nano
- ZSH
- Git
- Curl
- Wget


### 2. Install [ConEmu](https://www.fosshub.com/ConEmu.html/ConEmuSetup.170402.exe)
Use CygWin as the default shell. We will change this later.

-------

# Package Management
Apt-Cyg is to windows as apt-get is to linux. apt-cyg will help you install command line tools and programs compiled specifically for cygwin. Don't understand? Just install it, you'll learn later.

    $ wget https://raw.githubusercontent.com/transcode-open/apt-cyg/master/apt-cyg /usr/bin/

Now test it out! This command will install the nano text editor

    $ apt-cyg install nano
    $ nano

------

# Theming

### 4. Install Antigen

Antigen is a wrapper for OhMyZsh, a prompt theming tool. We will make your prompt look really nice.

    $ zsh    
    $ curl -L git.io/antigen > antigen.zsh
    $ source antigen.zsh
    $ rm -rf ~/.zshrc
    $ wget -O ~/.zshrc https://git.io/v9XUp 
    $ source ~/.zshrc

> Note: If you get ANY errors, try `apt-cyg install git` first - this should install the cygwin version of git, then run these commands again. Remember to `apt-cyg remove git` when you are done with this setup guide, to revert to using the windows version of git.

### 5.1 Install Powerline Fonts

Oh My Zsh uses funky symbols in your prompt. Most fonts don't have these, so you will need a patched font.
My personal favourite is **Meslo LG S Regular for Powerline**.

    $ wget https://github.com/powerline/fonts/raw/master/Meslo%20Slashed/Meslo%20LG%20S%20Regular%20for%20Powerline.ttf ~/.fonts/meslo-powerline-ttf
    $ explorer ~/.fonts/meslo-powerline-ttf

Right click on the **Meslo LG S Regular for Powerline.ttf** font and select install. Be careful not to accidentally install the **italic** or **bold** variants.

Now that the font is installed, you can set your font to **Meslo LG S Regular for Powerline** in the ConEmu Settings. You may have to restart ConEmu for the new font to show in the list.

### 5.2 Create a ZSH task

If all is well, you will be able to create a zsh task in conEmu settings. Open **Settings**. Under **Startup**, click **Tasks** and add a new task. Use **Bash::zsh** as the name of the task. In the commands window, paste the following text: 

    set CHERE_INVOKING=1 & %ConEmuDrive%\tools\cygwin\bin\zsh --login -i -new_console:C:"%ConEmuDrive%\tools\cygwin\Cygwin.ico"

Next, click on **Startup**. You'll be able to set **zsh** as your default shell when you open conEmu. Hooray!

### 5.3 ConEmu Color Scheme

> Warning! This step is for advanced users only. This may break your conemu installation - if it does, you will need to edit conEmu.xml and change the path of your cygwin for it to work again. I have included the fix below if you encounter this.

I've made a personalised color scheme for you to use. You can install it by doing the following:

    $ cd $APPDATA
    $ rm -rf ConEmu.xml
    $ wget -O ConEmu.xml https://git.io/v9XkA

You will need to close and re-open ConEmu for this change to take effect.

> If you get errors, it is usually because you installed cygwin to somewhere other than c:/tools/cygwin/ - you will need to edit your conemu.xml theme file and replace all occurences of tools/cygwin with the path to your cygwin installation.


----

# More configuration

### For your sanity
Please change the default editor to NANO. Please. Just do it.

    $ git config --global core.editor "nano"

----

### Tips - Using Nano

**Nano** is a command line text editor which you can use to edit your config file and change your theme.

    $ nano ~/.zshrc

Scroll down to the line where it shows your theme(use the arrow keys or PageUp and PageDown to scroll in nano.)

Change your theme from robbyrussel to agnoster, or whatever theme suits your fancy.

Press **Ctrl+O** and then **Enter**.

Press **Ctrl+X** and then **Enter**.

Done!