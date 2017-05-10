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

### 3. Package Management
Apt-Cyg is to windows as apt-get is to linux. apt-cyg will help you install command line tools and programs compiled specifically for cygwin. Don't understand? Just install it, you'll learn later.

    $ wget https://raw.githubusercontent.com/transcode-open/apt-cyg/master/apt-cyg /usr/bin/

Now test it out! This command will install the nano text editor

    $ apt-cyg install nano
    $ nano

### 4. Install OhMyZsh
    
    $ curl -L http://install.ohmyz.sh | sh

You should be able to start zsh by typing

    $ zsh

### 5. Install Ubuntu Mono for Powerline

Ubuntu Mono is a nice linux-y console font, much better than the windows font. First download the font.

    $ git clone https://github.com/pdf/ubuntu-mono-powerline-ttf.git ~/.fonts/ubuntu-mono-powerline-ttf 
    $ explorer ~/.fonts/ubuntu-mono-powerline-ttf

Right click on the **Ubuntu Mono for Powerline** font and select install. Be careful not to accidentally install the **italic** or **bold** variants.

Now that the font is installed, you can set your font to **Ubuntu Mono for Powerline** in the ConEmu Settings.

### 5.1 Create a ZSH task

If all is well, you will be able to create a zsh task in conEmu settings. Open **Settings**. Under **Startup**, click **Tasks** and add a new task. Use **Bash::zsh** as the name of the task. In the commands window, paste the following text: 

    set CHERE_INVOKING=1 & %ConEmuDrive%\cygwin64\bin\zsh --login -i -new_console:C:"%ConEmuDrive%\cygwin64\Cygwin.ico"

Next, click on **Startup**. You'll be able to set **zsh** as your default shell when you open conEmu. Hooray!

### 5.2 Change your ZSH theme

The best and most widely used theme for ZSH is agnoster, but your default theme is robbyrussel. Have no fear!
You will use **nano**, a command line text editor, to edit this config file and change your theme.

    $ nano ~/.zshrc

Scroll down to the line where it shows your theme(use the arrow keys or PageUp and PageDown to scroll in nano.)
Change your theme from robbyrussel to agnoster.
Press **Ctrl+O** and then **Enter**.
Press **Ctrl+X** and then **Enter**.

Done!

### 6. For your sanity
Please change the default editor to NANO. Please. Just do it.

    $ git config --global core.editor "nano"

