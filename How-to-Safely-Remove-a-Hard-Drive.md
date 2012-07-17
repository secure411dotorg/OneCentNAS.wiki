*The following example is for RAID array md0 and assumes you are the root user.*

Determine exactly what drive and array to unmount. 
```cat /prod/mdstat```

Now cause the drive activity light to flash and stick a bit of label by its power switch once you identify it:

DO NOT PULL THE DRIVE OUT UNTIL THE PROMPT RETURNS FROM THIS:

```dd count=900000 if=/dev/sde of=/dev/null```

Unmount the software RAID1 device:
```umount /dev/md0```

Stop the array:
```mdadm --stop /dev/md0```

Spin the drive down:
```hdparm -Y /dev/sdX```

The light in front of the drive is a power switch for that drive.

Turn the power for that drive off and wait a few seconds.

Use the eject button next to that drive or smoothly lift it upwards.

