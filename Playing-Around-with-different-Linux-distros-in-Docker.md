## Arch

```sh
docker run -it --rm --init archlinux bash
```
```sh
# update packages
pacman -Syy

# see if Vim is already installed
pacman -Qi vim

# search for the Vim package
apt-cache search vim

# install Vim
pacman -S vim
```

## Alpine

```sh
docker run -it --rm --init alpine /bin/ash
```
```sh
# update packages
apk update

# see if Vim is already installed
apk -e info vim

# search for the Vim package
apk search vim

# install Vim
apk add vim
```

## Ubuntu (Minimal)

```sh
docker run -it --rm --init ubuntu bash
```
```sh
# update packages
apt update

# see if Vim is already installed
dpkg -l vim
  
# search for the Vim package
apt search vim

# install Vim
apt install vim
  
# see location of all files installed by package
dpkg -S vim
```


## Minimal Debian, by Bitnami

```sh
docker run -it --rm --init bitnami/minideb:latest bash
```
```sh
# update packages
apt update

# see if Vim is already installed
dpkg -l vim
  
# search for the Vim package
apt search vim

# install Vim
apt install vim
  
# see location of all files installed by package
dpkg -S vim
```