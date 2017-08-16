### Configuration
- [Switching Ubuntu Time Format](http://ubuntuhandbook.org/index.php/2015/12/time-date-format-ubuntu-panel/)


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
