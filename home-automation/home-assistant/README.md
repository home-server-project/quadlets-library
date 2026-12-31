# Home Assistant Container

Create the configuration directory and adjust TZ. Host networking supports local discovery. Limit access to TCP 8123 before startup and complete onboarding at `http://localhost:8123` from the host.

Enable only the devices and permissions your integrations require. For a USB radio, replace the device path and select /dev/ttyUSB0 inside the application. Bluetooth may require access to the host D-Bus and additional capabilities. The template does not grant privileged access.

This is the [Container installation](https://www.home-assistant.io/installation/linux/). Run any companion services independently.

| Quadlet | Image tag |
|---|---|
| [home-assistant.container](./home-assistant.container) | `ghcr.io/home-assistant/home-assistant:stable` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
