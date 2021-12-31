### Create a bash_profile for Docker image

```sh
cat << EOF > bash_profile
# load .bashrc by default
if [ -f ~/.bashrc ]; then
    source ~/.bashrc
fi
EOF
```

### Create a bashrc for Docker image

```sh
cat << EOF > bashrc
export PAGER=less
EOF
```

### Create a Dockerfile

See [Setup man pages in a minimized Ubuntu container](https://github.com/blitterated/docker_dev_env/wiki/Setup-man-pages-in-a-minimized-Ubuntu-container) for the origin of `provision.sh`

```sh
cat <<"EOF" > Dockerfile
FROM ubuntu

MAINTAINER blitterated blitterated@protonmail.com

COPY bash_profile /root/.bash_profile
COPY bashrc /root/.bashrc
COPY provision.sh /root/provision.sh

RUN /root/provision.sh
EOF
```

### Build the docker-dev-env image from Dockerfile

```sh
docker build -t dde .
```

### Run the docker-dev-env image

```sh
docker run -it --rm --init dde /bin/bash
```