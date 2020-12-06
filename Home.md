Welcome to the turris_omnia wiki!

## Bash 

```bash
# IP address
hostname -I

# find files that contain text matching 'pattern'
grep -rnw '/path/to/somewhere/' -e 'pattern'
```
## Linux

* [ssh](ssh)

## OpenWRT

* [Universal-Configuration-Interface-(UCI)](Universal-Configuration-Interface-(UCI))

### Packages

#### DLNA
* [miniDLNA](miniDLNA) - a DLNA server
* [gerbera](gerbera) - a DLNA server

#### Others
* [OpenVPN](OpenVPN)
* [transmission](transmission)

## LXC (LinuX Container)

* Create a [LXC container](https://docs.turris.cz/geek/lxc/lxc/)

### Access container from router

```bash
# connect to router
ssh root@192.168.1.1

# attach container
lxc-attach <container_name>
```

### Enable ssh access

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

### Install Emby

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
