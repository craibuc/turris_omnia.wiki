# Introduction
Create a Time Capsule that is compatible with OS X's Time Machine, that is accessible from a network share.

# Instructions
## Create a network share

Follow the [instructions to create a network share](https://github.com/craibuc/turris_omnia/wiki/Network-Share).

## Create a folder to contain the Time Capsules on the RAID device.

### ssh to Omnia

~~~bash
$ ssh root@192.168.1.1

BusyBox v1.25.1 (2017-06-20 23:41:24 CEST) built-in shell (ash)

  _______  _    _  _____   _____   _____   _____ 
 |__   __|| |  | ||  __ \ |  __ \ |_   _| / ____|
    | |   | |  | || |__) || |__) |  | |  | (___  
    | |   | |  | ||  _  / |  _  /   | |   \___ \ 
    | |   | |__| || | \ \ | | \ \  _| |_  ____) |
    |_|    \____/ |_|  \_\|_|  \_\|_____||_____/ 

root@turris:~# 
~~~

### create folder
~~~bash
root@turris:~# cd /mnt/raid
root@turris:/mnt/raid# mkdir Time Capsules
# ls -al
drwxr-xr-x    1 root     root           116 Aug 20 15:30 .
drwxr-xr-x    1 root     root            86 Aug 20 07:50 ..
drwxr-xr-x    1 root     root           172 Aug 20 14:26 Time Capsules
~~~

## Create a sparse image

Create image that is a combination of the machine's name and its MAC address:
~~~bash
$ cd ~/Desktop

$ HN=`hostname | cut -f1 -d.`
$ MA=`ifconfig en0 | egrep ether | sed "s|:||g" | cut -f2 -d' '`
$ TC="TimeCapsule_$HN"

$ hdiutil create -size 500g -type SPARSEBUNDLE -fs "Journaled HFS+" -volname "$TC" $HN\_$MA.sparsebundle
~~~

## Mount network share

## Copy the sparsebundle to router via the mounted network share (`raid`)
~~~bash
$ rsync -avE $HN\_$MA.sparsebundle/ /Volumes/raid/Time\ Capsules/$HN\_$MA.sparsebundle/
~~~

## Mount the sparsebundle

## Enable remote-disk support in Time Machine
~~~bash
$ defaults write com.apple.systempreferences TMShowUnsupportedNetworkVolumes 1
~~~

## Set Time Machine's destination
~~~bash
$ sudo tmutil setdestination "/Volumes/$TC"
~~~

References:

* [Turn Your NAS Or Windows Share Into A Time Machine Backup ](http://www.makeuseof.com/tag/turn-nas-windows-share-time-machine-backup/)
* [How to setup Time Machine with your NETGEAR router](https://kb.netgear.com/21360/How-to-setup-Time-Machine-with-your-NETGEAR-router)
* [How to setup your QNAP NAS with Apple Time Machine](https://wiki.qnap.com/wiki/How_to_setup_your_QNAP_NAS_with_Apple_Time_Machine)
* [Time Machine backups on SMB share](http://blog.xemantic.com/2008/04/timemachine-backups-on-smb-share.html)
* [HowTo: Make Ubuntu a Perfect Mac File Server and Time Machine Volume](https://kremalicious.com/ubuntu-as-mac-file-server-and-time-machine-volume/)
* [Does OpenWRT support: AFP, HFS+ FileSystem, TimeMachine?](https://forum.openwrt.org/viewtopic.php?id=22840)
* [Time Capsule on OpenWRT (Apple File Protocol Server with Time Machine Support)](https://wiki.openwrt.org/doc/howto/timemachine)
