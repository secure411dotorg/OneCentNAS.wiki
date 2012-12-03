From cat /etc/mdadm.conf:

```
# When used in --follow (aka --monitor) mode, mdadm needs a
# mail address and/or a program.  To start mdadm's monitor mode, add
# "mdadm" to your DAEMONS array in /etc/rc.conf
#
# If the lines are not found, mdadm will exit quietly
#MAILADDR root@mydomain.tld
#PROGRAM /usr/sbin/handle-mdadm-events
```


pacman -S hddtemp

http://www.cyberciti.biz/tips/howto-monitor-hard-drive-temperature.html

pacman -S smartmontools

https://wiki.archlinux.org/index.php/S.M.A.R.T.

http://www.cyberciti.biz/tips/monitoring-hard-disk-health-with-smartd-under-linux-or-unix-operating-systems.html

Have not found the package for lm-sensors yet but one of the comments mentions the watch command which may be useful in other monitoring:

http://www.cyberciti.biz/faq/howto-linux-get-sensors-information/