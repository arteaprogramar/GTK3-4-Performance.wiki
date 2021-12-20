## Welcome to GTK4/GTK3 Desktop Performance

The current wiki is intended to help you optimize processes in your GNULinux distribution. The instructions I present here will help to eliminate unnecessary processes from your operating system.


**Disclaimer**

Be very careful when using the following commands. It is recommended that you have a basic understanding of how some commands work so that you can reverse your actions.


**Requirements**

* Be or have administrative access

```sh
$ su
```


### Fedora 31+

1. How to remove Gnome Software?

```sh
$ systemctl status packagekit
$ systemctl stop packagekit
$ systemctl mask packagekit
$ yum remove PackageKit*
$ mv /usr/libexec/tracker-miner-fs-3 /usr/libexec/tracker-miner-fs-3-disable
```

2. How to remove Evolution processes (Mail, Calendar, etc)?

```sh
$ echo "Hidden=true" >> /etc/xdg/autostart/org.gnome.Evolution-alarm-notify.desktop
$ mv /usr/lib64/evolution-data-server/ /usr/lib64/evolution-data-server-disable
```

Edit `/etc/dnf/dnf.conf` to prevent the system from updating and restoring `Evolution`

```sh
$ nano /etc/dnf/dnf.conf

# Open file and add next line
....
exclude=evolution*
...

# Save changes
```