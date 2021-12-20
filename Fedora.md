## Guide for Fedora 31+

#### How to remove Gnome Software?

```sh
$ systemctl status packagekit
$ systemctl stop packagekit
$ systemctl mask packagekit
$ yum remove PackageKit*
$ mv /usr/libexec/tracker-miner-fs-3 /usr/libexec/tracker-miner-fs-3-disable
```

#### How to remove Evolution processes (Mail, Calendar, etc)?

```sh
$ echo "Hidden=true" >> /etc/xdg/autostart/org.gnome.Evolution-alarm-notify.desktop
$ mv /usr/lib64/evolution-data-server/ /usr/lib64/evolution-data-server-disable
```

Edit `/etc/dnf/dnf.conf` to prevent the system from updating and restoring `Evolution`

```sh
$ nano /etc/dnf/dnf.conf
```

Open file and add next line

```sh
....
exclude=evolution*
...
```

Save changes

#### Disable unnecessary processes from startup

```sh
# If you don't need Remote Access
$ echo "Hidden=true" >> /etc/xdg/autostart/org.gnome.SettingsDaemon.Sharing.desktop

# If you do not require the use of SmartCard
$ echo "Hidden=true" >> /etc/xdg/autostart/org.gnome.SettingsDaemon.Smartcard.desktop

# If you do not require the use of SIM / Modem cards
$ echo "Hidden=true" >> /etc/xdg/autostart/org.gnome.SettingsDaemon.Wwan.desktop
```