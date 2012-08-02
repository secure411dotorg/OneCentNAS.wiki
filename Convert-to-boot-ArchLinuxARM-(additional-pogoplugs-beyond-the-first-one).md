If you have identical USB sticks, you can stick one into the back of the first pogoplug you created and configured. Then we will use "dd" to make a perfect copy of the existing boot USB for use on additional pogoplugs.

Find out what the device name is for the 2nd USB stick you inserted in the back of the initial pogoplug:

```
cat /proc/partitions
```

You should see /dev/sda (your already existing boot USB stick) and some other /dev/sdx which has an identical number of blocks to /dev/sda

WARNING: you will erase whatever you set in the dd command as of=/dev/whatever. DO NOT GUESS. Do not do this if you feel unsure. Do not use dd if you could lose data you don't want to lose. Do not have anything plugged into any USB slots other than that two USB sticks. 

```
time dd if=/dev/sda of=/dev/sdb
```

if= is the source drive, the "input file"

of= is the destination drive of the copy, the "output file"

Do not use partition numbers in your device names such as /dev/sda1 or /dev/sdb1. 

This is not rocket science but you must be careful and should not have anything on either USB stick that you would be sad to lose.

```
time dd if=/dev/sda of=/dev/sdb
7827456+0 records in
7827456+0 records out
4007657472 bytes (4.0 GB) copied, 1556.69 s, 2.6 MB/s

real	25m56.765s
user	0m15.850s
sys	3m59.760s
```

It took about 26 minutes to make an exact copy of my first ArchLinuxARM pogoplug booting USB stick. These are cheap, $5 Kingstown USB sticks, nothing fancy.

***

Remove the USB stick from the BACK (not the TOP) of the pogoplug, and insert it into the TOP of the new, additional pogoplug you want to convert to ArchLinuxARM.

***

Carry out step (11) from [this page](http://archlinuxarm.org/platforms/armv5/pogoplug-series-4), as follows:

```
Download the U-Boot installer and run it:
cd /tmp
wget http://archlinuxarm.org/os/ppv4/ppv4-install.sh
chmod +x ppv4-install.sh
./ppv4-install.sh
```

Your screen might look similar to this: (Don't paste any of this to your command line!)

```
######################################
##
## Pogoplug Series 4 U-Boot Installer
##
######################################

## PREPARATION 
# Switching to /tmp...
# Ensuring we're ready to proceed...
# Checking board revision...
#############################
## RETRIEVING FILES 
# Downloading U-Boot files..
Connecting to archlinuxarm.org (50.116.36.110:80)
Connecting to us.mirror.archlinuxarm.org (206.217.130.189:80)
# Verifying MD5
# Decompressing

#############################
## FLASHING NAND
# Erasing mtd0 @ 0x100000 for 4 erase blocks (new U-Boot location)
Erase Total 4 Units
Performing Flash Erase of length 131072 at offset 0x160000 done
# Flashing U-Boot..
Writing data to block 8 at offset 0x100000
Writing data to block 9 at offset 0x120000
Writing data to block 10 at offset 0x140000
Writing data to block 11 at offset 0x160000
# Done

#############################
## UPDATING ENVIRONMENT

#############################
## U-Boot install complete!
/tmp # 

```

At this point you should reboot, like this:

```
/sbin/reboot
```

Within a few minutes your pogoplug should be back online but this time as ArchLinuxARM. The login user/pass default would be root/root and port 22. 

Depending on how your router / DHCP server works, the IP address may have changed. I am on Verizon FIOS with an ActionTEC router which has under the Advanced section the ability to set a static IP keyed to the MAC address of the device. You can find the MAC address on the bottom of the pogoplug or on the end of the box it came in. The MAC address won't change regardless if you boot from the original pogoplug OS or the ArchLinuxARM USB stick.

You can ping the IP you think it should come back up on such as ping 192.168.1.13 and watch until it comes up, then ctrl-C to stop the ping and try to ssh to it. Or you can look in the DHCP assignments of your router, or you can obtain a network discovery tool. I use nmap but you may prefer something GUI that is easy to install on your desktop operating system. Be sure you are only scanning your own local private network because you may get in serious trouble scanning other people's networks in an offensive way, even by accident.

Remember if you reconfigured ssh to a different port and changed the root password, this would be whatever you had set in the USB stick that you duplicated to create this additional pogoplug.

Your new prompt should say root@alarm instead of being a hash symbol alone. If you see a prompt just with the hash symbol, and you logged in with the password you set for SSH on the MyPogoPlug website - then you did not manage to boot into ArchLinuxARM from the USB stick. You must use the USB slot on TOP of the pogoplug, not one on the rear, for the bootable USB stick.