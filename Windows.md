🚨 This page moved to https://docs.safing.io/portmaster/install/windows

# Installation

## Usage Dependencies

- Windows 10 (any version)
- Windows 8 (any version)
- Windows 7 (with update KB3033929) or up
  - [KB3033929](https://docs.microsoft.com/en-us/security-updates/SecurityAdvisories/2015/3033929) (a 2015 security update) is required for correctly verifying the driver signature

## Windows Installer

The Portmaster works on Windows 7, 8 and 10 (64bit only) and can be easily installed using our installer:
 - [portmaster-installer.exe](https://updates.safing.io/latest/windows_amd64/packages/portmaster-installer.exe)

Just run the executable with administrative privileges and it will take care of installing the Portmaster.

## Network Ports

The Portmaster uses the following ports:
- ` 53 (UDP)` DNS server (local only)
- `817 (TCP)` Portmaster API for integration with UI elements and other helpers (local only)

Learn more about [why we chose these ports](https://docs.safing.io/docs/portmaster/os-integration.html).

## Known Issues

**Notifications are not working on Windows 7 and 8**

Microsoft added a notification service that supports actions with Windows 10 so Portmaster's notifications won't work on Windows 7 or 8. We are looking for alternatives and solutions and will push them as we found them.
In the meantime we recommend not to use the "ask" action as a default when running on Windows 7 or 8.

**Portmaster Core does not start at boot**

The Portmaster Core system service is set to automatically start at boot. If this does not happen for some reason, you can check its status in the "Services" Desktop App. There, search for the Service "Portmaster Core" and inspect and start it as needed.