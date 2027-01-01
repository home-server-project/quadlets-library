# Jellyfin

[jellyfin.container](./jellyfin.container) runs `docker.io/jellyfin/jellyfin:latest`.

Prepare /var/lib/jellyfin/config and /var/lib/jellyfin/cache. The server reads /srv/media through the read-only /media mount. Select paths under /media when adding libraries.

Set TZ in jellyfin.env. For discovery through a proxy, the optional published URL must be reachable from clients.

TCP 8096 listens on all interfaces. Limit access before completing the first-run wizard. Enable UDP 7359 for client discovery or UDP 1900 for DLNA only when needed. Multicast discovery may require additional network configuration.

For optional transcoding, check the render device and group on the host, adapt the commented directives and enable the corresponding accelerator in playback settings. Verify with a transcode.

[Upstream documentation](https://jellyfin.org/docs/general/installation/container/)

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [jellyfin](https://jellyfin.org/docs/general/installation/container/) | [jellyfin.env.example](./examples/jellyfin.env.example) → `/etc/jellyfin/jellyfin.env` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
