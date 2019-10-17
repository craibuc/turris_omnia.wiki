## Build

Identify devices (`/dev/sd?`):
~~~bash
lsblk

NAME         MAJ:MIN RM  SIZE RO TYPE  MOUNTPOINT
sda            8:0    0  3.7T  0 disk              <-- device 0
sdb            8:16   0  3.7T  0 disk              <-- device 1
mtdblock0     31:0    0    1M  0 disk  
mtdblock1     31:1    0    7M  0 disk  
mmcblk0      179:0    0  7.3G  0 disk  
`-mmcblk0p1  179:1    0  7.3G  0 part  /
mmcblk0boot0 179:8    0    4M  1 disk  
mmcblk0boot1 179:16   0    4M  1 disk  
mmcblk0rpmb  179:24   0    4M  0 disk  
~~~

In this example:

- [device 0] = `sda`
- [device 1] = `sdb`

Disable NCQ:
~~~bash
echo 1 > /sys/block/[device 0]/device/queue_depth
echo 1 > /sys/block/[device 1]/device/queue_depth 
~~~

Create array:
~~~bash
mdadm --create --verbose /dev/md0 --level=mirror --raid-devices=2 /dev/[device 0] /dev/[device 1]
~~~

Monitor status:
~~~bash
cat /proc/mdstat
~~~

Create file system:
~~~bash
mkfs.btrfs /dev/md0
~~~

Find UUID for /dev/md0:
~~~bash
lsblk -o NAME,SIZE,MOUNTPOINT,STATE,FSTYPE,MODEL,UUID

NAME          SIZE MOUNTPOINT STATE   FSTYPE            MODEL            UUID
sda           3.7T            running linux_raid_member ST4000DM005-2DP1 f4b01a9e-7349-057d-f5f2-61ccbd78b1ea
`-md0         3.7T                    btrfs                              6282e17f-2797-49dc-b4f9-e9452c35b922  <-- UUID
sdb           3.7T            running linux_raid_member ST4000DM005-2DP1 f4b01a9e-7349-057d-f5f2-61ccbd78b1ea
`-md0         3.7T                    btrfs                              6282e17f-2797-49dc-b4f9-e9452c35b922  <-- UUID
mtdblock0       1M                                                       
mtdblock1       7M                                                       
mmcblk0       7.3G                                                       
`-mmcblk0p1   7.3G /                  btrfs                              1ecd23ea-3018-4a83-9072-d337b0d00c5c
mmcblk0boot0    4M                                                       
mmcblk0boot1    4M                                                       
mmcblk0rpmb     4M                                                       
~~~

Mount drive by adding a section to `/etc/config/fstab`:
~~~bash
# cat /etc/config/fstab
config mount
	option enabled '1'
#	option uuid '[UUID]'  <-- choose uuid OR device
#	option device '/dev/md0'  <-- choose uuid OR device
	option target '/mnt/raid'
~~~

Enable `uuid` or `device` section, not both.

Adjust `/etc/rc.local`:
~~~bash
# RAID fix
echo 1 > /sys/block/[device 0]/device/queue_depth
echo 1 > /sys/block/[device 1]/device/queue_depth
# /fix

# start RAID array
mdadm --assemble --scan

# existing code
exit 0
~~~

# force RAID after OS upgrade
~~~bash
mdadm --assemble --force /dev/md0 /dev/[device 0] /dev/[device 1]
~~~

## Rebuild
https://www.cyber-tec.org/2013/12/28/rebuild-mdadm-raid-array/