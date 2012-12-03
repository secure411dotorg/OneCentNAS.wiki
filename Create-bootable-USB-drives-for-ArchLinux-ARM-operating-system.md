***
How to change the ssh port on the pogoplug under ARCHLinux ARM:
---

The default ssh port 22 is constantly attacked and you may have other reasons to change the port, such as if you have multiple pogoplugs behind a single IP on a firewall where you want to use port forwarding to access the NAS from outside your LAN.

```
vi /etc/ssh/sshd_config
```

Uncomment the #port 22 line and change the port number to what you want

```
/etc/rc.d/sshd restart
```