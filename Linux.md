# Installation

This section will guide you through the installation process of the Portmaster under Linux.
At this time we only provide an installer for Debian based (.deb) systems. If you're running
something else please check [Custom Installation](#custom-installation)

## Debian / Ubuntu

Start by downloading the `.deb` install package from our Update Server:
 - [portmaster-installer.deb](https://updates.safing.io/latest/linux_amd64/packages/portmaster-installer.deb).

Once downloaded, you can either double click it and install it using the "Software Center" or use the commandline:

```bash
sudo dpkg -i ~/Downloads/portmaster-installer.deb
```

## Custom Installation

Portmaster will store all it's configuration and binaries at a central place. Whenever you use the `portmaster-control` utility make sure to point it to the data directory. This can be done by either specifying `--data=/opt/portmaster` or by exporting the `PORTMASTER_DATA` environment variable.

In order to start portmaster, issue the following commands, each in a dedicated terminal:

```bash
# This will launch the actual portmaster service and configure some
# iptables rules to redirect traffic to the service.
sudo ./portmaster-control run core --data /var/lib/portmaster
```

wait

```bash
# Next we can launch the Portmaster user interface. You'll most likely
# interact with the Portmaster through this application.
./portmaster-control run app --data /var/lib/portmaster
```

```bash
# On supported platforms, you can run the notifier service which will
# send notifications and prompt you for decisions.
./portmaster-control run notifier --data /var/lib/portmaster
```

# Known Issues