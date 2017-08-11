# Create a sparse image

* Time Machine will only write to HFS drives, and this virtual drive is one.
* Unlike other virtual drives, a sparse image only grows when you add information to it – so it will only take up space on your networked drive as needed.
* You can set a maximum size for your sparse image, effectively capping how much of your network drive’s space Time Machine will ever take up.

Create image that is a combination of the machine's name and its MAC address:
~~~bash
$ cd ~/Desktop
$ HN=`hostname | cut -f1 -d.`
$ MA=`ifconfig en0 | egrep ether | sed "s|:||g" | cut -f2 -d' '`
$ hdiutil create -size 350g -type SPARSEBUNDLE -fs "HFS+J" -volname "TM_$HN" $HN\_$MA.sparsebundle 
~~~

Copy the sparsebundle to router:
~~~bash
$ rsync -avE <machine_name>_<MAC address>.sparsebundle /Volumes/Qbackup/
~~~

Tell Time Machine to use your virtual drive for backups:
~~~bash
$ sudo tmutil setdestination /Volumes/TimeMachine
~~~

Enable remote-disk support:
~~~bash
$ defaults write com.apple.systempreferences TMShowUnsupportedNetworkVolumes 1
~~~

References:

* [Turn Your NAS Or Windows Share Into A Time Machine Backup ](http://www.makeuseof.com/tag/turn-nas-windows-share-time-machine-backup/)
* [How to setup Time Machine with your NETGEAR router](https://kb.netgear.com/21360/How-to-setup-Time-Machine-with-your-NETGEAR-router)
* [How to setup your QNAP NAS with Apple Time Machine](https://wiki.qnap.com/wiki/How_to_setup_your_QNAP_NAS_with_Apple_Time_Machine)
* [Time Machine backups on SMB share](http://blog.xemantic.com/2008/04/timemachine-backups-on-smb-share.html)
* [HowTo: Make Ubuntu a Perfect Mac File Server and Time Machine Volume](https://kremalicious.com/ubuntu-as-mac-file-server-and-time-machine-volume/)
* [Does OpenWRT support: AFP, HFS+ FileSystem, TimeMachine?](https://forum.openwrt.org/viewtopic.php?id=22840)
* [Time Capsule on OpenWRT (Apple File Protocol Server with Time Machine Support)](https://wiki.openwrt.org/doc/howto/timemachine)
