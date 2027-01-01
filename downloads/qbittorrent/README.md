# qBittorrent with Gluetun

Set PUID, PGID, TZ and ports in qbittorrent.env. Install [Gluetun](../../network-access/gluetun/) first. Supply the WireGuard settings required by your provider and verify the tunnel before starting downloads. Keep the Gluetun container name and service name unchanged.

The web interface uses Gluetun's loopback port 8080. Set a permanent password on first login. Configure any inbound peer forwarding with your VPN provider. Port 6881 is the application setting only.

After replacing the VPN container, restart qBittorrent to join its new network namespace.

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [qbittorrent](https://docs.linuxserver.io/images/docker-qbittorrent/) | [qbittorrent.env.example](./examples/qbittorrent.env.example) → `/etc/qbittorrent/qbittorrent.env` |

| Quadlet | Image tag |
|---|---|
| [qbittorrent.container](./qbittorrent.container) | `lscr.io/linuxserver/qbittorrent:latest` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
