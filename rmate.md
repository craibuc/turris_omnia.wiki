## Preliminary

Enable remote editing by adding `RemoteForward` to `~/.ssh/config` to desired hosts:

```bash
Host router omnia
    HostName 192.168.1.1
    User root
    RemoteForward 52698 127.0.0.1:52698

Host focal
    HostName 192.168.1.100
    User root
    RemoteForward 52698 127.0.0.1:52698
```

## Install

```bash
# connect to router (or container)
ssh router

# install package
sudo wget -O /usr/local/bin/rmate https://raw.githubusercontent.com/aurora/rmate/master/rmate
sudo chmod a+x /usr/local/bin/rmate
```

## Usage

```bash
# connect to router (or container)
ssh router

# open remote file in Sublime Text
rmate ~/.profile
```

## Reference
* [rmate](https://github.com/aurora/rmate)