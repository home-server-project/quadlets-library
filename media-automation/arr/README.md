# Prowlarr, Sonarr and Radarr

Copy arr.network and the containers you need. Each app has a separate file under /etc/arr. Keep PUID and PGID aligned with shared storage and choose a time zone in each file. Open the local web interfaces on ports 9696, 8989 and 7878 respectively. Configure authentication before allowing remote access. Use service names on the network, for example `http://sonarr:8989`, `http://radarr:7878` and `http://prowlarr:9696`. Enter API keys in the application settings.

## Shared storage

Use a dedicated directory for /srv/data. The shared SELinux label applies recursively. Match the user and group IDs across all writers. Set download paths below /data/torrents and library roots below /data/media/tv and /data/media/movies. Keep these directories on one filesystem for hardlinks. Compare both the device and inode numbers with `stat -c '%d:%i' FILE` to confirm a hardlink.

## Optional download client

For the [qBittorrent template](../../downloads/qbittorrent/), make these changes to local copies only.

1. Replace the downloads mount with `Volume=/srv/data:/data:z` and update RequiresMountsFor to match. Update the client save paths before importing anything.
2. Add `Network=arr.network` to [Gluetun](../../network-access/gluetun/) and keep qBittorrent on `Network=container:gluetun`. Configure Gluetun to allow inbound TCP 8080 on its default interface if required. Restrict network membership to trusted containers.
3. Start Gluetun before qBittorrent. From Sonarr and Radarr use host `gluetun` and port 8080 with the client's credentials. The host loopback binding is for local administration. Verify VPN routing before use.

See the LinuxServer image guides for [Prowlarr](https://docs.linuxserver.io/images/docker-prowlarr/), [Sonarr](https://docs.linuxserver.io/images/docker-sonarr/) and [Radarr](https://docs.linuxserver.io/images/docker-radarr/).

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [prowlarr](https://docs.linuxserver.io/images/docker-prowlarr/) | [prowlarr.env.example](./examples/prowlarr.env.example) → `/etc/arr/prowlarr.env` |
| [radarr](https://docs.linuxserver.io/images/docker-radarr/) | [radarr.env.example](./examples/radarr.env.example) → `/etc/arr/radarr.env` |
| [sonarr](https://docs.linuxserver.io/images/docker-sonarr/) | [sonarr.env.example](./examples/sonarr.env.example) → `/etc/arr/sonarr.env` |

| Quadlet | Image tag |
|---|---|
| [prowlarr.container](./prowlarr.container) | `lscr.io/linuxserver/prowlarr:latest` |
| [radarr.container](./radarr.container) | `lscr.io/linuxserver/radarr:latest` |
| [sonarr.container](./sonarr.container) | `lscr.io/linuxserver/sonarr:latest` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
