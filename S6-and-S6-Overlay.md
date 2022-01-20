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

## S6, Java, and Gradle install and setup

Create a directory for this experiment and change into it.

```sh
mkdir docker-java && cd $_
``` 

Download the S6 installer from [here](https://github.com/just-containers/s6-overlay/releases).

Ex.

```sh
curl -O https://github.com/just-containers/s6-overlay/releases/download/v2.2.0.3/s6-overlay-amd64-installer
```

Download the latest OpenJDK from [here](https://jdk.java.net).

Ex.

```sh
curl -O https://download.java.net/java/GA/jdk17.0.1/2a2082e5a09d4267845be086888add4f/12/GPL/openjdk-17.0.1_linux-x64_bin.tar.gz
```

Extract the JDK into the directory. There should be a directory called something like `jdk-17.0.1` when it's done.

```sh
tar -zvxf openjdk-17.0.1_linux-x64_bin.tar.gz
```

Download the latest Gradle from [here](https://gradle.org/releases/). Not sure if this can be `curl`ed or not.

Unzip Gradle.

```sh
unzip gradle-7.3.3-bin.zip
```

Tried to create an `/etc/environment` file with paths and variables needed for the JDK and Gradle. But it none of the changes would take. Turns out it is only "read on login, when the PAM stack is activated – specifically `pam_env.so`, which reads the file." See the [Best Answer here](https://itectec.com/superuser/how-to-reload-etc-environment-without-rebooting/)

Instead, here's a `.bashrc` to copy into the container.

```sh
cat <<"EOF" > bashrc
PATH="$PATH:/opt/jdk-17.0.1/bin:/opt/jdk-17.0.1/db/bin:/opt/jdk-17.0.1/jre/bin:/opt/gradle-7.3.3/bin"
J2SDKDIR="/opt/jdk-17.0.1"
J2REDIR="/opt/jdk-17.0.1"
JAVA_HOME="/opt/jdk-17.0.1"
DERBY_HOME="/opt/jdk-17.0.1/db"
EOF
```

Create a Dockerfile that copies and installs S6, copies the JDK over, and copies Gradle over as well.

```sh
cat <<"EOF" > Dockerfile
FROM ubuntu

RUN apt update && apt --yes upgrade

COPY jdk-17.0.1 /opt/jdk-17.0.1
COPY gradle-7.3.3 /opt/gradle-7.3.3

WORKDIR /root
COPY bashrc .bashrc
COPY s6-overlay-amd64-installer s6-overlay-amd64-installer

RUN chmod +x /root/s6-overlay-amd64-installer && \
    /root/s6-overlay-amd64-installer /

ENTRYPOINT ["/init"]
EOF
```

Build an image.

```sh
docker build -t s6_java .
```

Fire it up.

```sh
docker run -it --rm s6_java /bin/bash
```

Check the `java` version.

```sh
java --version
```

```
openjdk 17.0.1 2021-10-19
OpenJDK Runtime Environment (build 17.0.1+12-39)
OpenJDK 64-Bit Server VM (build 17.0.1+12-39, mixed mode, sharing)
```

Check JAVA_HOME.

```sh
echo $JAVA_HOME
```

```
/opt/jdk-17.0.1
```

Check the Java compiler version.


```sh
javac --version
```

```
javac 17.0.1
```

Check the Gradle version.


```sh
gradle --version
```

```
Welcome to Gradle 7.3.3!

Here are the highlights of this release:
 - Easily declare new test suites in Java projects
 - Support for Java 17
 - Support for Scala 3

For more details see https://docs.gradle.org/7.3.3/release-notes.html


------------------------------------------------------------
Gradle 7.3.3
------------------------------------------------------------

Build time:   2021-12-22 12:37:54 UTC
Revision:     6f556c80f945dc54b50e0be633da6c62dbe8dc71

Kotlin:       1.5.31
Groovy:       3.0.9
Ant:          Apache Ant(TM) version 1.10.11 compiled on July 10 2021
JVM:          17.0.1 (Oracle Corporation 17.0.1+12-39)
OS:           Linux 5.10.76-linuxkit amd64
```

Exit the container.

```sh
exit
``` 


## Configure Gradle Daemon to run as a service under S6

### Quick observation of no daemon running.

Before we dig in to getting a Gradle Daemon running, take a look at what things look like when it's _not_ running.

Start another container.

```sh
docker run -it --rm s6_java /bin/bash
```

Check on the status of the Gradle Daemon.

```sh
gradle --status
```

You may see a lot of text since Gradle thinks it's running for the first time. But you should see the following message in there:

```
No Gradle daemons are running.
```

Exit the container.

```sh
exit
```

Delete the image. We'll create a new one below.

```sh
docker rmi s6_java
```

### Run the Gradle Daemon as an S6 supervised service

Create a `run` file for S6 that starts the Gradle Daemon. Note that `--foreground` needs to be used instead of `--daemon` because the latter will exit as soon as the daemon process is launched in the background. This causes S6 to think the service went down, and it will run the `finish` script and then try to restart with `run`. This results in an endless loop.

```sh
cat <<"EOF" > run
#!/usr/bin/with-contenv execlineb
gradle --foreground
EOF
```

Create a `finish` file for S6 that stops the Gradle Daemon.

```sh
cat <<"EOF" > finish
#!/usr/bin/with-contenv execlineb
gradle --stop
EOF
```

`execlineb` won't be able to see the changes to the system path made before with `.bashrc` since it's not in an interactive shell. The shell is also non-login, but that doesn't matter as much since `.bash_profile` calls `.bashrc` by default. Move the `PATH` and other variables into the Dockerfile with ENV.

Update the Dockerfile so it copies  `run` and `finish` files into an S6 managed service directory, `/etc/services.d/gradle/`.

```sh
cat <<"EOF" > Dockerfile
FROM ubuntu

RUN apt update && apt --yes upgrade

ENV PATH=$PATH:/opt/jdk-17.0.1/bin:/opt/jdk-17.0.1/db/bin:/opt/jdk-17.0.1/jre/bin:/opt/gradle-7.3.3/bin \
    J2SDKDIR=/opt/jdk-17.0.1 \
    J2REDIR=/opt/jdk-17.0.1 \
    JAVA_HOME=/opt/jdk-17.0.1 \
    DERBY_HOME=/opt/jdk-17.0.1/db

COPY jdk-17.0.1 /opt/jdk-17.0.1
COPY gradle-7.3.3 /opt/gradle-7.3.3

WORKDIR /root
COPY s6-overlay-amd64-installer s6-overlay-amd64-installer

RUN chmod +x /root/s6-overlay-amd64-installer && \
    /root/s6-overlay-amd64-installer /

COPY run /etc/services.d/gradle/run
COPY finish /etc/services.d/gradle/finish

ENTRYPOINT ["/init"]
EOF
```

Build an image.

```sh
docker build -t s6_gradle .
```

Fire it up.

```sh
docker run -it --rm s6_gradle /bin/bash
```

Now check on the Gradle Daemon.

```sh
gradle --status
```

It lives!

```
   PID STATUS   INFO
   181 IDLE     7.3.3
```

If you manually stop it, S6 will restart it unless you tell it to do otherwise.

```sh
gradle --stop
```

Well, there's a little bit of a race condition with output to STDOUT, but it works.

```
Daemon is stopping immediately stop command received
Stopping Daemon(s)
1 Daemon stopped
root@cfd395e841be:~# No Gradle daemons are running.
Daemon server started.
```

One more status check.

```sh
gradle --status
```

```
   PID STATUS   INFO
   354 IDLE     7.3.3
   181 STOPPED  (stop command received)
```

__NEXT:__ how to stop S6 from restarting the daemon

# Failed approaches missing with-contenv

Each case here was mooted because the `run` file's hashbang was

```
#!/usr/bin/execlineb
```

instead of 

```
#!/usr/bin/with-contenv execlineb
```

## The .bashrc version

Update the Dockerfile so it copies the `run` and `finish` files into an S6 managed service directory, `/etc/services.d/gradle/`.

```sh
cat <<"EOF" > Dockerfile
FROM ubuntu

RUN apt update && apt --yes upgrade

COPY jdk-17.0.1 /opt/jdk-17.0.1
COPY gradle-7.3.3 /opt/gradle-7.3.3

COPY run /etc/services.d/gradle/run
COPY finish /etc/services.d/gradle/finish

WORKDIR /root
COPY bashrc .bashrc
COPY s6-overlay-amd64-installer s6-overlay-amd64-installer

RUN chmod +x /root/s6-overlay-amd64-installer && \
    /root/s6-overlay-amd64-installer /

ENTRYPOINT ["/init"]
EOF
```

### Why can't execlineb see my system path?

`run` script:

```
#!/usr/bin/execlineb
gradle --daemon
```

S6 reports:

```
execlineb: fatal: unable to exec gradle: No such file or directory
```

`run` script with explicit path to gradle:

```
#!/usr/bin/execlineb
/opt/gradle-7.3.3/bin/gradle --daemon
```

```
ERROR: JAVA_HOME is not set and no 'java' command could be found in your PATH.

Please set the JAVA_HOME variable in your environment to match the
location of your Java installation.
```

It's because the `PATH` is set in `.bashrc`


## The /etc/profile.d version

`execlineb` won't be able to see the changes to the system path made before with `.bashrc` since it's not in an interactive shell. The shell is also non-login, but that doesn't matter as much since `.bash_profile` calls `.bashrc` by default. Move the `PATH` and other variables into file to be dropped in `/etc/profile.d`

```sh
cat <<"EOF" > java_paths_and_env_vars.sh
PATH="$PATH:/opt/jdk-17.0.1/bin:/opt/jdk-17.0.1/db/bin:/opt/jdk-17.0.1/jre/bin:/opt/gradle-7.3.3/bin"
J2SDKDIR="/opt/jdk-17.0.1"
J2REDIR="/opt/jdk-17.0.1"
JAVA_HOME="/opt/jdk-17.0.1"
DERBY_HOME="/opt/jdk-17.0.1/db"
EOF
```

Update the Dockerfile so it copies the `java_paths_and_env_vars.sh` into the `/etc/profile.d/` directory. Also copy the `run` and `finish` files into an S6 managed service directory, `/etc/services.d/gradle/`.

```sh
cat <<"EOF" > Dockerfile
FROM ubuntu

RUN apt update && apt --yes upgrade

COPY jdk-17.0.1 /opt/jdk-17.0.1
COPY gradle-7.3.3 /opt/gradle-7.3.3

COPY java_paths_and_env_vars.sh /etc/profile.d/java_paths_and_env_vars.sh
COPY run /etc/services.d/gradle/run
COPY finish /etc/services.d/gradle/finish

WORKDIR /root
COPY s6-overlay-amd64-installer s6-overlay-amd64-installer

RUN chmod +x /root/s6-overlay-amd64-installer && \
    /root/s6-overlay-amd64-installer /

ENTRYPOINT ["/init"]
EOF
```

## The Dockerfile ENV version

`execlineb` won't be able to see the changes to the system path made before with `.bashrc` since it's not in an interactive shell. The shell is also non-login, but that doesn't matter as much since `.bash_profile` calls `.bashrc` by default. Move the `PATH` and other variables into the Dockerfile with ENV.

Update the Dockerfile so it copies  `run` and `finish` files into an S6 managed service directory, `/etc/services.d/gradle/`.

```sh
cat <<"EOF" > Dockerfile
FROM ubuntu

RUN apt update && apt --yes upgrade

ENV PATH=$PATH:/opt/jdk-17.0.1/bin:/opt/jdk-17.0.1/db/bin:/opt/jdk-17.0.1/jre/bin:/opt/gradle-7.3.3/bin \
    J2SDKDIR=/opt/jdk-17.0.1 \
    J2REDIR=/opt/jdk-17.0.1 \
    JAVA_HOME=/opt/jdk-17.0.1 \
    DERBY_HOME=/opt/jdk-17.0.1/db

COPY jdk-17.0.1 /opt/jdk-17.0.1
COPY gradle-7.3.3 /opt/gradle-7.3.3

COPY run /etc/services.d/gradle/run
COPY finish /etc/services.d/gradle/finish

WORKDIR /root
COPY s6-overlay-amd64-installer s6-overlay-amd64-installer

RUN chmod +x /root/s6-overlay-amd64-installer && \
    /root/s6-overlay-amd64-installer /

ENTRYPOINT ["/init"]
EOF
```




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