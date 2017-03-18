# Sublime Text

Sublime is one of the best text editors in existence, and happens to be my personal favourite. It uses a Python scripting engine, and is written in C++.

### 1. Install Sublime

This assumes you have chocolatey installed.

Windows:

    $ choco install sublime-text-3

Linux:

    $ sudo add-apt-repository ppa:webupd8team/sublime-text-3
    $ sudo apt-get update
    $ sudo apt-get install sublime-text-3

### 2. Install Package Manager

Sublime uses a package manager called "Package Control". Open the sublime console ( CTRL + ` ) and paste the following:

```
import urllib.request,os,hashlib; h = 'df21e130d211cfc94d9b0905775a7c0f' + '1e3d39e33b79698005270310898eea76'; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); urllib.request.install_opener( urllib.request.build_opener( urllib.request.ProxyHandler()) ); by = urllib.request.urlopen( 'http://packagecontrol.io/' + pf.replace(' ', '%20')).read(); dh = hashlib.sha256(by).hexdigest(); print('Error validating download (got %s instead of %s), please try manual install' % (dh, h)) if dh != h else open(os.path.join( ipp, pf), 'wb' ).write(by)

```

### 3. Useful plugins

- https://github.com/benweier/Schemr
- https://github.com/benweier/Themr
- https://github.com/andresmichel/one-dark-theme
- https://github.com/erremauro/TwoDark
- https://github.com/ihodev/a-file-icon