These don't really belong anywhere. They're mostly just temporary notes. Mostly.

They're called blits because I've moved a chunk of memory around.


## Docker Cheatsheet

### Quick test run commands

```sh
docker run -it --rm phusion/baseimage:focal-1.0.0 /sbin/my_init -- bash -l

docker run -it --rm --init debian bash
docker run -it --rm --init ubuntu bash

docker run -it --rm --init --mount type=bind,source="$(pwd)",target=/foo ubuntu bash

docker run -it --rm --init dde bash
```


### Common dev commands

Build the image:

```sh
docker build -t dde .
```

Run the image:

```sh
docker run -it --rm --init dde /bin/bash
```

Remove the image:

```sh
docker rmi dde
```

### Delete all \<none> \<none> images at once

newer way:

```sh
docker image prune
```

older way:

```sh
docker rmi $(docker images -qf "dangling=true")
```

### Wipe out the build cache

```sh
docker builder prune -a
```
### Flatten an image

The old export/import trick:

```sh
CONT_ID=$(docker create orig_image_name)
docker export $CONT_ID | docker import - lean_image_name
docker rm $CONT_ID
```

Run the flattened image:

```sh
docker run -it --rm lean_image_name /bin/bash
```

### Attaching, detaching, and running detached commands

[Good explanation of what `-it` means](https://stackoverflow.com/a/26181666)

Run a daemonized container and capture it's ID:

```sh
CONT_ID=$(docker run -itd --rm ubuntu /bin/bash)
```

Attach to the container:

```sh
docker attach $CONT_ID
```

`Ctrl-d` or typing `exit` at the console with shut the container down. Detach again with `Ctrl-p` `Ctrl-q`.

Execute a command on the container without attaching:

```sh
docker exec -d $CONT_ID touch /tmp/foo
```

Attach and verify the container is still running and that the command above ran:

```sh
docker attach $CONT_ID

root@7aaaec656f58:/# ls /tmp
foo
```


## Clone the wiki

```sh
git clone git@ghblit:blitterated/docker_dev_env.wiki.git
```

## Running Additional Processes in a Container

### Phusion suggestions
- syslog
- cron
- sshd
- runit
- setuser

### My take on additional processes in container
- syslog - not needed if using S6 Overlay
- cron
- sshd
- runit  - not needed if using S6 Overlay
- setuser - not sure about this one


## List a package's dependencies with apt

[Ask Ubuntu: How to list dependent packages (reverse dependencies)?](https://askubuntu.com/questions/128524/how-to-list-dependent-packages-reverse-dependencies)

```sh
apt-cache rdepends --installed packagename

apt-cache rdepends --installed packagename | tail --lines=+3 | sort

apt list --installed
```

## Notes from Zoom call with dev using Docker for dev env

- JetBrains (RubyMine) works directly with Docker
- Uses Docker Compose
  - Docker Compose exec session (tmux)
- vim has a plugin for Docker

- Uses tmux for multiple sessions in container. 
- hasn't used byobyu in a while

- Using docker volumes faster than a bind mount when going from os x to linux fs.
  - NFS was faster than mounts, and he used it before using volumes
  - From an example docker-compose.yml

      ```yaml
      foo: foo
        volumes:
          - .:/foo_app
          - gems:/gems
          # The below volumes are helpful to speed up docker on OSX
          # - node_modules:/foo_app/node_modules
          # - assets:/foo_app/public/assets
          # - test_data:/foo_app/public/test_data
          # - log:/foo_app/log
          # - tmp:/foo_app/tmp
          # - npmcache:/foo_app/.npmcache

      volumes:
        gems:
        # the following mounts can speed up docker on OSX
        # assets:
        # log:
        # node_modules:
        # npmcache:
        # test_data:
        # tmp:
      ```


## JAremko's repositories, ideas, and software used

He does cool stuff with tmux, openrc, sshd, mosh, etc.

  * [JAremko/alpine-vim](https://github.com/JAremko/alpine-vim)
     * Look at user setup in Dockerfile
  * [JAremko/drop-in](https://github.com/JAremko/drop-in)
     * Look at setup of sshd in Dockerfile
        * `ENTRYPOINT ["bash", "/usr/local/bin/start.bash"]`
        * `start.bash` runs `/usr/sbin/sshd -De`
          * [sshd manpage](https://man.openbsd.org/sshd):
             * `-D`: sshd will not detach and does not become a daemon
             * `-e`: Write debug logs to standard error instead of the system log
     * It looks like it will run under [OpenRC](https://wiki.gentoo.org/wiki/OpenRC) on quick glance, but a closer look shows that it's setup under OpenRC, started, and then stopped only during the image build. Why?
     * Look at mounting of ~/.ssh keys in example in README.md
     * Look at mounting of /etc/localtime for `tmux` in example in README.md
     * Has `tmux`, but doesn't appear to run it on container startup.
  * [Mosh mobile shell](https://mosh.org/)

## Should a run script 'exec' into an executable?

Should run scripts use `exec` or not?

```
#!/usr/bin/with-contenv execlineb
exec gradle --foreground
```

vs.

```
#!/usr/bin/with-contenv execlineb
gradle --foreground
```

Here's info about the `run` script from the S6 [Service directories](http://skarnet.org/software/s6/servicedir.html) documentation.

>An executable file named run. It can be any executable file (such as a binary file or a link to any other executable file), but most of the time it will be a script, called run script. This file is the most important one in your service directory: it contains the commands that will setup and run your foo service. It is forked and executed by s6-supervise every time the service must be started, i.e. normally when s6-supervise starts, and whenever the service goes down when it is supposed to be up.

Here's info about the `finish` script from the S6 [Service directories](http://skarnet.org/software/s6/servicedir.html)  documentation.

>An optional executable file named finish. Like run, it can be any executable file. This finish script, if present, is executed everytime the run script dies. Generally, its main purpose is to clean up non-volatile data such as the filesystem after the supervised process has been killed. If the foo service is supposed to be up, foo/run is restarted after foo/finish dies.

[Counterpoint available here](http://www.greg-gilbert.com/2017/05/basic-setup-for-s6-and-s6-overlay-in-docker/), but there's not much in the way of premises. The author just doesn't like that the `run` script process is the parent of the service process.

Skarnet weighs in on this at the end of his comment [in this GitHub issue](https://github.com/just-containers/s6-overlay/issues/388#issuecomment-1025319639):

> Please `exec` your java invocation, though, so you don't have a shell staying around and intercepting signals from the supervisor.

And again in [this GitHub issue comment](https://github.com/just-containers/s6-overlay/issues/382#issuecomment-1022518295)

>if your interpreter is a shell, you should exec the last line, so the shell is replaced with your service instead of staying around.

So does this apply if the interpreter is `execline`? Probably not since it essentially `exec`s every line.

## curl-ing the Docker API against the Docker socket

- `-X` Specify HTTP request method
- `-d` Sends the specified data in a POST request to the HTTP server

#### download latest nginx container
```sh
curl -XPOST --unix-socket /var/run/docker.sock "http://localhost/v1.41/images/create?fromImage=nginx:latest"
```

#### create a a container
```sh
RES_JSON=$(curl -XPOST --unix-socket /var/run/docker.sock -d '{"Image":"nginx"}' -H 'Content-Type: application/json' "http://localhost/containers/create")
```

#### extract new container's Id from JSON
```sh
CNT_ID=$(echo $RES_JSON | jq -r .Id)
```

#### run the container
```sh
curl -XPOST --unix-socket /var/run/docker.sock "http://localhost/containers/${CNT_ID}/start"
```

#### stop the container
```sh
curl -XPOST --unix-socket /var/run/docker.sock "http://localhost/containers/${CNT_ID}/stop"
```

#### rm the container
```sh
curl -XDELETE --unix-socket /var/run/docker.sock "http://localhost/containers/${CNT_ID}"
```

#### rmi the image
```sh
curl -XDELETE --unix-socket /var/run/docker.sock "http://localhost/images/nginx:latest"
```

### Mistakes were made

I downloaded all the alpine images b/c there was no tag. Do ___NOT___ run this.

```sh
#curl -XPOST --unix-socket /var/run/docker.sock "http://localhost/v1.41/images/create?fromImage=alpine"
```

Deleted them all with this

```sh
docker rmi --force $(docker images -f "reference=alpine" -q)
```

## Future investigations

- Investigate JAremko's ideas above.
- Investigate [CRIU](https://criu.org/Main_Page) and [critmux](https://github.com/jpetazzo/critmux).
- Investigate [66](https://web.obarun.org/software/66/latest/) and its [tools](https://web.obarun.org/software/66-tools/) for managing s6.
- Investigae [Artix Linux](https://artixlinux.org) - Arch withoud systemd.
- Investigate Docker Desktop replacements
  - Articles
     - [An Overview of Docker Desktop Alternatives](https://matt-rickard.com/docker-desktop-alternatives/)
     - [Replace Docker Desktop with Minikube and Hyperkit on macOS](https://medium.com/rahasak/replace-docker-desktop-with-minikube-and-hyperkit-on-macos-783ce4fb39e3)
  - Platforms
     - [minikube](https://minikube.sigs.k8s.io/docs/start/)
     - [podman](https://podman.io)
         - [Using podman-machine on MacOS](https://github.com/containers/podman/blob/main/docs/tutorials/mac_experimental.md)
     - [Colima](https://github.com/abiosoft/colima)
         - [lima](https://github.com/lima-vm/lima)
             - [containerd](https://containerd.io)
     - [Portainer](https://www.portainer.io)
- Using the Docker API against the Docker socket
- [pam_docker](https://github.com/flant/pam_docker)
  - [Developer virtual environment with Docker + sshd + PAM](https://medium.com/@schors/developer-virtual-environment-with-docker-sshd-pam-3ada63186ffe)