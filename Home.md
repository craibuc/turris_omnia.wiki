Welcome to the turris_omnia wiki!

## Router

* [ssh](ssh)
* [miniDLNA](miniDLNA) - a DLNA server
* [OpenVPN](OpenVPN)
* [transmission](transmission)
* [gerbera](gerbera) - a DLNA server

## LXC (LinuX Container)

* Create a [LXC container](https://docs.turris.cz/geek/lxc/lxc/)
* Enable ssh access

### Install Emby

Follow `Ubuntu Armv7 (armhf)` instructions from [Emby Server for Linux](https://emby.media/linux-server.html):
```bash
# ssh to container
# or
# ssh to router, then attach container

# download package
wget https://github.com/MediaBrowser/Emby.Releases/releases/download/4.5.3.0/emby-server-deb_4.5.3.0_armhf.deb
# install package
dpkg -i emby-server-deb_4.5.3.0_armhf.deb

# get IP address of container
hostname -I
```

* open Emby's UI `http://<LXC container's IP address>:8096` in browser and complete configuration
