# Gluetun

[gluetun.container](./gluetun.container) runs `docker.io/qmcgaw/gluetun:latest`.

Copy [gluetun.env.example](./examples/gluetun.env.example) to /etc/gluetun/gluetun.env. Set the provider and its WireGuard credentials. Review the MTU and optional resolver settings. Prepare /var/lib/gluetun and verify that /dev/net/tun is available. The gateway requires NET_ADMIN.

Check tunnel connectivity before starting [qBittorrent](../../downloads/qbittorrent/). Port 8080 on loopback belongs to the optional client. Remove that mapping when unused. Keep the control API disabled unless authentication is configured. Other containers sharing this network namespace must publish ports through Gluetun.

[Upstream documentation](https://github.com/qdm12/gluetun-wiki)

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [gluetun](https://github.com/qdm12/gluetun-wiki/blob/latest/setup/options/wireguard.md) | [gluetun.env.example](./examples/gluetun.env.example) → `/etc/gluetun/gluetun.env` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
