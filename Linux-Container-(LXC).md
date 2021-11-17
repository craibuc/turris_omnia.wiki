## Create a container

* Create a [LXC container](https://docs.turris.cz/geek/lxc/lxc/)

## Access container from router

```bash
# connect to router
ssh root@192.168.1.1

# attach container
lxc-attach <container_name>
```

## config

```
# /srv/lxc/[container name]/config

# Template used to create this container: /usr/share/lxc/templates/lxc-download
# Parameters passed to the template: --dist Ubuntu --release Focal --arch armv7l --server repo.turris.cz/lxc --no-validate
# For additional config options, please look at lxc.container.conf(5)

# Uncomment the following line to support nesting containers:
#lxc.include = /usr/share/lxc/config/nesting.conf
# (Be aware this has security implications)

# Some workarounds
# Template to generate fixed MAC address

# Distribution configuration
lxc.arch = armv7l

# Container specific configuration
lxc.include = /usr/share/lxc/config/common.conf
lxc.hook.start-host = /usr/share/lxc/hooks/systemd-workaround
lxc.rootfs.path = btrfs:/srv/lxc/ubuntu_focal/rootfs
lxc.uts.name = ubuntu_focal

# https://askubuntu.com/questions/1050460/how-to-mount-smb-share-on-ubuntu-18-04
# https://forum.turris.cz/t/give-lxc-contain-access-to-files-on-the-host/12930
lxc.mount.entry = /mnt/raid/ mnt/raid none bind 0 0

# Network configuration
lxc.net.0.type = veth
lxc.net.0.link = br-lan
lxc.net.0.flags = up
lxc.net.0.name = eth0
lxc.net.0.hwaddr = b2:ea:0c:a5:b4:e1
```

## Enable ssh access to container

[How to Enable SSH on Ubuntu 18.04](https://linuxize.com/post/how-to-enable-ssh-on-ubuntu-18-04/)

```bash
# connect to router
ssh root@192.168.1.1

# attach container
lxc-attach <container_name>

# install ssh pacakge
sudo apt update
sudo apt install openssh-server

# check status; type 'q' to quit
sudo systemctl status ssh

# change filewall rule
sudo ufw allow ssh

# exit container
exit

# exit router
exit
```

## Install Emby (DLNA server)

Follow `Ubuntu Armv7 (armhf)` instructions from [Emby Server for Linux](https://emby.media/linux-server.html):
```bash
# ssh to container
ssh root@192.168.X.Y
# or
# ssh to router, then attach container
ssh root@192.168.X.1
lxc-attach <container_name>

# download package
wget https://github.com/MediaBrowser/Emby.Releases/releases/download/4.5.3.0/emby-server-deb_4.5.3.0_armhf.deb
# install package
dpkg -i emby-server-deb_4.5.3.0_armhf.deb

# get IP address of container
hostname -I
```

* open Emby's UI `http://<LXC container's IP address>:8096` in browser and complete configuration

## Reference

* [Linux Containers](https://linuxcontainers.org/)
* [LXC](https://en.wikipedia.org/wiki/LXC)