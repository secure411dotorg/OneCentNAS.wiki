***
Change the root user password
---

passwd

***
Install an ssh public key for login and test that it works
---

pwd will tell you what directory you are in

```
[root@alarm ~]# pwd
/root
[root@alarm ~]# mkdir .ssh
[root@alarm ~]# cd .ssh
[root@alarm .ssh]# vi authorized_keys
```

Paste your public key into the authorized_keys file. It must be all on one line.

***
Deny password login
---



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