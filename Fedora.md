## Guide for Fedora 31+

#### How to remove Gnome Software?

GNOME Software is a utility for installing the applications and updates on Linux.

```sh
$ systemctl status packagekit
$ systemctl stop packagekit
$ systemctl mask packagekit
$ dnf remove PackageKit*
```

#### How to remove Evolution processes (Mail, Calendar, etc)?

Evolution is a personal information management application that provides integrated mail, calendaring and address book functionality. Check the Privacy Policy sub-page for a general information about user data usage. 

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
$ sed -i 's/X-GNOME-AutoRestart=true/X-GNOME-AutoRestart=false/' /etc/xdg/autostart/org.gnome.SettingsDaemon.Sharing.desktop

# If you do not require the use of SmartCard
$ echo "Hidden=true" >> /etc/xdg/autostart/org.gnome.SettingsDaemon.Smartcard.desktop
$ sed -i 's/X-GNOME-AutoRestart=true/X-GNOME-AutoRestart=false/' /etc/xdg/autostart/org.gnome.SettingsDaemon.Smartcard.desktop

# If you do not require the use of SIM / Modem cards
$ echo "Hidden=true" >> /etc/xdg/autostart/org.gnome.SettingsDaemon.Wwan.desktop
$ sed -i 's/X-GNOME-AutoRestart=true/X-GNOME-AutoRestart=false/' /etc/xdg/autostart/org.gnome.SettingsDaemon.Wwan.desktop

# If you do not require Wacom Tablets
$ echo "Hidden=true" >> /etc/xdg/autostart/org.gnome.SettingsDaemon.Wacom.desktop
$ sed -i 's/X-GNOME-AutoRestart=true/X-GNOME-AutoRestart=false/' /etc/xdg/autostart/org.gnome.SettingsDaemon.Wacom.desktop

```

#### How to disable unnecessary Gnome-Tracker processes?

Tracker is a filesystem indexer, metadata storage system and search tool. Tracker provides searching and indexing functionality for the GNOME desktop environment and beyond.

```sh
$ mv /usr/libexec/tracker-miner-fs-3 /usr/libexec/tracker-miner-fs-3-disable

$ echo "Hidden=true" >> /etc/xdg/autostart/tracker-extract.desktop
$ echo "Hidden=true" >> /etc/xdg/autostart/tracker-miner-apps.desktop
$ echo "Hidden=true" >> /etc/xdg/autostart/tracker-miner-fs.desktop
$ echo "Hidden=true" >> /etc/xdg/autostart/tracker-miner-fs-3.desktop
$ echo "Hidden=true" >> /etc/xdg/autostart/tracker-miner-rss-3.desktop
$ echo "Hidden=true" >> /etc/xdg/autostart/tracker-miner-user-guides.desktop
$ echo "Hidden=true" >> /etc/xdg/autostart/tracker-store.desktop

$ dbus-launch --exit-with-session gsettings set org.freedesktop.Tracker.Miner.Files crawling-interval -2
$ dbus-launch --exit-with-session gsettings set org.freedesktop.Tracker.Miner.Files enable-monitors false
$ yes | LANG=C tracker reset --hard
$ sed -i 's/X-GNOME-Autostart-enabled=.*/X-Gnome-Autostart-enabled=false/' /etc/xdg/autostart/tracker-store.desktop
```

#### How to remove Plymouth? 

Plymouth is a free bootsplash for Linux supporting animations using Direct Rendering Manager (DRM) and KMS driver. It gets packed into the initrd. 

Plymouth remove

```sh
$ dnf -y remove plymouth*
```

Open `/etc/default/grub`

```sh
$ nano /etc/default/grub
```

Edit file `/etc/default/grub` with nano and REMOVE "rhgb" from `GRUB_CMDLINE_LINUX="rhgb quiet"`

```sh
GRUB_CMDLINE_LINUX="rhgb quiet"
# to
GRUB_CMDLINE_LINUX="quiet"
```

Grub rebuild

```sh
$  grub2-mkconfig -o /boot/efi/EFI/fedora/grub.cfg
```