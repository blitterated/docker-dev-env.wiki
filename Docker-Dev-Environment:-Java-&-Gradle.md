# Create a Java and Gradle dev environment

### Create project dirs:

```sh
mkdir dde_gradle
cd dde_gradle
mkdir dev_env
```

###Build a dev image based on dde, java, and gradle

This uses a heredoc approach discussed in [dockerfile best practices](Heredoc idea from https://docs.docker.com/develop/develop-images/dockerfile_best-practices/).

The quotes ("") around `EOF` are important. We don't want string substitution to occur before `docker build` begins interpreting the text stream. Otherwise, we just get empty values.

The dde image will already have basic linux CLI utils and s6 installed already.

The latest [OpenJDK is available here](https://gradle.org/releases/).

The latest [Gradle is available here](https://gradle.org/releases/).

```sh
docker build -t java_gradle -f- . <<"EOF"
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
EOF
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

