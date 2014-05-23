I attached four 4TB SATA drives to achieve 16TB of storage, cut in half to be redundant (RAID1) realizing 8TB redundant. (Using WD Red NAS drives)

[UUID](UUID)

***

Type at your command line:

```
cat /proc/partitions
```

Leave this on your screen as a reference, so that after you attach the big drives, you can type it again and see what has changed.

***

Set up a StarTech 4 drive holder and plug in the power supply, turn the fans up to max, attach the USB 3.0 cable that came with it to the StarTech only. Do not connect the other end of the USB 3.0.

USB 3.0 cables are special and the connectors are blue, at least on the StarTech and the pogoplug.

With no drives in the slots, make sure the power button is off for each of the drive slots. There is a power button for each drive separately, surrounded by a blue LED circle when the power button is on, and a red LED circle that flashes with hard drive activity.

**Do not do this standing on carpet or other static producing surface.**

Using anti-static and anti-banging precautions, carefully unpack and insert your drives into the 4 slots. You should be able to gently press down on the top of the drive to seat them. There may be nearly no feeling of the drive going further down. They basically seat by gravity but may need a slight push. Label the top of each drive for the slot number and StarTech box number it is in.

Waiting about 10 seconds between each button press, turn each of the power buttons for each drive on. 

Now plug the free end of the USB 3.0 cable into your host machine (if pogoplug, use the BACK USB port).

Within a matter of seconds you should be able to see the new partions using

```
cat /proc/partitions
```

Assuming yours looks like mine:

```
major minor  #blocks  name

  31        0       2048 mtdblock0
  31        1       3072 mtdblock1
  31        2       3072 mtdblock2
  31        3       8192 mtdblock3
  31        4     114688 mtdblock4
  31        5         64 mtdblock5
   8        0    3913728 sda
   8        1    3913587 sda1
   8       16 2930266584 sdb
   8       32 2930266584 sdc
   8       48 2930266584 sdd
   8       64 2930266584 sde
```

Assemble the first (md0) RAID1 Linux software array:

```
[root@alarm ~]# mdadm --create --verbose /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc
mdadm: Note: this array has metadata at the start and
    may not be suitable as a boot device.  If you plan to
    store '/boot' on this device please ensure that
    your boot-loader understands md/v1.x metadata, or use
    --metadata=0.90
mdadm: size set to 2930135360K
Continue creating array? y
mdadm: Defaulting to version 1.2 metadata
mdadm: array /dev/md0 started.
[root@alarm ~]# 
```

Next we need to use parted to partion. DO NOT TRY TO USE fdisk on a 4TB partition.

```
[root@alarm ~]# parted /dev/md0
GNU Parted 3.1
Using /dev/md0
Welcome to GNU Parted! Type 'help' to view a list of commands.
                                                                       (parted) mklabel gpt
                                                                       (parted) unit TB
                                                                       (parted) mkpart primary 0 4
                                                                       (parted) print
Model: Linux Software RAID Array (md)
Disk /dev/md0: 4.00TB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 

Number  Start   End     Size    File system  Name  Flags
 1      0.00TB  4.00TB  4.00TB

(parted) quit
Information: You may need to update /etc/fstab.

[root@alarm ~]#
```


***
#####Format the new partition ext3

###NOTE: Some of the pasted example code was from counts with older 3TB drives

Decide if you want the default number of inodes or if you will be storing a huge number of tiny files, see the 2nd example:

######Default number of inodes - use if you are storing large files or unsure

dash m 1 is recommended because 1% of a 4TB partition is plenty to reserve for the root user in case the disk fills. You could probably go with 0 since this is not a boot drive. The default 5% is just plain wasteful.

```
time mkfs.ext3 -m 1 /dev/md0
mke2fs 1.42.4 (12-June-2012)
Filesystem label=
OS type: Linux
Block size=4096 (log=2)
Fragment size=4096 (log=2)
Stride=0 blocks, Stripe width=0 blocks
183140352 inodes, 732533840 blocks
36626692 blocks (5.00%) reserved for the super user
First data block=0
Maximum filesystem blocks=0
22356 block groups
32768 blocks per group, 32768 fragments per group
8192 inodes per group
Superblock backups stored on blocks: 
	32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208, 
	4096000, 7962624, 11239424, 20480000, 23887872, 71663616, 78675968, 
	102400000, 214990848, 512000000, 550731776, 644972544

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (32768 blocks): done
Writing superblocks and filesystem accounting information: done       


real	39m40.486s
user	1m4.880s
sys	4m35.250s
```

###### If you will be storing tiny files and need more inodes:
```
time mkfs.ext3 -i 4096 -m 1 /dev/md0;time mkfs.ext3 -i 4096 -m 1 /dev/md1
mke2fs 1.42 (29-Nov-2011)
Filesystem label=
OS type: Linux
Block size=4096 (log=2)
Fragment size=4096 (log=2)
Stride=0 blocks, Stripe width=0 blocks
1465090048 inodes, 732533840 blocks
36626692 blocks (5.00%) reserved for the super user
First data block=0
Maximum filesystem blocks=2881486848
44711 block groups
16384 blocks per group, 16384 fragments per group
32768 inodes per group
Superblock backups stored on blocks:
        16384, 49152, 81920, 114688, 147456, 409600, 442368, 802816, 1327104,
        2048000, 3981312, 5619712, 10240000, 11943936, 35831808, 39337984,
        51200000, 107495424, 256000000, 275365888, 322486272

 ... still formatting ...

```
Create the directory you want to use as the mount point:

```
mkdir /mnt/raid1-a
```

Mount the array:

```
mount -t ext3 /dev/md0 /mnt/raid1-a
```

While you can include the mount settings in /etc/fstab:

```
vi /etc/fstab
```

Add a lines such as:

```
/dev/md0	/mnt/raid1-a	ext3	noatime	0	0
/dev/md1	/mnt/raid1-b	ext3	noatime	0	0
```

*The option noatime avoids using resources to store the last accessed time for each file*


Sometimes the array doesn't get assembled in time for /etc/fstab to mount it. So you should also have a /home/raid.CLUE file containing the mdadm assemble and mount commands to manually mount.

***


Repeat the process of array creation, partitioning, and formatting for the 2nd array, /dev/md1:

```
mdadm --create --verbose /dev/md1 --level=1 --raid-devices=2 /dev/sdd /dev/sde

parted /dev/md1


```
http://manpages.ubuntu.com/manpages/hardy/man8/dumpe2fs.8.html

http://www.ducea.com/2009/03/08/mdadm-cheat-sheet/