## The Basics
Logging into the robot is mostly trivial, simply ssh in as 'yochan'. I highly recommend using tmux to manage multiple commands at one time after logging in. The robots both have sensible defaults, including mouse support if you ssh in with the '-X' flag or use the ssh config  provided on this page.

### Tmux
All tmux commands begin with a prefix, `<Ctl-b>` by default, followed by one or more keys. If you have mouse support on, you can click around through panes (screen splits) and windows (pages of panes), and selecting text will result in copying it (unless you are affected by a certain terminal bug, workaround by holding shift). Useful commands:

- `<Ctl-b>"` - Split horizontally
- `<Ctl-b>%` - Split vertically
- `<Ctl-b><space>` - Change up pane layout
- `<Ctl-b><arrows>` - Move between panes; shift or ctl to resize.
- `<Ctl-b>z` - Show only the current pane
- `<Ctl-b>c` - Make a new window
- `<Ctl-b>w` - Switch between windows
- `<Ctl-b>s` - Show other sessions from other users


### SSH Convenience
Some defaults to help out:
```
Host EN4102960 EN4102960.local robot robot.local
    User yochan
    ForwardX11 yes 
```

To bypass the password, you can use keyfiles, which let the host recognize your user. Generate a keyfile using `ssh-keygen -t rsa` and send it to the each computer using `ssh-copy-id yochan@HOSTNAME`



