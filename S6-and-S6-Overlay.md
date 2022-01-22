# Goals

- Run multiple processes. For example:
  - init
    - sshd
    - tmux session
    - [Gradle Daemon](https://docs.gradle.org/current/userguide/gradle_daemon.html)
- Prevent any failed processes from shutting down the container.
  - by default S6 **will not** terminate the container. You need a finish script.
  - It _will_, however, restart anything running as a service.
- Logging
  - possibly even with fake syslogng

# S6 Overlay by itself in a container

## Create a Dockerfile that will download and install S6, and build it

Build an image that only installs and runs the S6 Overlay.

```sh
cat <<"EOF" > Dockerfile
FROM ubuntu

RUN apt update && apt --yes upgrade && \
    apt install --yes tar gzip

ADD https://github.com/just-containers/s6-overlay/releases/download/v2.2.0.3/s6-overlay-amd64-installer /tmp/

RUN chmod +x /tmp/s6-overlay-amd64-installer && \
    /tmp/s6-overlay-amd64-installer /

ENTRYPOINT ["/init"]
EOF
```

```sh
docker build -t s6_ovrly .
```

## Test a container interactively

Run a container and look at the output.

```sh
docker run -it --rm s6_ovrly /bin/bash
```

```
[s6-init] making user provided files available at /var/run/s6/etc...exited 0.
[s6-init] ensuring user provided files have correct perms...exited 0.
[fix-attrs.d] applying ownership & permissions fixes...
[fix-attrs.d] done.
[cont-init.d] executing container initialization scripts...
[cont-init.d] done.
[services.d] starting services
[services.d] done.
root@a44bb3262771:/#
```

See what processes are running in the container.

```sh
ps a
```

```
  PID TTY      STAT   TIME COMMAND
    1 pts/0    Ss     0:00 s6-svscan -t0 /var/run/s6/services
   35 pts/0    S      0:00 foreground  if   /etc/s6/init/init-stage2-redirfd   foreground    if     if      s6-echo      -n      --      [s6-
   36 pts/0    S      0:00 s6-supervise s6-fdholderd
   45 pts/0    S      0:00 foreground  s6-setsid  -gq  --  with-contenv  backtick  -D  0  -n  S6_LOGGING   printcontenv   S6_LOGGING    impor
  176 pts/0    S      0:00 /bin/bash
  185 pts/0    R+     0:00 ps a

```

Exit out of the container and observe its shutdown sequence.

```sh
exit
```

```
exit
[cmd] /bin/bash exited 0
[cont-finish.d] executing container finish scripts...
[cont-finish.d] done.
[s6-finish] waiting for services.
[s6-finish] sending all processes the TERM signal.
[s6-finish] sending all processes the KILL signal and exiting.
```

## Test that a container runs in daemon mode with nothing configured in S6.

Run a container in daemon mode.

```sh
docker run -d --name s6_test s6_ovrly
```

Check that it's running.

```sh
docker ps -a
```

```
CONTAINER ID   IMAGE      COMMAND   CREATED         STATUS         PORTS     NAMES
ee7182a481b8   s6_ovrly   "/init"   8 seconds ago   Up 7 seconds             s6_test
```

That looks good. Now attach to it using `docker exec`. There's no running shell or console right now, so `docker attach` gives a blank and unresponsive terminal.

```sh
docker exec -it s6_test /bin/bash
```

Take a look at the running processes.

```sh
ps ax
```

```
  PID TTY      STAT   TIME COMMAND
    1 ?        Ss     0:00 s6-svscan -t0 /var/run/s6/services
   36 ?        S      0:00 s6-supervise s6-fdholderd
  177 pts/0    Ss     0:00 /bin/bash
  186 pts/0    R+     0:00 ps ax
```

Looks good. Now exit out of the container.

```sh
exit
```

The container will still be up and running.

```sh
docker ps -a
```

```
CONTAINER ID   IMAGE      COMMAND   CREATED              STATUS              PORTS     NAMES
ee7182a481b8   s6_ovrly   "/init"   About a minute ago   Up About a minute             s6_test
```

It will have to be stopped explicitly.

```sh
docker stop s6_test
```

Double check that it's stopped.

```sh
docker ps -a
```

```
CONTAINER ID   IMAGE      COMMAND   CREATED              STATUS                     PORTS     NAMES
ee7182a481b8   s6_ovrly   "/init"   About a minute ago   Exited (0) 4 seconds ago             s6_test
```

If you want to restart, use `docker start`. Do not use the `--attach` switch as there's no console for it to attach to. You can use `docker exec -it` instead.

```sh
docker start s6_test
docker exec -it s6_test /bin/bash
```

Delete the container.

```sh
docker rm s6_test
```

## Configure the Beer Daemon to run under S6

Here's an implementation of the Beer Daemon.

```
cat <<"EOF" > beer.sh
errcho () {
	echo $@ >&2
}

sleep 3

for i in $(seq 99 0)
do
  errcho "**CRASH!** $i bottles of beer on the wall, $i bottles of beer..."
  sleep 1
done

exit 0
EOF
```

It has a three second delay to allow the container to get itself in order, and then every second it tells us how many bottles of beer are left on the wall.


# TODO

- figure out how to shut down an S6 container.
  - `docker stop` should work. It'll trigger S6's `init` to send SIGTERM to all child processes.
      - This won't work if the Dockerfile uses shell mode for CMD or ENTRYPOINT. The `/bin/sh -c` wrapper process won't pass along the SIGTERM signal.
  - `ctrl-d` inside the container should work.

- figure out how to prevent a service from restarting. Here's a few ways:
    - [`s6-svc -O`](http://skarnet.org/software/s6/s6-svc.html)

        > -O : mark the service to run once at most. iow: do not restart the supervised process when it dies. If it is down when the command is received, do not even start it.
        
    - [A finish script exiting with exit code 125](http://skarnet.org/software/s6/servicedir.html)

        > If the finish script exits 125, then s6-supervise interprets this as a permanent failure for the service, and does not restart it, as if an s6-svc -O command had been sent.

    - [`/etc/s6-overlay/s6-rc.d`](https://github.com/just-containers/s6-overlay#writing-a-service-script)

        > The new way is to make an `s6-rc` source definition directory in the /etc/s6-overlay/s6-rc.d directory, and add the name of that directory to the user bundle, i.e. create an empty file with the same name in the `/etc/s6-overlay/s6-rc.d/user/contents.d` directory. Note that you can define longruns, i.e. daemons that will get supervised by s6 just like with the `/etc/services.d` method, but also oneshots, i.e. programs that will run once and exit.

- Test that services are running after starting/stopping container
  - cron a script to run every 3 seconds printing out a line from "99 bottles of beer." 
    - store the current value in an environment variable.
  - download OpenJDK and Gradle. fire up the Gradle daemon.


- Configure and test container staying up if one of the processes dies.
  - This flies in the face of Docker philosophy, but seems like it'd be beneficial for development.
  - May not have to do anything. "finish scripts" that call `s6-svscanctl` are optional and have to be explicitly written.
    - https://github.com/just-containers/s6-overlay#writing-an-optional-finish-script
    - May need a finish script to prevent a service from restarting though.