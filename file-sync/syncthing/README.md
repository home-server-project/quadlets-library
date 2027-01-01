# Syncthing

[syncthing.container](./syncthing.container) runs `docker.io/syncthing/syncthing:latest`.

Keep device identity and configuration in /var/lib/syncthing/config. Grant the PUID and PGID access to /srv/sync. Select folders below /var/syncthing/data in the application so files persist.

Set a GUI password at http://127.0.0.1:8384. Verify device IDs on both ends before accepting a share. TCP and UDP 22000 carry synchronization traffic. UDP 21027 supports local discovery, which can be limited across bridges. Use explicit peer addresses if discovery fails.

[Upstream documentation](https://docs.syncthing.net/)

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [syncthing](https://github.com/syncthing/syncthing/blob/main/README-Docker.md) | [syncthing.env.example](./examples/syncthing.env.example) → `/etc/syncthing/syncthing.env` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
