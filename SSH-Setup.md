When using SSH for the first time, you will need to do the following:

    touch ~/.ssh/config
    echo Host * >> ~/.ssh/config
    echo "    UseKeychain yes" >> ~/.ssh/config

This will ensure you won't be prompted for your password every time you use your SSH file.