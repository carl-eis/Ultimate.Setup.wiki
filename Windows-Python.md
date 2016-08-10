Python on Windows
==========

# 1. [Download Python](https://www.python.org/ftp/python/2.7.10/python-2.7.10.msi)
Follow the installation by choosing all the default settings, until you're finished.

# 2. Get the setup tools

    mkdir ~/Programs/Python
    cd ~/Programs/Python
    explorer .

Then, download [ez_setup.py](https://bootstrap.pypa.io/ez_setup.py) into your current directory.
After this, use

    python ez_setup.py

# 3. Install Pip

    cd ~/Programs/Python
    explorer .

Download [get-pip.py](https://bootstrap.pypa.io/get-pip.py) into your current directory.
After this, use

    python get-pip.py

# 4. Install VirtualEnv

    pip install virtualenv
    