# Chocolatey (Windows)

Chocolatey is an awesome package manager (think apt-get for windows!). 

### 1. Configure your powershell

In an Admin Powershell prompt, type

    $ Set-ExecutionPolicy -ExecutionPolicy RemoteSigned

This will make sure your powershell can run web scripts.

### 2. Install Chocolatey

In an Admin Powershell, run the following: 

    $ iwr https://chocolatey.org/install.ps1 -UseBasicParsing | iex

This will download and install chocolatey for you.

### 3. Configure Chocolatey

Chocolatey has now been installed, but we want to change some default settings to make it easier for you to install packages.

    $ choco feature enable -n allowGlobalConfirmation
    $ choco feature enable -n allowEmptyChecksums

That's it! Your chocolatey is now good to go.

-------

### 4.1 Recommended Packages (Development)

    $ choco install git wget cygwin conemu sublimetext3

### 4.2 Recommended Packages (Utility)

    $ choco install ccleaner windirstat kodi 

### 4.3 Recommended Packages (Gaming)

    $ choco install steam battle.net origin 