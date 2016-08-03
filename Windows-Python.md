Python on Windows
==========

# 1. [Download Python](https://www.python.org/ftp/python/2.7.10/python-2.7.10.msi)

# 2. Get the setup tools

    mkdir ~/Programs/Python
    cd ~/Programs/Python
    wget https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py
    python ez_setup.py

# 3. Install Pip

    cd ~/Programs/Python
    wget https://bootstrap.pypa.io/get-pip.py
    python get-pip.py

# 4. Install VirtualEnv

    pip install virtualenv
    