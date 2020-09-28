This guide will try to provide some troubleshooting tips for our fellow Portmaster Alpha users.

First off, **thank you for giving the Portmaster a try** and testing it!
Without early adopters and testers it is hard to make a good product that actually meets our users requirements :1st_place_medal:.

If you encounter any issue, please [file an issue on GitHub](https://github.com/safing/portmaster/issues/new/choose). We promise it's a simple process and doing so will greatly help us mature the Portmaster :hammer:! If you do not feel confident in filing an issue you can also reach out to us on [:speech_balloon: r/safing](https://reddit.com/r/safing) or write an email to :mailbox: support@safing.io . 

If you experience any issues with the Portmaster and some of the tips or steps below work out (or not), it would be great if you could mention that or even [include the output in your issue](https://github.com/safing/portmaster/issues/new/choose) as well.

*This guide is currently work in progress*

**Table of contents**

- [Ensure dependencies are installed](#ensure-dependencies-are-installed)
- [Changing the log level (or adding additional flags)](#changing-the-log-level-or-adding-additional-flags)
- [Getting some logs](#getting-some-logs)
- [Check if the Portmaster is running](#check-if-the-portmaster-is-running)
- [Stopping the Portmaster](#stopping-the-portmaster)
- [Debugging network issues](#debugging-network-issues)
- [No network connectivity after the Portmaster stops](#no-network-connectivity-after-the-portmaster-stops)

## Ensure dependencies are installed

The Portmaster has a few runtime dependencies to other projects or libraries that it needs to correctly protect your system.
Please make sure all of those dependencies are installed. [See Linux Dependencies](https://github.com/safing/portmaster/wiki/Linux#%EF%B8%8F-dependencies) for more information.

## Changing the log level (or adding additional flags)

When debugging or troubleshooting issues it is always a good idea to increase the debug output by adjusting the log level. To do that, edit or create the file `/etc/default/portmaster` and place the following content there:

```bash
# LOGLEVEL can be set to either trace, debug, info, warn or error.
# Make sure to use a valid setting here (or delete the whole line).
# Using an invalid or empty value will cause the portmaster service
# to refuse starting.
#
LOGLEVEL=debug

# If you want to add additional flags to the Portmaster,
# add the flags to the following variable
#
# For example, to enable the experimental nfqueue backend
# use:
#
#     PORTMASTER_ARGS="--experimental-nfqueue"
#
PORTMASTER_ARGS=""
```

Afterwards you need to restart the portmaster service either by pressing restart in the User-Interface :tv: or by executing `systemctl restart portmaster`. 

## Accessing the Logs

The Portmaster does a lot of logging and tracking down issues is much easier if you attach those files :mag:. Please make sure to **remove any information that you consider private** :feet:  (like Domain names or IP addresses) before sending them over.

Portmaster logs can either be fetched using the system journal or by copying the log files from the installation directory at `/var/lib/portmaster/logs`. In most cases you need to provide the log-files from the `core` folder.

You can also access the logs via the system journal by using `journalctl`:

```
# Get all logs from portmaster
journalctl -u portmaster

# You can also specify a time-range to get logs for:
journalctl -u portmaster --since "10 minutes ago"
```

## Check if the Portmaster is running

You can check if the Portmaster system service is actually running or if it somehow failed to start and is stuck restarting by executing the following commands:

```bash
systemctl status portmaster
```

This should show something like `active (running) since <start-time>`. Please also check if the start time seems reasonable. If it seems strange try [getting some logs](#accessing-the-logs).

## Stopping the Portmaster

If you encounter any issues you might want to (temporarily) stop the Portmaster. Due to [safing/portmaster-packaging#21](https://github.com/safing/portmaster-packaging/issues/21) and [safing/portmaster#149](https://github.com/safing/portmaster/issues/149) it might currently be a bit harder to actually stop the Portmaster on Linux.

If you run into any issues we recommend to stop Portmaster by executing the following:

```bash
# This will stop the portmaster now
sudo systemctl stop portmaster

# This will disable autostart of the Portmaster after boot:
sudo systemctl disable portmaster
```

## Debugging network issues

Due to the Portmaster being an Application Firewall it needs to deeply integrate with the networking stack of your operating system. That means that "no network connectivity" might be caused at different points during connection handling. The following steps will help you to figure out where the actual issue comes from :thinking:. Please include any output of the below commands in any related issues as it is very valuable in debugging your problem :beetle:!

#### [1. Check if the Portmaster is actually up and running](#check-if-the-portmaster-is-running)

#### 2. Test direct network connectivity

The Portmaster includes a local DNS resolver to provide its monitoring and filtering capabilities. In order to track down the issue, 
connect to an IP address without using any resolver. If this works the problem seems to be within the Portmaster's DNS resolver.

```bash
ping 1.1.1.1

# If curl is available
curl -D- 1.1.1.1

# If wget is available
wget --server-response -O /dev/null 1.1.1.1
```

#### 3. Test DNS resolving

If the above step works the issue most likely resides somewhere at the DNS resolving level. To confirm, please try the following:

```bash
# If dig is available
dig one.one.one.one

# or nslookup
nslookup one.one.one.one
```

##  No network connectivity after the Portmaster stops

In case of an unclean shutdown the Portmaster may sometimes fails to cleanup its iptables ruleset and thus breaks networking. To work around this either use the systemd service unit included in the `.deb` installer or execute the following commands:

```bash
sudo /var/lib/portmaster/portmaster-start recover-iptables
```