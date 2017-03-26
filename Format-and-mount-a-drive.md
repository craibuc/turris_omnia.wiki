## Instructions
### Identify
~~~bash
root@turris:~# df -T
Filesystem           Type       1K-blocks      Used Available Use% Mounted on
/dev/mmcblk0p1       btrfs        7633920    300976   7337044   4% /
tmpfs                tmpfs         515716    254252    261464  49% /tmp
tmpfs                tmpfs            512         4       508   1% /dev
/dev/sda2            ext3       480424716 359444036  96569852  79% /mnt/jetdrive
/dev/sda2            ext3       480424716 359444036  96569852  79% /tmp/run/mountd/sda2
/dev/sda1            vfat          201633         1    201633   0% /tmp/run/mountd/sda1
/dev/sdb1            vfat        30472928   7478048  22994880  25% /tmp/run/mountd/sdb1 <----- this one
~~~
### Unmount

~~~bash
root@turris:~# umount /dev/sdb1
~~~

### Format

~~~bash
root@turris:~# mkfs.ext3 /dev/sdb1 -L NEW_LABEL
mke2fs 1.42.12 (29-Aug-2014)
/dev/sdb1 contains a vfat file system labelled 'OLD_LABEL'
Proceed anyway? (y,n) y
Creating filesystem with 7621344 4k blocks and 1908736 inodes
Filesystem UUID: 5e7f5135-c923-4ec5-b6b4-17e76908b4c0
Superblock backups stored on blocks: 
	32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208, 
	4096000

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (32768 blocks): done
Writing superblocks and filesystem accounting information: done  
~~~

### Mount
~~~bash
root@turris:~# mount /dev/sdb1 /mnt/usb_drive
~~~

### Access
~~~bash
root@turris:~# cd /mnt/usb_drive
root@turris:~# ls -al
drwx------    2 root     root         16384 Mar 26 10:48 lost+found/
~~~

## Reference
* [Linux and Unix mount and umount](http://www.computerhope.com/unix/umount.htm)