Multitasking in Terminal
======

Often you will need to run tasks like node applications from an SSH session, 
and leave them running after you exit. This guide will show you how to do just that.

We will use the ```tmux``` command. 

## TMUX

Tmux is short for "Terminal Multiplexer". It's a way of having multiple terminal
windows open, almost like the concept of workspaces, that you can quickly bring
up and stash away when you need them. To use tmux,

- Ssh into the remote machine
- Start tmux by typing `tmux` into the shell
- Start the process you want inside the started tmux session
- Leave/detach the tmux session by typing **Ctrl+B** and then **D**

## Resuming a session

To resume a tmux session, type ```tmux attach```.

For more information, you can check out this [Online Guide](http://askubuntu.com/questions/8653/how-to-keep-processes-running-after-ending-ssh-session).