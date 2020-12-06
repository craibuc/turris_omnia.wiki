## Create a container

* Create a [LXC container](https://docs.turris.cz/geek/lxc/lxc/)

## Access container from router

```bash
# connect to router
ssh root@192.168.1.1

# attach container
lxc-attach <container_name>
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

## Reference

* [Linux Containers](https://linuxcontainers.org/)
* [LXC](https://en.wikipedia.org/wiki/LXC)