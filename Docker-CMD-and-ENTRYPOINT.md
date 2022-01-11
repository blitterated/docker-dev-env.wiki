Quick memory jog for how CMD and ENTRYPOINT work whether alone or together


## CMD
CMD is overridable, and is intended to provide a default executable and/or default arguments for a container.

### CMD forms

From the [Docker documentation for CMD](https://docs.docker.com/engine/reference/builder/#cmd):

> The CMD instruction has three forms:
>
> - CMD \["executable","param1","param2"\] (exec form, this is the preferred form)
> - CMD \["param1","param2"\] (as default parameters to ENTRYPOINT)
> - CMD command param1 param2 (shell form)

The first and second forms are Exec Form and are both parsed as JSON. The third form is Shell Form. Its command gets passed to `/bin/sh -c` by default.

I'll cover the first and third forms, CMD exec and CMD shell, here. The second form, ENTRYPOINT default params, I'll cover in its own section.

#### CMD Exec Form


First, build a default Ubuntu image that, by default, runs bash with the exec form.

```sh
cat <<"EOF" > Dockerfile
FROM ubuntu

CMD ["/bin/bash"]
EOF
```

Build the image

```sh
docker build -t cmd_exec .
```

Run the image

```sh
docker run -it --rm cmd_exec
```

Check that the shell is `bash`

```sh
ps p $$
```

Notice in the output that `bash` is PID 1. This will be different for shell form.

```
  PID TTY      STAT   TIME COMMAND
    1 pts/0    Ss     0:00 /bin/bash
```

Exit out of the container.

Start a new one but specify `dash` instead.

```sh
docker run -it --rm cmd_exec /usr/bin/dash
```

Check that the shell is now `dash`

```sh
ps p $$
```

It's still PID 1

```
  PID TTY      STAT   TIME COMMAND
    1 pts/0    Ss     0:00 /usr/bin/dash
```

Exit out of the container, and then delete the image and the Dockerfile

```sh
docker rmi cmd_exec
rm ./Dockerfile
```

#### CMD Shell Form

Now try it with shell form

```sh
cat <<"EOF" > Dockerfile
FROM ubuntu

CMD /bin/bash
EOF
```

Build the image

```sh
docker build -t cmd_shell .
```

Run the image

```sh
docker run -it --rm cmd_shell
```

Check that the shell is `bash`

```sh
ps p $$
```

Notice in the output that `bash` is **_NOT_** PID 1.

```
  PID TTY      STAT   TIME COMMAND
    9 pts/0    S      0:00 /bin/bash
```

Take a look at all the running processes

```sh
ps a
```

We can see in the out put that shell form CMD wraps it's executable in `/bin/sh -c`

```
  PID TTY      STAT   TIME COMMAND
    1 pts/0    Ss     0:00 /bin/sh -c /bin/bash
    9 pts/0    S      0:00 /bin/bash
   16 pts/0    R+     0:00 ps a
```

Exit out of the container.

Start a new one but specify `dash` instead.

```sh
docker run -it --rm cmd_shell /usr/bin/dash
```

Check that the shell is now `dash` and see what its PID is.

```sh
ps a
```

Interestingly, it's PID 1 when CMD is overridden

```
  PID TTY      STAT   TIME COMMAND
    1 pts/0    Ss     0:00 /usr/bin/dash
    8 pts/0    R+     0:00 ps a
```

Exit out of the container, and then delete the image and the Dockerfile

```sh
docker rmi cmd_shell
rm ./Dockerfile
```

#### CMD Shell Form with `exec` usage

Finally, try it with shell form but using `exec`. This isn't the combination of ENTRYPOINT and CMD. Rather it's specifying `exec` as the actual executable to run. It just so happens that the first argument to `exec` is another executable. Here `exec` will lift the second executable into process that's running `/bin/sh -c`. It just so happens that that process is PID 1. It's an interesting little hack on Docker's CMD shell form.

```sh
cat <<"EOF" > Dockerfile
FROM ubuntu

CMD exec /bin/bash
EOF
```

Build the image

```sh
docker build -t cmd_shell_exec .
```

Run the image

```sh
docker run -it --rm cmd_shell_exec
```

Check that the shell is `bash`

```sh
ps p $$
```

Notice in the output that `bash` _is_ PID 1. With `exec` we force `bash` to take over the process running `sh` used by CMD shell form to wrap executables.

```
  PID TTY      STAT   TIME COMMAND
    1 pts/0    Ss     0:00 /bin/bash
```

Exit out of the container, and then delete the image and the Dockerfile

```sh
docker rmi cmd_shell_exec
rm ./Dockerfile
```








## ENTRYPOINT

A quick detour into 
### exec form
forces process to run as PID 1

### shell form
needs `exec xyz` to boost to PID 1, otherwise `sh` is PID 1 with xyz as child

### multiple arguments
multiple arguments are parsed with the first arg being the executable, and the rest are arguments to the executable
