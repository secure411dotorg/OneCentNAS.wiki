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
