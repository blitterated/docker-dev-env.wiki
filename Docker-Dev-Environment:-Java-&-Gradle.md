# Create a Java and Gradle dev environment

Creating a development environment in Docker requires that we juggle two contexts. One is the Docker side, the run time and dependency management for the project. The other is the project itself, the source code.

Here we're going to take an iterative approach to building these up. Then at the end, we should have a complete set of files for the Docker development environment, as well as a scaffolded project directory. All the appropriate mappings between the two will be setup as well.

## First, build a Java and Gradle dev image

This first part avoids creating any files. Everything is done in heredocs. Because I'm a maniac. It also helps me separate the Docker Dev context from the Project Dev context. Later all of this will be broken out into its own project with a Dockerfile and supporting files.

### Build a dev image based on dde that installs java and gradle, and configures the environment.

This uses a heredoc approach discussed in [dockerfile best practices](Heredoc idea from https://docs.docker.com/develop/develop-images/dockerfile_best-practices/).

The quotes ("") around `EOF` are important. We don't want string substitution to occur before `docker build` begins interpreting the text stream. Otherwise, we just get empty values.

The dde image will already have basic linux CLI utils and s6 installed already.

The latest [OpenJDK is available here](https://gradle.org/releases/).

The latest [Gradle is available here](https://gradle.org/releases/).

```sh
docker build -t java_gradle -f- . <<"EOB"
FROM dde

ARG JINSTALLER=openjdk-17.0.2_linux-x64_bin.tar.gz
ARG JDK_VER=17.0.2
ARG JDK_PATH=/opt/jdk-$JDK_VER

ARG GRADLE_VER=7.4

# Download Java
ADD https://download.java.net/java/GA/jdk${JDK_VER}/dfd4a8d0985749f896bed50d7138ee7f/8/GPL/${JINSTALLER} /tmp/

# Install Java
RUN tar -zvxf /tmp/${JINSTALLER} -C /opt

# Download Gradle
ADD https://services.gradle.org/distributions/gradle-${GRADLE_VER}-bin.zip /tmp/

# Install Gradle
RUN unzip -d /opt /tmp/gradle-${GRADLE_VER}-bin.zip

# Add Java and Gradle to PATH
ENV PATH="${PATH}:${JDK_PATH}/bin:${JDK_PATH}/db/bin:${JDK_PATH}/jre/bin:/opt/gradle-${GRADLE_VER}/bin"

# Environment Vars
ENV J2SDKDIR=${JDK_PATH} \
    J2REDIR=${JDK_PATH} \
    JAVA_HOME=${JDK_PATH} \
    DERBY_HOME=${JDK_PATH}/db

# Don't override ENTRYPOINT
EOB
```

### Spin up a container and poke it with a pointed stick

We'll toss in `with-contenv` so we can see the environment variables we expect.

```sh
docker run -it --rm java_gradle with-contenv /bin/bash
```

Check that our settings took.

```sh
env | grep jdk
```

```
DERBY_HOME=/opt/jdk-17.0.2/db
JAVA_HOME=/opt/jdk-17.0.2
J2REDIR=/opt/jdk-17.0.2
J2SDKDIR=/opt/jdk-17.0.2
PATH=/command:/usr/bin:/bin:/opt/jdk-17.0.2/bin:/opt/jdk-17.0.2/db/bin:/opt/jdk-17.0.2/jre/bin:/opt/gradle-7.4/bin
```

Check that installs went to the right places.

```sh
ls /opt
```

```
gradle-7.4  jdk-17.0.2
```

Check that our installs run.


```sh
java -version
```

```
openjdk version "17.0.2" 2022-01-18
OpenJDK Runtime Environment (build 17.0.2+8-86)
OpenJDK 64-Bit Server VM (build 17.0.2+8-86, mixed mode, sharing)
```

```sh
gradle --version
```

```
Welcome to Gradle 7.4!
...
```

That's enough testing. Shut down the container.

### Expand the dev image to configure Gradle as an s6-rc.d service.

We're just going to cram the necessary files into the script below as heredocs. Heredocs in a heredoc.

```sh
docker build -t java_gradle -f- . <<"EOB"
# syntax=docker/dockerfile:1.3-labs
FROM dde

ARG JINSTALLER=openjdk-17.0.2_linux-x64_bin.tar.gz
ARG JDK_VER=17.0.2
ARG JDK_PATH=/opt/jdk-$JDK_VER

ARG GRADLE_VER=7.4

# Download Java
ADD https://download.java.net/java/GA/jdk${JDK_VER}/dfd4a8d0985749f896bed50d7138ee7f/8/GPL/${JINSTALLER} /tmp/

# Install Java
RUN tar -zvxf /tmp/${JINSTALLER} -C /opt

# Download Gradle
ADD https://services.gradle.org/distributions/gradle-${GRADLE_VER}-bin.zip /tmp/

# Install Gradle
RUN unzip -d /opt /tmp/gradle-${GRADLE_VER}-bin.zip

# Add Java and Gradle to PATH
ENV PATH="${PATH}:${JDK_PATH}/bin:${JDK_PATH}/db/bin:${JDK_PATH}/jre/bin:/opt/gradle-${GRADLE_VER}/bin"

# Environment Vars
ENV J2SDKDIR=${JDK_PATH} \
    J2REDIR=${JDK_PATH} \
    JAVA_HOME=${JDK_PATH} \
    DERBY_HOME=${JDK_PATH}/db

# Setup the files needed to run Gradle as a daemon under s6
ARG S6_SVC_DIR=/etc/s6-overlay/s6-rc.d
ARG GR_SVC_DIR=${S6_SVC_DIR}/gradle

RUN mkdir -p ${GR_SVC_DIR}

RUN cat <<EOF > ${GR_SVC_DIR}/type
longrun
EOF

RUN cat <<EOF > ${GR_SVC_DIR}/run
#!/command/with-contenv execlineb
/opt/gradle-${GRADLE_VER}/bin/gradle --foreground
EOF

RUN chmod +x ${GR_SVC_DIR}/run

RUN cat <<EOF > ${GR_SVC_DIR}/finish
#!/command/with-contenv execlineb
/opt/gradle-${GRADLE_VER}/bin/gradle --stop
EOF

RUN chmod +x ${GR_SVC_DIR}/finish

RUN touch ${S6_SVC_DIR}/user/contents.d/gradle

# Don't override ENTRYPOINT
EOB
```

### Spin up another container and poke it with a pointed stick

```sh
docker run -it --rm java_gradle with-contenv /bin/bash
```

Right off the bat:

```
Welcome to Gradle 7.4!

Here are the highlights of this release:
 - Aggregated test and JaCoCo reports
 - Marking additional test source directories as tests in IntelliJ
 - Support for Adoptium JDKs in Java toolchains

For more details see https://docs.gradle.org/7.4/release-notes.html

Daemon server started.
```

Check it out with a status switch.

```sh
gradle --status
```

```
   PID STATUS   INFO
    35 IDLE     7.4
```

Look a little closer with `ps`.

```sh
ps x | grep gradle
```

```
   25 ?        S      0:00 s6-supervise gradle
   35 ?        Ssl    0:02 /opt/jdk-17.0.2/bin/java -Xmx64m -Xms64m -Dorg.gradle.appname=gradle -classpath /opt/gradle-7.4/lib/gradle-launcher-7.4.jar org.gradle.launcher.GradleMain --foreground
  164 pts/0    S+     0:00 grep gradle
```

Looks like we're good to go. Shut down the container.

## Next, create a project directory and gin up some source code.

### Create a project directory:

```sh
mkdir dde_gradle
cd dde_gradle
```

### Prepare to gin up some source code.

This is where it gets a little tricky. We're going to be following [Gradle's Building Java Applications Sample](https://docs.gradle.org/current/samples/sample_building_java_applications.html), which nearly immediately starts with the `gradle init` scaffolding command. Before we can do that we need to:

1. Start up a container with a bind mount to our source code directory.
2. Figure out a way to run `gradle init` in the mapped directory inside the container.

####  Start up a container with a bind mount to our source code directory

This is easy enough. We'll just mount the current working directory into a folder in the container called `/project`.

To avoid needing a name, we'll just capture the container id in an environment variable called `DDE_ID`.

```sh
DDE_ID=$(docker run -d --rm -v "$(pwd)":/project -w /project java_gradle)
```

Let's test it out by `docker exec`ing a shell into the container daemon and checking `gradle --status`.

```sh
docker exec -it $DDE_ID /bin/bash
```

Thus began an hour long rabbit hole exploring why the paths don't work with s6-overlay and `docker exec`.

Details are available in `s6-overlay,-docker-exec,-and-PATH.md`. 

`docker exec` just jams a new process into the container by changing its cgroup and namespace, and none of the typical methods to load an environment get called (PAM, Bash, s6, etc.). This means that `/command` never gets added to `PATH` which breaks `with-contenv`, so we can't even use that to get the PATH setting we expect to be able to reach our executable.

```
root@061ffe08fe7b:/project# gradle --status
bash: gradle: command not found
root@061ffe08fe7b:/project# with-contenv gradle --status
bash: with-contenv: command not found
root@061ffe08fe7b:/project# /command/with-contenv gradle --status
execlineb: fatal: unable to exec ifelse: No such file or directory
root@061ffe08fe7b:/project# /opt/gradle-7.4/bin/gradle --status
   PID STATUS   INFO
    35 IDLE     7.4
root@061ffe08fe7b:/project# echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

There's two approaches available here if we're sticking with `docker exec`. I haven't looked at `sshd` too much, but it seems like that reads it's own environment files for it's environment configuration.

1. use a `.bashrc`. This assumes that `docker exec` will be used directly. If so, we get an interactive/non-login environment. If instead we interpose a `bash -c` command, we then get a non-interactive/non-login environment
2. install the s6-overlay symlinks tarball so all the commands in `/command` are available at `/usr/bin`.

More time passed, and other ideas were given consideration. I decided to write a little utility to handle working with Docker Dev Environment derived images. It's called `dde`, and is available [here](https://github.com/blitterated/docker_dev_env_cli). 

While working on the `dde` utility, s6 3.1.0.1 arrived. I went ahead and rebuilt the base Docker Dev Environment image with this version. With it, some of the environment issues went away. I can see my variables and `PATH`s, but there's still no `/command` added to `PATH`.

That being said, the above experiment works now.

```sh
docker exec -it $DDE_ID /bin/bash
```

```sh
gradle --status
```

Here's the output.

```
   PID STATUS   INFO
    33 IDLE     7.4
```

It also works with a direct command.

```sh
docker exec $DDE_ID gradle --status
```

And it even works with a non-login/non-interactive shell.

```sh
docker exec $DDE_ID bash -c 'gradle --status'
```

I'm happy it works because this is the route I chose to add `/command` back into `PATH`.

```sh
docker exec $DDE_ID bash -c 'PATH=/command:${PATH} with-contenv gradle --status'
```

####  Second try: Start up a container with a bind mount to our source code directory

The goals are still:

1. Start up a container with a bind mount to our source code directory.
2. Figure out a way to run `gradle init` in the mapped directory inside the container.

Start over with a fresh container.

```sh
DDE_ID=$(docker run -d --rm -v "$(pwd)":/project -w /project java_gradle)
```

Test it out by `docker exec`ing `gradle --status`.

```sh
docker exec $DDE_ID gradle --status
```

Which looks good.

```
   PID STATUS   INFO
    33 IDLE     7.4
```

So let's init a gradle project in the container and across the bind mount.

```sh
docker exec $DDE_ID gradle init
```

Looks good.

```
BUILD SUCCESSFUL in 7s
```

Listing the project directory in the container

```sh
docker exec $DDE_ID ls /project
```

```
build.gradle
gradle
gradlew
gradlew.bat
settings.gradle
```

And then the bind mount on the host

```sh
ls -1
```

And they match!

```
build.gradle
gradle
gradlew
gradlew.bat
settings.gradle
```






## TODO

* Need to test what type of terminal we get with `docker exec`.
* How does `docker exec` start a process?
* `dde` commands
  * open a terminal in the container. `attach`?
  * retrieve container's ID, short and long
  * retrieve container's name
* 
