🚨 This page moved to https://docs.safing.io/portmaster/install/linux

This page contains installation instructions for Linux based distributions as well as some [Troubleshooting](#troubleshooting) tips and a list of [Known Issues](#known-issues).

# Installation

This section will guide you through the installation process of the Portmaster under Linux.
At this time we only provide an installer for Ubuntu and Debian based (.deb) systems. If you're running
something else please check [Custom Installation](#custom-installation)

## Dependencies

### Usage Dependencies

The following dependencies are required to run the Portmaster:

- libnetfilter_queue
- libappindicator3
- [Network Manager](https://wiki.gnome.org/Projects/NetworkManager) (_optional_)

##### Debian/Ubuntu:

```bash
sudo apt install libnetfilter-queue1 libappindicator3-1
```

###### Ubuntu Notes
Note that it may be required to enable the universe or multiverse repository sources on Ubuntu. See [here](https://help.ubuntu.com/community/Repositories/Ubuntu) for more information.

To enable the multiverse and universe sources on Ubuntu 20.04, execute the following:

```bash
sudo add-apt-repository "dep http://us.archive.ubuntu.com/ubuntu/ focal universe multiverse"
```

##### Fedora:
```bash
sudo yum install libnetfilter_queue
```

##### ArchLinux:
```bash
sudo pacman -S libnetfilter_queue libappindicator-gtk3
```

### Build Dependencies

When building the Portmaster from scratch the following packages are required:

**Debian/Ubuntu:**  `libnetfilter-queue-dev`  
**Arch:**           `libnetfilter_queue`

## Ubuntu

Start by downloading the `.deb` install package from our Update Server:
 - [portmaster-installer.deb](https://updates.safing.io/latest/linux_amd64/packages/portmaster-installer.deb)

Once downloaded, you can either double click and install it using the "Software Center" or use the commandline:

```bash
sudo dpkg -i ~/Downloads/portmaster-installer.deb
```

The above package contains a systemd service unit as well as two .desktop files for the user interface and notifier service.

To start the Portmaster now, and after every boot, execute the following commands:

```bash
# Start the portmaster service daemon
sudo systemctl start portmaster

# Enable portmaster to start automatically
sudo systemctl enable portmaster
```

Finally, you can start the Portmaster user interface using your application launcher (should be in the Applications > System category).

> Note that the "portmaster service" downloads the user interface and notification service so you may need to wait
a bit before starting the user interface.

## Arch Linux

For Arch users we provide a PKGBUILD file in the [portmaster-packaging](https://github.com/safing/portmaster-packaging) repository. It's not yet submitted to AUR as we want to collect some feedback first.

To install the Portmaster using the PKGBUILD, follow these steps:

```bash
# Install build-dependencies, you can remove them later:
sudo pacman -S imagemagick # required to convert the Portmaster logo to different resolutions

# Install runtime dependencies:
sudo pacman -S libnetfilter_queue webkit2gtk

# Clone the repository
git clone https://github.com/safing/portmaster-packaging

# Enter the repo and build/install the package (it's under linux/)
cd portmaster-packaging/linux
makepkg -i

# Start the Portmaster and enable autostart
systemctl daemon-reload
systemctl enable --now portmaster
```

## Custom Installation

Download the latest `portmaster-start` utility from [here](https://updates.safing.io/latest/linux_amd64/start/portmaster-start) and copy it to `/var/lib/portmaster/`.

```bash
wget -O /tmp/portmaster-start https://updates.safing.io/latest/linux_amd64/start/portmaster-start
sudo mv /tmp/portmaster-start /var/lib/portmaster/portmaster-start
sudo chmod a+x /var/lib/portmaster/portmaster-start

# Update and download all portmaster modules
sudo /var/lib/portmaster/portmaster-start --data /var/lib/portmaster update
```

The Portmaster will store all its configuration and binaries at a central place.
In order to start the Portmaster issue the following commands, each in a dedicated terminal:

```bash
# This will launch the actual portmaster service and configure some
# iptables rules to redirect traffic to the service.
sudo /var/lib/portmaster/portmaster-start --data /var/lib/portmaster core
```

> Since the "portmaster service" downloads the latest user-interface and notifier binaries you may
need to wait a bit before continuing with the following commands.

```bash
# Next we can launch the Portmaster user interface. You'll most likely
# interact with the Portmaster through this application.
/var/lib/portmaster/portmaster-start --data /var/lib/portmaster app 
```

```bash
# On supported platforms, you can run the notifier service which will
# send notifications and prompt you for decisions.
/var/lib/portmaster/portmaster-start notifier --data /var/lib/portmaster
```

Congrats! The Portmaster should now be running on your system!

### systemd

In order to get the Portmaster to start automatically after every reboot you need to create a
systemd service unit at `/etc/systemd/system/portmaster.service`.
The following unit file works but excludes most the security relevant settings. For a more restricted version use this [portmaster.service](https://github.com/safing/portmaster-packaging/blob/master/linux/debian/portmaster.service) file.

```plain
[Unit]
Description=Portmaster Privacy App

[Service]
Type=simple
ExecStart=/usr/local/bin/portmaster-control run core --data=/var/lib/portmaster/
ExecStopPost=-/sbin/iptables -F C17
ExecStopPost=-/sbin/iptables -t mangle -F C170
ExecStopPost=-/sbin/iptables -t mangle -F 171

[Install]
WantedBy=multi-user.target
```

Finally, reload the systemd daemon and enable/start the Portmaster:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now portmaster
```

## Network Ports

The Portmaster uses the following ports:
- ` 53 (UDP)` DNS server (local only)
- `817 (TCP)` Portmaster API for integration with UI elements and other helpers (local only)

Learn more about [why we chose these ports](https://docs.safing.io/docs/portmaster/os-integration.html).

# Troubleshooting

**How to change the loglevel (or add additional flags)?**

Assuming you're using the `portmaster.service` file form our [portmaster-packaging](https://github.com/safing/portmaster-packaging) repository (which is the case if you used the Debian or Arch installer), create or edit the file `/etc/default/portmaster`.

```bash
# LOGLEVEL can be set to either trace, debug, info, warn or error.
# Make sure to use a valid setting here (or delete the whole line).
# Using an invalid or empty value will cause the portmaster service
# to refuse starting.
#
LOGLEVEL=debug

# If you want to add additional flags to the Portmaster,
# add the to the following variable
#
# For example, to enable the experimental nfqueue backend
# use:
#
#     PORTMASTER_ARGS="--experimental-nfqueue"
#
PORTMASTER_ARGS=""
```

**How to know if it's running?**

If the Portmaster is running as a systemd service the easiest way to find out if it's running
or not is using

```bash
systemctl status portmaster
```

**Where to find Portmaster data and logs?**

Both the .deb installer and the [Custom Installation](#custom-installation) instructions install Portmaster related data to `/var/lib/portmaster`. Logs can be found under `/var/lib/portmaster/logs`. If the Portmaster is running as a systemd service the logs can also be viewed using:

```bash
journalctl -u portmaster
```

# Known Issues

> There are a lot of issues as we are in pre-alpha but this section tries to outline the most important ones

As of now, the Portmaster has mainly been tested on Ubuntu and ArchLinux but should basically work on any Linux distribution.

**Notifications and prompts are not working reliably**

We have experienced some problems with Portmaster's notifications in Gnome and recommend to not use the `ask` action as a default in that case. The problem will likely occur with other desktop environments / notification daemons as well.

**No network connectivity after the Portmaster stops**

In case of an unclean shutdown the Portmaster sometimes fails to cleanup its iptables ruleset and thus breaks networking. To work around that either use the systemd service unit included in the `.deb` installer or execute the following commands:

```bash
sudo /var/lib/portmaster/portmaster-start recover-iptables
```