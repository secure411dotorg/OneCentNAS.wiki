I attached four 3TB SATA drives to achieve 12TB of storage, cut in half to be redundant (RAID1) realizing 6TB redundant.

***

Type at your pogoplug command line:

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

Now plug the free end of the USB 3.0 cable into the BACK of the pogoplug.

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

