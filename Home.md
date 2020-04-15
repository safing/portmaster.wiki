# Portmaster Wiki

The Portmaster enables you to protect your data on your device. You are back in charge of your outgoing connections: you choose what data you share and what data stays private. Read more on docs.safing.io.

## Pre-Alpha Release

Portmaster is under active development and the current release is at a pre-alpha stage. We are glad if you want to try out the Portmaster right away but please expect bugs and rather technical problems. We'll push updates and fixes as we go. A list of known problems can be found at the bottom of this page.


### Installation

TODO: add download links

#### Linux

##### Debian / Ubuntu

##### Custom Installation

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

#### Windows

### Known issues
