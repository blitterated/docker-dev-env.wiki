## How to run tmux in a Docker container?

Is it better to do 

```sh
docker run -it --rm dde /bin/bash
tmux
```

or

```sh
docker run -it --rm dde /usr/bin/tmux
```

Doesn't seem to matter. Just running `tmux` on its own picks up on the shell set for the user in `/etc/passwd`

## Let's test this


Create a named container running tmux. __NOTE:__ the image used should already have `tmux` installed.

```sh
docker run -it --name tmux_test dde /usr/bin/tmux
```

Check to see if tmux is running and which shell is running

```sh
ps a
  PID TTY      STAT   TIME COMMAND
    1 pts/0    Ss+    0:00 /usr/bin/tmux
   10 pts/1    Ss     0:00 -bash
   20 pts/1    R+     0:00 ps a
```

See what other shells are available on the image

```sh
cat /etc/shells
# /etc/shells: valid login shells
/bin/sh
/bin/bash
/usr/bin/bash
/bin/rbash
/usr/bin/rbash
/bin/dash
/usr/bin/dash
/usr/bin/tmux
```

Setup the root user to use `dash` shell instead.

```sh
usermod --shell /bin/dash root
```

Bail out of the container so we can restart it

```sh
exit
```

Restart and attach to the container

```sh
docker start --attach -i tmux_test
```

Check again to see if tmux is running and which shell is running

```sh
ps a
  PID TTY      STAT   TIME COMMAND
    1 pts/0    Ss+    0:00 /usr/bin/tmux
    9 pts/1    Ss     0:00 -dash
   14 pts/1    R+     0:00 ps a
```

And we're up and running with `dash` instead. This shows that `tmux` uses the user's default shell.