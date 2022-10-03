# Early draft. Incomplete.

### What happened

1. Tried running `tmux` after s6 initialized, but was only greeted with a blank screen.
1. Ran through all the steps in [s6-TERM-issue.md](), and posted it to the s6-overlay GitHub issues [here](https://github.com/just-containers/s6-overlay/issues/485).
1. Reviewed skarnet's suggestions [below](Filling-in-some-blanks-regarding-terminals-and-ttys)
1. Reviewed source code of progams in s6's init sequence
1. Found a lot of tty related changes happening in s6-linux-init
1. Tied a clue from skarnet to some code where STDIN was reopened as read only
1. Confirmed with lsof in the container
1. Learned a lot about file descript[or|ion] copying/inheritance with linux processes and `fork`
1. Figured out how to reopen STDIN as r/w in Bash
1. Tested it out, and it worked

__TODO:__ Review the following:

* [Session s6, tmux, TERM issue 20221002] bookmarks.
* ~/src/s6/s6-TERM-issue.md

### Some info about ttys in these docs

* [s6-linux-init](https://skarnet.org/software/s6-linux-init/)

* [s6-linux-init-maker](https://skarnet.org/software/s6-linux-init/s6-linux-init-maker.html)










### Filling in some blanks regarding terminals and ttys

Most of this is from a [reply](https://github.com/just-containers/s6-overlay/issues/485#issuecomment-1263035271) from [skarnet](http://skarnet.org) to an [issue](https://github.com/just-containers/s6-overlay/issues/485) I posted on [s6-overlay's GitHub](https://github.com/just-containers/s6-overlay).

* s6-overlay does not set the TERM variable: it purposefully does not inherit any variables from the host. If you see it set to `dumb`, it's probably bash seeing it unset and setting it to `dumb` by default. If you want a different TERM variable, you can set it in your Dockerfile.
* s6-overlay isn't designed to handle interactive sessions. It tries to accommodate interactive containers as best as it can, but there will inevitably be things that don't work perfectly. The reason for this is that the terminal needs to be closed and reopened during the container boot, because s6-overlay's init process does not want to use it as a control terminal - only the CMD may run with a control terminal.
  * [Controlling Terminal of a Process](https://www.gnu.org/software/libc/manual/html_node/Controlling-Terminal.html)
  * s6 init code that closes and reopens the terminal
    * [`reset_stdin()`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init.c#L102-L106)
      * [`call site #1`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init.c#L239)
      * [`call site #2`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init.c#L309)
    * [`kbspecials`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init.c#L71-L88)
      * [`call site #1`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init.c#L316)
      * [`call site #2`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init.c#L324)
* This also interacts poorly with the ad-hoc terminal transmission performed by the `docker` command. Behind the scenes, `docker run -it` does very ugly things to pretend that the container is running directly in your terminal - while it absolutely isn't. This makes it very difficult to support interactive sessions that work in all possible cases; s6-overlay is already jumping through several hoops in order for `^C` to work properly in most cases.
  * TODO: find the hoops for `ctrl-c` (SIGINT) in the code.
* tmux is a third layer of terminal transmission, inside the container. At this point, it would be a miracle if terminals worked perfectly through the whole chain.


# From notes and crib sheets

### Earliest research

tmux not working in Docker

[tmux(1) or screen(1) refuse to start via script invoked via service(8)](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=191869#c0)

> Specifically, it is the absence of the TERM environment variable that causes tmux to produce the above error ("open terminal failed: terminal does not support clear").
>
> The solution is to add TERM to the list of variables provided to (in this case) the child tmux. Globally adding TERM to the list of variables that are passed to service(8) child-scripts seems harmless enough (warranted even; for pedantic properness).

[SO: TERM environment variable not set](https://stackoverflow.com/a/16252511)

> You can see if it's really not set. Run the command `set | grep TERM`.
>
> If not, you can set it like that: `export TERM=xterm`

[SO: TERM environment variable not set](https://stackoverflow.com/a/71222599)

> You can replace :
>
> `export TERM=xterm`
>
> with :
>
> `export TERM=linux`
>
> It works even in kernel with virgin system.

### Setting up for `lsof` and running `tmux`
[List the Open File Descriptors in the Current Bash Session](https://www.baeldung.com/linux/list-open-file-descriptors)

```sh
apt --yes install lsof

lsof -a -d 0-2147483647 -p $$

set | grep TERM

export TERM=xterm

exec 0<>/dev/pts/0

docker kill $(docker ps -q)
```



### `lsof` results

```text
# no s6
COMMAND PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
bash      1 root    0u   CHR  136,0      0t0    3 /dev/pts/0
bash      1 root    1u   CHR  136,0      0t0    3 /dev/pts/0
bash      1 root    2u   CHR  136,0      0t0    3 /dev/pts/0
bash      1 root  255u   CHR  136,0      0t0    3 /dev/pts/0

# s6 initialized
COMMAND PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
bash     61 root    0r   CHR  136,0      0t0    3 /dev/pts/0
bash     61 root    1u   CHR  136,0      0t0    3 /dev/pts/0
bash     61 root    2u   CHR  136,0      0t0    3 /dev/pts/0
bash     61 root  255u   CHR  136,0      0t0    3 /dev/pts/0

root@0a6508df7ebc:~# tty
/dev/pts/0
```

### Heredoc to create a quick test script for resetting STDIN

```sh
cat <<EOF > infdtest
#! /bin/bash
exec 0<&-             # close STDIN
exec 0<>/dev/pts/0    # reopen STDIN as r/w
EOF
chmod +x infdtest     # make it executable
```

### Reply to issue

Went digging through source from `/init` forward until I found this line in [`s6-linux-init.c`](https://github.com/skarnet/s6-linux-init/blob/master/src/init/s6-linux-init.c#L75)

```c
fd = open("/dev/tty0", O_RDONLY | O_NOCTTY) ;
```

Double checked in a container with `lsof`, and it was read only. Instead of `/dev/tty0/` it was on `/dev/pts/0`. That makes sense for a container.

```text
COMMAND PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
bash     61 root    0r   CHR  136,0      0t0    3 /dev/pts/0
bash     61 root    1u   CHR  136,0      0t0    3 /dev/pts/0
bash     61 root    2u   CHR  136,0      0t0    3 /dev/pts/0
bash     61 root  255u   CHR  136,0      0t0    3 /dev/pts/0
```

So I tried reopening STDIN as r/w, and it worked.

```sh
export TERM=xterm
exec 0<>/dev/pts/0
tmux
```

### `.bashrc` issue

This *does not* work if run in `.bashrc`. Not sure why. It does still work when run interactively from the Bash shell.
