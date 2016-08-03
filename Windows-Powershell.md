Windows Powershell Setup
==============
Windows Powershell is Microsoft's answer to the bash shell. 
It's powerful, but isn't as easy to use. Here is the setup procedure.

# Before you start: Execution Policy

Your execution policy will let other scripts run.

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

# 3.2 Themes

    cd ~
    git clone https://gist.github.com/f5b2740846863627881f501425616e6d.git AppData/Roaming/ConEmuSettings/
    cd ~/AppData/Roaming/ConEmuSettings/
    explorer .

Now import this xml file into your ConEmu for the best colour scheme!


    