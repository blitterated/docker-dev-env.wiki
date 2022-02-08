# \$PATH behavior with Docker ENV and s6-overlay's init

Not sure if this is intentional behavior or not. I check it out with s6-overlay in a few different permutations.

## UPDATE: It's intetional behavior

Skarnet states in this [GitHub issue comment](zhttps://github.com/just-containers/s6-overlay/issues/388#issuecomment-1025319639) the correct ways to handle this in 3.0.0.2 and with a new variable in 3.1.0.0.

>The thing is that it's always a mistake to import PATH from the host environment. It's not safe at all. To prevent that, s6-overlay v3.0.0.2 and later remove PATH from the list of imported variables, on purpose.
>
>By default, your services are started with a /command:/usr/bin:/bin PATH. With the current version, 3.0.0.2, you can change it by modifying the /etc/s6-overlay/config/global\_path variable; but users have reported that it wasn't a practical way of configuring it, so in the incoming version, 3.1.0.0 which will be out early this week, the global path is read from the S6\_GLOBAL\_PATH container variable instead - you can declare it in your Dockerfile.
>
>That said, your workaround isn't a workaround at all: it's the correct fix. Adapting the PATH to the needs of each service is the secure way of proceeding, and if the rest of your services are working, I encourage you to keep the PATH modification local to your java invocation. And it will work with 3.0.0.2 as well as 3.1.0.0 and hopefully any future version.

Here's the original `run` script and the workaround script mentioned above:

```sh
#!/command/with-contenv sh

java -version
```

```sh
#!/command/with-contenv sh

PATH=/opt/java/openjdk/bin:$PATH
java -version
```

Here's the above restated by skarnet in [another GitHub issue comment](https://github.com/just-containers/s6-overlay/issues/393#issuecomment-1028328286).

>It is a mistake to import the PATH variable from the host container, even with `with-contenv` previous versions of s6-overlay accepted it, but we fixed that in v3 by removing PATH from the list of imported environment variables.
>
>The default PATH in your services is `/command:/usr/bin:/bin`; if you need other directories there, set an appropriate PATH in every service.
You can also change the default PATH by modifying the `/etc/s6-overlay/config/global_path` in version 3.0.0.2, or via the `S6_GLOBAL_PATH` environment variable in version 3.1.0.0 which will be released soon (or in the s6-overlay git head).

# The Experiments

Here's the list of experiments:

* s6-overlay 3.0.0.2 with no `ENTRYPOINT`
* s6-overlay 3.0.0.2 with `init` as `ENTRYPOINT`
* s6-overlay 3.0.0.2 with `init` as `ENTRYPOINT` and `S6_KEEP_ENV=1`
* s6-overlay 2.2.0.3 with `init` as `ENTRYPOINT`

All Dockerfiles add the following to the environment with ENV:

* `PATH=$PATH:/opt/foo`
* `FOOBAR=22`


## s6-overlay 3.0.0.2 with no `ENTRYPOINT`

This one acts as the control in these experiments. It's almost moot to even install s6 for this particular iteration.

Dockerfile as here doc:

```
cat <<"EOF" > Dockerfile-noinit
FROM ubuntu

RUN apt update && apt --yes upgrade && \
    apt install --yes tar xz-utils

ARG S6_OVERLAY_VERSION=3.0.0.2

ADD https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-noarch-${S6_OVERLAY_VERSION}.tar.xz /tmp
RUN tar -C / -Jxpf /tmp/s6-overlay-noarch-${S6_OVERLAY_VERSION}.tar.xz
ADD https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-x86_64-${S6_OVERLAY_VERSION}.tar.xz /tmp
RUN tar -C / -Jxpf /tmp/s6-overlay-x86_64-${S6_OVERLAY_VERSION}.tar.xz

ENV PATH=$PATH:/opt/foo \
    FOOBAR=22
EOF
```

Build an image and run a container.

```
docker build -f Dockerfile-noinit -t noinit .
docker run -it --rm noinit /bin/bash
```

Examining the results of running `env`, we can see that `env` shows a full `$PATH` with `/opt/foo` and also shows `FOOBAR=22`. There's also a lot more being displayed in the environment.

```
root@90e436986b06:/# env
HOSTNAME=90e436986b06
PWD=/
HOME=/root
LS_COLORS=rs=0:di=01;34:ln=01;36:mh=00:pi=40;33:so=01;35:do=01;35:bd=40;33;01:cd=40;33;01:or=40;31;01:mi=00:su=37;41:sg=30;43:ca=30;41:tw=30;42:ow=34;42:st=37;44:ex=01;32:*.tar=01;31:*.tgz=01;31:*.arc=01;31:*.arj=01;31:*.taz=01;31:*.lha=01;31:*.lz4=01;31:*.lzh=01;31:*.lzma=01;31:*.tlz=01;31:*.txz=01;31:*.tzo=01;31:*.t7z=01;31:*.zip=01;31:*.z=01;31:*.dz=01;31:*.gz=01;31:*.lrz=01;31:*.lz=01;31:*.lzo=01;31:*.xz=01;31:*.zst=01;31:*.tzst=01;31:*.bz2=01;31:*.bz=01;31:*.tbz=01;31:*.tbz2=01;31:*.tz=01;31:*.deb=01;31:*.rpm=01;31:*.jar=01;31:*.war=01;31:*.ear=01;31:*.sar=01;31:*.rar=01;31:*.alz=01;31:*.ace=01;31:*.zoo=01;31:*.cpio=01;31:*.7z=01;31:*.rz=01;31:*.cab=01;31:*.wim=01;31:*.swm=01;31:*.dwm=01;31:*.esd=01;31:*.jpg=01;35:*.jpeg=01;35:*.mjpg=01;35:*.mjpeg=01;35:*.gif=01;35:*.bmp=01;35:*.pbm=01;35:*.pgm=01;35:*.ppm=01;35:*.tga=01;35:*.xbm=01;35:*.xpm=01;35:*.tif=01;35:*.tiff=01;35:*.png=01;35:*.svg=01;35:*.svgz=01;35:*.mng=01;35:*.pcx=01;35:*.mov=01;35:*.mpg=01;35:*.mpeg=01;35:*.m2v=01;35:*.mkv=01;35:*.webm=01;35:*.ogm=01;35:*.mp4=01;35:*.m4v=01;35:*.mp4v=01;35:*.vob=01;35:*.qt=01;35:*.nuv=01;35:*.wmv=01;35:*.asf=01;35:*.rm=01;35:*.rmvb=01;35:*.flc=01;35:*.avi=01;35:*.fli=01;35:*.flv=01;35:*.gl=01;35:*.dl=01;35:*.xcf=01;35:*.xwd=01;35:*.yuv=01;35:*.cgm=01;35:*.emf=01;35:*.ogv=01;35:*.ogx=01;35:*.aac=00;36:*.au=00;36:*.flac=00;36:*.m4a=00;36:*.mid=00;36:*.midi=00;36:*.mka=00;36:*.mp3=00;36:*.mpc=00;36:*.ogg=00;36:*.ra=00;36:*.wav=00;36:*.oga=00;36:*.opus=00;36:*.spx=00;36:*.xspf=00;36:
TERM=xterm
SHLVL=1
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/foo
FOOBAR=22
_=/usr/bin/env
```

## s6-overlay 3.0.0.2 with init as ENTRYPOINT

Dockerfile as here doc:

```
cat <<"EOF" > Dockerfile-withinit
FROM ubuntu

RUN apt update && apt --yes upgrade && \
    apt install --yes tar xz-utils

ARG S6_OVERLAY_VERSION=3.0.0.2

ADD https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-noarch-${S6_OVERLAY_VERSION}.tar.xz /tmp
RUN tar -C / -Jxpf /tmp/s6-overlay-noarch-${S6_OVERLAY_VERSION}.tar.xz
ADD https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-x86_64-${S6_OVERLAY_VERSION}.tar.xz /tmp
RUN tar -C / -Jxpf /tmp/s6-overlay-x86_64-${S6_OVERLAY_VERSION}.tar.xz

ENV PATH=$PATH:/opt/foo \
    FOOBAR=22

ENTRYPOINT ["/init"]
EOF
```

Build an image and run a container.

```sh
docker build -f Dockerfile-withinit -t withinit .
docker run -it --rm withinit /bin/bash
```

Examining the results of running `env` and then `with-contenv env`, we can see that `env` shows none of the settings made with `ENV` in the Dockerfile. `with-contenv env` brings back `FOOBAR=22`, but `/opt/foo` is still  missing from `$PATH`. `$PATH` also appears to be minimal.

```
root@c9c47300f41e:/# env
PWD=/
LS_COLORS=
SHLVL=1
PATH=/command:/usr/bin:/bin
_=/usr/bin/env

root@c9c47300f41e:/# with-contenv env
TERM=xterm
PATH=/command:/usr/bin:/bin
PWD=/
FOOBAR=22
HOME=/root
HOSTNAME=c9c47300f41e

root@c9c47300f41e:/# exit
```

## s6-overlay 3.0.0.2 with `init` as `ENTRYPOINT` and `S6_KEEP_ENV=1`

Dockerfile as here doc:

```
cat <<"EOF" > Dockerfile-keepenv
FROM ubuntu

RUN apt update && apt --yes upgrade && \
    apt install --yes tar xz-utils

ARG S6_OVERLAY_VERSION=3.0.0.2

ADD https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-noarch-${S6_OVERLAY_VERSION}.tar.xz /tmp
RUN tar -C / -Jxpf /tmp/s6-overlay-noarch-${S6_OVERLAY_VERSION}.tar.xz
ADD https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-x86_64-${S6_OVERLAY_VERSION}.tar.xz /tmp
RUN tar -C / -Jxpf /tmp/s6-overlay-x86_64-${S6_OVERLAY_VERSION}.tar.xz

ENV PATH=$PATH:/opt/foo \
    FOOBAR=22 \
    S6_KEEP_ENV=1

ENTRYPOINT ["/init"]
EOF
```

Build an image and run a container.

```
docker build -f Dockerfile-keepenv -t keepenv .
docker run -it --rm keepenv /bin/bash
```

Examining the results of running `env` and then `with-contenv env`, we can see that in both cases `env` shows a full set of environment variables including `FOOBAR=22`. However, `$PATH` appears to be minimal once again, and it's missing `/opt/foo`.

```
root@9dee2d9d5c07:/# env
HOSTNAME=9dee2d9d5c07
PWD=/
HOME=/root
LS_COLORS=rs=0:di=01;34:ln=01;36:mh=00:pi=40;33:so=01;35:do=01;35:bd=40;33;01:cd=40;33;01:or=40;31;01:mi=00:su=37;41:sg=30;43:ca=30;41:tw=30;42:ow=34;42:st=37;44:ex=01;32:*.tar=01;31:*.tgz=01;31:*.arc=01;31:*.arj=01;31:*.taz=01;31:*.lha=01;31:*.lz4=01;31:*.lzh=01;31:*.lzma=01;31:*.tlz=01;31:*.txz=01;31:*.tzo=01;31:*.t7z=01;31:*.zip=01;31:*.z=01;31:*.dz=01;31:*.gz=01;31:*.lrz=01;31:*.lz=01;31:*.lzo=01;31:*.xz=01;31:*.zst=01;31:*.tzst=01;31:*.bz2=01;31:*.bz=01;31:*.tbz=01;31:*.tbz2=01;31:*.tz=01;31:*.deb=01;31:*.rpm=01;31:*.jar=01;31:*.war=01;31:*.ear=01;31:*.sar=01;31:*.rar=01;31:*.alz=01;31:*.ace=01;31:*.zoo=01;31:*.cpio=01;31:*.7z=01;31:*.rz=01;31:*.cab=01;31:*.wim=01;31:*.swm=01;31:*.dwm=01;31:*.esd=01;31:*.jpg=01;35:*.jpeg=01;35:*.mjpg=01;35:*.mjpeg=01;35:*.gif=01;35:*.bmp=01;35:*.pbm=01;35:*.pgm=01;35:*.ppm=01;35:*.tga=01;35:*.xbm=01;35:*.xpm=01;35:*.tif=01;35:*.tiff=01;35:*.png=01;35:*.svg=01;35:*.svgz=01;35:*.mng=01;35:*.pcx=01;35:*.mov=01;35:*.mpg=01;35:*.mpeg=01;35:*.m2v=01;35:*.mkv=01;35:*.webm=01;35:*.ogm=01;35:*.mp4=01;35:*.m4v=01;35:*.mp4v=01;35:*.vob=01;35:*.qt=01;35:*.nuv=01;35:*.wmv=01;35:*.asf=01;35:*.rm=01;35:*.rmvb=01;35:*.flc=01;35:*.avi=01;35:*.fli=01;35:*.flv=01;35:*.gl=01;35:*.dl=01;35:*.xcf=01;35:*.xwd=01;35:*.yuv=01;35:*.cgm=01;35:*.emf=01;35:*.ogv=01;35:*.ogx=01;35:*.aac=00;36:*.au=00;36:*.flac=00;36:*.m4a=00;36:*.mid=00;36:*.midi=00;36:*.mka=00;36:*.mp3=00;36:*.mpc=00;36:*.ogg=00;36:*.ra=00;36:*.wav=00;36:*.oga=00;36:*.opus=00;36:*.spx=00;36:*.xspf=00;36:
TERM=xterm
SHLVL=1
PATH=/command:/usr/bin:/bin
FOOBAR=22
S6_KEEP_ENV=1
_=/usr/bin/env

root@9dee2d9d5c07:/# with-contenv env
HOSTNAME=9dee2d9d5c07
PWD=/
HOME=/root
LS_COLORS=rs=0:di=01;34:ln=01;36:mh=00:pi=40;33:so=01;35:do=01;35:bd=40;33;01:cd=40;33;01:or=40;31;01:mi=00:su=37;41:sg=30;43:ca=30;41:tw=30;42:ow=34;42:st=37;44:ex=01;32:*.tar=01;31:*.tgz=01;31:*.arc=01;31:*.arj=01;31:*.taz=01;31:*.lha=01;31:*.lz4=01;31:*.lzh=01;31:*.lzma=01;31:*.tlz=01;31:*.txz=01;31:*.tzo=01;31:*.t7z=01;31:*.zip=01;31:*.z=01;31:*.dz=01;31:*.gz=01;31:*.lrz=01;31:*.lz=01;31:*.lzo=01;31:*.xz=01;31:*.zst=01;31:*.tzst=01;31:*.bz2=01;31:*.bz=01;31:*.tbz=01;31:*.tbz2=01;31:*.tz=01;31:*.deb=01;31:*.rpm=01;31:*.jar=01;31:*.war=01;31:*.ear=01;31:*.sar=01;31:*.rar=01;31:*.alz=01;31:*.ace=01;31:*.zoo=01;31:*.cpio=01;31:*.7z=01;31:*.rz=01;31:*.cab=01;31:*.wim=01;31:*.swm=01;31:*.dwm=01;31:*.esd=01;31:*.jpg=01;35:*.jpeg=01;35:*.mjpg=01;35:*.mjpeg=01;35:*.gif=01;35:*.bmp=01;35:*.pbm=01;35:*.pgm=01;35:*.ppm=01;35:*.tga=01;35:*.xbm=01;35:*.xpm=01;35:*.tif=01;35:*.tiff=01;35:*.png=01;35:*.svg=01;35:*.svgz=01;35:*.mng=01;35:*.pcx=01;35:*.mov=01;35:*.mpg=01;35:*.mpeg=01;35:*.m2v=01;35:*.mkv=01;35:*.webm=01;35:*.ogm=01;35:*.mp4=01;35:*.m4v=01;35:*.mp4v=01;35:*.vob=01;35:*.qt=01;35:*.nuv=01;35:*.wmv=01;35:*.asf=01;35:*.rm=01;35:*.rmvb=01;35:*.flc=01;35:*.avi=01;35:*.fli=01;35:*.flv=01;35:*.gl=01;35:*.dl=01;35:*.xcf=01;35:*.xwd=01;35:*.yuv=01;35:*.cgm=01;35:*.emf=01;35:*.ogv=01;35:*.ogx=01;35:*.aac=00;36:*.au=00;36:*.flac=00;36:*.m4a=00;36:*.mid=00;36:*.midi=00;36:*.mka=00;36:*.mp3=00;36:*.mpc=00;36:*.ogg=00;36:*.ra=00;36:*.wav=00;36:*.oga=00;36:*.opus=00;36:*.spx=00;36:*.xspf=00;36:
TERM=xterm
SHLVL=1
PATH=/command:/usr/bin:/bin
FOOBAR=22
S6_KEEP_ENV=1
_=/command/with-contenv
```

## s6-overlay 2.2.0.3 with `init` as `ENTRYPOINT`

Dockerfile as here doc:

```
cat <<"EOF" > Dockerfile-olds6
FROM ubuntu

RUN apt update && apt --yes upgrade

ADD https://github.com/just-containers/s6-overlay/releases/download/v2.2.0.3/s6-overlay-amd64-installer /tmp/

RUN chmod +x /tmp/s6-overlay-amd64-installer && \
    /tmp/s6-overlay-amd64-installer /

ENV PATH=$PATH:/opt/foo \
    FOOBAR=22 \
    S6_KEEP_ENV=1

ENTRYPOINT ["/init"]
EOF
```

Build an image and run a container.

```
docker build -f Dockerfile-olds6 -t olds6 .
docker run -it --rm olds6 /bin/bash
```

Examining the results of running `env` and then `with-contenv env`, we can see that in both cases `env` shows a full set of environment variables including `FOOBAR=22` and our modified `$PATH`.

```
root@4b945b1e9ff9:/# env
HOSTNAME=4b945b1e9ff9
S6_LOGGING=0
PWD=/
HOME=/root
LS_COLORS=rs=0:di=01;34:ln=01;36:mh=00:pi=40;33:so=01;35:do=01;35:bd=40;33;01:cd=40;33;01:or=40;31;01:mi=00:su=37;41:sg=30;43:ca=30;41:tw=30;42:ow=34;42:st=37;44:ex=01;32:*.tar=01;31:*.tgz=01;31:*.arc=01;31:*.arj=01;31:*.taz=01;31:*.lha=01;31:*.lz4=01;31:*.lzh=01;31:*.lzma=01;31:*.tlz=01;31:*.txz=01;31:*.tzo=01;31:*.t7z=01;31:*.zip=01;31:*.z=01;31:*.dz=01;31:*.gz=01;31:*.lrz=01;31:*.lz=01;31:*.lzo=01;31:*.xz=01;31:*.zst=01;31:*.tzst=01;31:*.bz2=01;31:*.bz=01;31:*.tbz=01;31:*.tbz2=01;31:*.tz=01;31:*.deb=01;31:*.rpm=01;31:*.jar=01;31:*.war=01;31:*.ear=01;31:*.sar=01;31:*.rar=01;31:*.alz=01;31:*.ace=01;31:*.zoo=01;31:*.cpio=01;31:*.7z=01;31:*.rz=01;31:*.cab=01;31:*.wim=01;31:*.swm=01;31:*.dwm=01;31:*.esd=01;31:*.jpg=01;35:*.jpeg=01;35:*.mjpg=01;35:*.mjpeg=01;35:*.gif=01;35:*.bmp=01;35:*.pbm=01;35:*.pgm=01;35:*.ppm=01;35:*.tga=01;35:*.xbm=01;35:*.xpm=01;35:*.tif=01;35:*.tiff=01;35:*.png=01;35:*.svg=01;35:*.svgz=01;35:*.mng=01;35:*.pcx=01;35:*.mov=01;35:*.mpg=01;35:*.mpeg=01;35:*.m2v=01;35:*.mkv=01;35:*.webm=01;35:*.ogm=01;35:*.mp4=01;35:*.m4v=01;35:*.mp4v=01;35:*.vob=01;35:*.qt=01;35:*.nuv=01;35:*.wmv=01;35:*.asf=01;35:*.rm=01;35:*.rmvb=01;35:*.flc=01;35:*.avi=01;35:*.fli=01;35:*.flv=01;35:*.gl=01;35:*.dl=01;35:*.xcf=01;35:*.xwd=01;35:*.yuv=01;35:*.cgm=01;35:*.emf=01;35:*.ogv=01;35:*.ogx=01;35:*.aac=00;36:*.au=00;36:*.flac=00;36:*.m4a=00;36:*.mid=00;36:*.midi=00;36:*.mka=00;36:*.mp3=00;36:*.mpc=00;36:*.ogg=00;36:*.ra=00;36:*.wav=00;36:*.oga=00;36:*.opus=00;36:*.spx=00;36:*.xspf=00;36:
TERM=xterm
SHLVL=1
CWD=/
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/foo
FOOBAR=22
S6_KEEP_ENV=1
_=/usr/bin/env

root@4b945b1e9ff9:/# with-contenv env
HOSTNAME=4b945b1e9ff9
S6_LOGGING=0
PWD=/
HOME=/root
LS_COLORS=rs=0:di=01;34:ln=01;36:mh=00:pi=40;33:so=01;35:do=01;35:bd=40;33;01:cd=40;33;01:or=40;31;01:mi=00:su=37;41:sg=30;43:ca=30;41:tw=30;42:ow=34;42:st=37;44:ex=01;32:*.tar=01;31:*.tgz=01;31:*.arc=01;31:*.arj=01;31:*.taz=01;31:*.lha=01;31:*.lz4=01;31:*.lzh=01;31:*.lzma=01;31:*.tlz=01;31:*.txz=01;31:*.tzo=01;31:*.t7z=01;31:*.zip=01;31:*.z=01;31:*.dz=01;31:*.gz=01;31:*.lrz=01;31:*.lz=01;31:*.lzo=01;31:*.xz=01;31:*.zst=01;31:*.tzst=01;31:*.bz2=01;31:*.bz=01;31:*.tbz=01;31:*.tbz2=01;31:*.tz=01;31:*.deb=01;31:*.rpm=01;31:*.jar=01;31:*.war=01;31:*.ear=01;31:*.sar=01;31:*.rar=01;31:*.alz=01;31:*.ace=01;31:*.zoo=01;31:*.cpio=01;31:*.7z=01;31:*.rz=01;31:*.cab=01;31:*.wim=01;31:*.swm=01;31:*.dwm=01;31:*.esd=01;31:*.jpg=01;35:*.jpeg=01;35:*.mjpg=01;35:*.mjpeg=01;35:*.gif=01;35:*.bmp=01;35:*.pbm=01;35:*.pgm=01;35:*.ppm=01;35:*.tga=01;35:*.xbm=01;35:*.xpm=01;35:*.tif=01;35:*.tiff=01;35:*.png=01;35:*.svg=01;35:*.svgz=01;35:*.mng=01;35:*.pcx=01;35:*.mov=01;35:*.mpg=01;35:*.mpeg=01;35:*.m2v=01;35:*.mkv=01;35:*.webm=01;35:*.ogm=01;35:*.mp4=01;35:*.m4v=01;35:*.mp4v=01;35:*.vob=01;35:*.qt=01;35:*.nuv=01;35:*.wmv=01;35:*.asf=01;35:*.rm=01;35:*.rmvb=01;35:*.flc=01;35:*.avi=01;35:*.fli=01;35:*.flv=01;35:*.gl=01;35:*.dl=01;35:*.xcf=01;35:*.xwd=01;35:*.yuv=01;35:*.cgm=01;35:*.emf=01;35:*.ogv=01;35:*.ogx=01;35:*.aac=00;36:*.au=00;36:*.flac=00;36:*.m4a=00;36:*.mid=00;36:*.midi=00;36:*.mka=00;36:*.mp3=00;36:*.mpc=00;36:*.ogg=00;36:*.ra=00;36:*.wav=00;36:*.oga=00;36:*.opus=00;36:*.spx=00;36:*.xspf=00;36:
TERM=xterm
SHLVL=1
CWD=/
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/foo
FOOBAR=22
S6_KEEP_ENV=1
_=/usr/bin/with-contenv
```

## Conclusions

In s6-overlay 3.0.0.2, possibly starting in 3.0.0.0 (untested), the `init` process scrubs the environment down to a very basic one. Somehow in that process, `$PATH` settings with Dockerfile's `ENV` get lost even when using `with-contenv`. I could see this being done for security reasons, but it's a breaking change for anyone not using fully qualified paths to executables in `run` and `finish` scripts as neither `#!/command/with-contenv execlineb` nor `#!/usr/bin/env -S with-contenv execlineb` will bring in the proper `$PATH`.

For the time being, executables, including those in the hashbang, will need to have fully qualified paths.
