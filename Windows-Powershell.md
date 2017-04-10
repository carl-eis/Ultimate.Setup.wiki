Windows Powershell Setup
==============
Windows Powershell is Microsoft's answer to the bash shell. 
It's powerful, but isn't as easy to use. Here is the setup procedure.

> Note: All of the below commands are run in Windows Powershell with Administrative Permissions. I recommend following my setup guide for ConEmu and run Powershell within ConEmu for best results.

# Before you start: Execution Policy

Your execution policy will let other scripts run. Open an Administrative powershell and run the following command: 

    Set-ExecutionPolicy -ExecutionPolicy RemoteSigned

# 1. Install PSGET
PSGET is like apt-get, it is a package controller that makes it easier to 
install things into powershell.

    (new-object Net.WebClient).DownloadString("http://psget.net/GetPsGet.ps1") | iex

# 2. Setup GIT Correctly 

You will need to install git again, and give Windows CMD access to the Git command.
> Alternatively, you can also just set up GIT in your windows path manually, but this
is more difficult.

# 3.1 Recommended Packages

    Install-Module pscx
    Install-Module PSColor
    Install-Module posh-git
    Install-Module oh-my-posh
    Install-Module -ModuleUrl https://github.com/powerline/fonts/archive/master.zip

# 3.2 Themes (ConEmu)

> Notes: The second command below will clone one of my pre-made colour themes to your AppData directory. Please make sure it will end up in the right place. You're welcome to switch to your own / default conEmu theme as this one is optimised for PowerShell to make it feel more like OhMyZsh.

    cd ~
    git clone https://gist.github.com/f5b2740846863627881f501425616e6d.git AppData/Roaming/ConEmuSettings/
    cd ~/AppData/Roaming/ConEmuSettings/
    explorer .

Now import this xml file into your ConEmu for the best colour scheme!

# 3.3 Fonts

It's worth noting that you'll likely need to set your conEmu font to "Ubuntu Mono for Powerline" for the "Zsh-like" prompt to show up correctly. It contains some extra symbols not included in most windows fonts.

[You can find them here.](https://github.com/powerline/fonts) 

Please note you will need to install the fonts manually, the github readme instructions are written only for linux.