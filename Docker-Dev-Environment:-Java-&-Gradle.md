# Create a Java and Gradle dev environment

Creating a development environment in Docker requires that we juggle two contexts. One is the Docker side, the run time and dependency management for the project. The other is the project itself, the source code.

Here we're going to take an iterative approach to building these up. Then at the end, we should have a complete set of files for the Docker development environment, as well as a scaffolded project directory. All the appropriate mappings between the two will be setup as well.

### Create project dirs:

```sh
mkdir dde_gradle
cd dde_gradle
mkdir dev_env
```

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

# Add Java and Gradle to PATH globally
RUN sed -i "$ s|$|:${JDK_PATH}/bin:${JDK_PATH}/db/bin:${JDK_PATH}/jre/bin:/opt/gradle-${GRADLE_VER}/bin|" \
    /etc/s6-overlay/config/global_path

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

# Add Java and Gradle to PATH globally
RUN sed -i "$ s|$|:${JDK_PATH}/bin:${JDK_PATH}/db/bin:${JDK_PATH}/jre/bin:/opt/gradle-${GRADLE_VER}/bin|" \
    /etc/s6-overlay/config/global_path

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