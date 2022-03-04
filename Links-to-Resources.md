### Docker
* [Use containers for development]()
* [Do not ignore .dockerignore](https://codefresh.io/docker-tutorial/not-ignore-dockerignore-2/)
* [YT: Docker Developer Environments](https://www.youtube.com/watch?v=9TM4Ry986oY)
* [YT: Docker Build: Exploring Docker Dev Environments](https://www.youtube.com/watch?v=JsgLV6C9VQQ)
* [Development Environments Preview](https://docs.docker.com/desktop/dev-environments/)
* [Tech Preview: Docker Dev Environments](https://www.docker.com/blog/tech-preview-docker-dev-environments/)
* [Reusable development containers with Docker Compose and Dip](https://evilmartians.com/chronicles/reusable-development-containers-with-docker-compose-and-dip)
* [Where are Docker Images Stored? Docker Container Paths Explained](https://www.freecodecamp.org/news/where-are-docker-images-stored-docker-container-paths-explained/)
* [GH: nsenter1 Docker image](https://github.com/justincormack/nsenter1)
* [docker builder prune](https://docs.docker.com/engine/reference/commandline/builder_prune/)
* [How to Live Tail Docker Logs](https://www.papertrail.com/solution/tips/how-to-live-tail-docker-logs/)

### Dockerfile ADD and COPY
* [Docker ADD vs. COPY: What are the Differences?](https://phoenixnap.com/kb/docker-add-vs-copy)
* [SO: How to copy folders to docker image from Dockerfile?](https://stackoverflow.com/questions/37789984/how-to-copy-folders-to-docker-image-from-dockerfile)
* [What is the WORKDIR command in Docker?](https://www.educative.io/edpresso/what-is-the-workdir-command-in-docker)
* [SO: What is the point of WORKDIR on Dockerfile?](https://stackoverflow.com/questions/51066146/what-is-the-point-of-workdir-on-dockerfile)

### Container level persistence
* [SO: Do docker containers retain file changes?](https://stackoverflow.com/questions/28574433/do-docker-containers-retain-file-changes)
* [About storage drivers](https://docs.docker.com/storage/storagedriver/)
  * This talks about the container's writeable layer

### Docker Volumes
  * [Use volumes](https://docs.docker.com/storage/volumes/)
  * [Manage data in Docker](https://docs.docker.com/storage/)
  * [Mount a docker volume on an OS X host](https://stackoverflow.com/a/62293840)

### Docker CMD and ENTRYPOINT
* Dockerfile reference
  * [CMD](https://docs.docker.com/engine/reference/builder/#cmd)
  * [ENTRYPOINT](https://docs.docker.com/engine/reference/builder/#entrypoint)
  * [CMD and ENTRYPOINT together](https://docs.docker.com/engine/reference/builder/#understand-how-cmd-and-entrypoint-interact)
* [Docker CMD vs. Entrypoint Commands: What's the Difference?](https://phoenixnap.com/kb/docker-cmd-vs-entrypoint)
  * See section "Docker Entrypoint with CMD"
* [Introduction of Docker ENTRYPOINT](https://www.educba.com/docker-entrypoint/)
  * ENTRYPOINT example #2 shows usage of `exec`
* [SO: What does set -e and exec "$@" do for docker entrypoint scripts?](https://stackoverflow.com/questions/39082768/what-does-set-e-and-exec-do-for-docker-entrypoint-scripts)
* [Understanding Docker's CMD and ENTRYPOINT Instructions](https://www.cloudbees.com/blog/understanding-dockers-cmd-and-entrypoint-instructions)

### Alpine Linux
* [apk search](https://wiki.alpinelinux.org/wiki/Alpine_Linux_package_management#Search_for_Packages)
* [SO: How to install Go in alpine linux](https://stackoverflow.com/questions/52056387/how-to-install-go-in-alpine-linux)

### VSCode
* [Developing inside a Container](https://code.visualstudio.com/docs/remote/containers)
* [Remote Development using SSH](https://code.visualstudio.com/docs/remote/ssh)

### Linux Kit
* [GH: linuxkit](https://github.com/linuxkit/linuxkit)
* [Announcing LinuxKit](https://www.docker.com/blog/introducing-linuxkit-container-os-toolkit/)
* [busybox on DockerHub](https://hub.docker.com/_/busybox)

### `docker run` with `--init`
  * [Docker docs: Specify an init process](https://docs.docker.com/engine/reference/run/#specify-an-init-process)
  * [SO: How to use --init parameter in docker run](https://stackoverflow.com/questions/43122080/how-to-use-init-parameter-in-docker-run)
  * [baseimage-docker (A good explanation of why you'd want to)](https://phusion.github.io/baseimage-docker/)
  * [tini](https://github.com/krallin/tini)
  * [Choosing an init process for multi-process containers](https://ahmet.im/blog/minimal-init-process-for-containers/)
  * [s6](https://skarnet.org/software/s6/index.html)
  * [Docker and the PID 1 zombie reaping problem](https://blog.phusion.nl/2015/01/20/docker-and-the-pid-1-zombie-reaping-problem/)
  * [Container cannot connect to Upstart #1024](https://github.com/moby/moby/issues/1024#)

### s6
* Github repos
  * [s6](https://github.com/skarnet/s6)
  * [s6-rc](https://github.com/skarnet/s6-rc)
* s6 Documentation
  * [S6](https://skarnet.org/software/s6/index.html)
  * [Service directories](http://skarnet.org/software/s6/servicedir.html)
  * [The s6-svc program](http://skarnet.org/software/s6/s6-svc.html)
* s6 Overlay Documentation
  * [s6-overlay 3.x +](https://github.com/just-containers/s6-overlay)
  * [s6-overlay README 2.2.0.3](https://github.com/just-containers/s6-overlay/blob/51467be3d14568e821d018fbb6ffeaf79479ef80/README.md)
  * [init.txt](https://github.com/just-containers/s6-overlay/blob/master/doc/init.txt)
  * [Binary not found in PATH when using with-contenv #388](https://github.com/just-containers/s6-overlay/issues/388)
* Trouble shooting
  * [Accessing environment variables from within scripts](https://github.com/just-containers/s6-overlay/issues/46)
* Basics articles
  * [S6 Made Easy, with the S6 Overlay](https://tutumcloud.wordpress.com/2015/05/20/s6-made-easy-with-the-s6-overlay/)
     * [Docker and S6 – My New Favorite Process Supervisor](https://tutumcloud.wordpress.com/2014/12/02/docker-and-s6-my-new-favorite-process-supervisor/)
     * [The 5 Most Important Things I’ve Learned From Using Docker](https://tutumcloud.wordpress.com/2014/10/28/the-5-most-important-things-ive-learned-from-using-docker/)
  * [Basic setup for s6 and s6-overlay in Docker](http://www.greg-gilbert.com/2017/05/basic-setup-for-s6-and-s6-overlay-in-docker/)
  * [Managing multi-process applications in containers using s6](https://kreuzwerker.de/en/post/managing-multi-process-applications-in-containers-using-s6)
  * [Multiprocess Containers with S6 Overlay](https://www.tonysm.com/multiprocess-containers-with-s6-overlay/)
* s6-rc
  * [s6-rc FAQ](https://skarnet.org/software/s6-rc/faq.html)
  * [The s6-rc-compile program](https://skarnet.org/software/s6-rc/s6-rc-compile.html)
  * [Writing a service script](https://github.com/just-containers/s6-overlay#writing-a-service-script)
  * [Logging](https://github.com/just-containers/s6-overlay#logging)
  * [How to setup a local s6-rc database and plug it into the supervision tree](https://forum.artixlinux.org/index.php/topic,3067.0.html)
  * [Gentoo's s6-rc page (esp. Managed Services)](https://wiki.gentoo.org/wiki/S6-rc)
* Other
  * [Building a skarnet.org s6 Init System](https://danmc.net/posts/s6-1/)
  * [Add online docs as man pages](https://qbsd.io/getting-started-with-s6-rc-on-freebsd.html)
  * [SO: s6 overlay s6-svc supervisor not listening](https://stackoverflow.com/a/65865358)

### Execline
* [The execlineb program](https://skarnet.org/software/execline/execlineb.html)
* [Getting Started with Execline Scripting](https://danyspin97.org/blog/getting-started-with-execline-scripting/)
* [Execline 101](http://www.troubleshooters.com/linux/execline.htm)
* System Path and other Environment Variables
   * [Accessing environment variables from within scripts](https://github.com/just-containers/s6-overlay/issues/46)
   * [Execline 101 - Command Line Arguments](http://www.troubleshooters.com/linux/execline.htm#cmdargs)
   * [SE: Add a path in $PATH globally for every user](https://unix.stackexchange.com/questions/104727/add-a-path-in-path-globally-for-every-user)
   * [SE: What do the scripts in /etc/profile.d do?](https://unix.stackexchange.com/questions/64258/what-do-the-scripts-in-etc-profile-d-do)

### Installing man pages
* [How to install man pages on Ubuntu Linux](https://www.cyberciti.biz/faq/how-to-add-install-man-pages-on-ubuntu-linux/)
* [dpkg-divert(8) - Linux man page](https://linux.die.net/man/8/dpkg-divert)

### SSH forwarding
* [GH: Generating a new SSH key and adding it to the ssh-agent](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
* [SO: Using SSH keys inside docker container](https://stackoverflow.com/questions/18136389/using-ssh-keys-inside-docker-container/66301568#66301568)
* [Build secrets and SSH forwarding in Docker 18.09](https://medium.com/@tonistiigi/build-secrets-and-ssh-forwarding-in-docker-18-09-ae8161d066)
* [GH: How to SSH agent forward into a docker container](https://gist.github.com/d11wtq/8699521)
* [Sharing an SSH Agent between a host machine and a Docker container](https://www.jamesridgway.co.uk/sharing-an-ssh-agent-between-a-host-machine-and-a-docker-container/)

### Docker vs. chroot
* [How to Use the chroot Command on Linux](https://www.howtogeek.com/441534/how-to-use-the-chroot-command-on-linux/)
* [Difference between chroot and Docker](https://devops.stackexchange.com/questions/2826/difference-between-chroot-and-docker)
* [SO: Chroot vs Docker](https://stackoverflow.com/questions/46450341/chroot-vs-docker)

### Docker, tmux, and CRIU
* [GH: jpetazzo/critmux](https://github.com/jpetazzo/critmux)
* [CRIU](https://criu.org/Main_Page)
