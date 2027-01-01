# MKVToolNix

[mkvtoolnix.container](./mkvtoolnix.container) runs `docker.io/jlesage/mkvtoolnix:latest`.

Copy [mkvtoolnix.env.example](./examples/mkvtoolnix.env.example) to /etc/mkvtoolnix/mkvtoolnix.env before starting. Match USER_ID and GROUP_ID to the owner of /var/lib/mkvtoolnix. The interface listens locally at https://127.0.0.1:5802.

Keep the loopback binding. After startup run `podman exec -it mkvtoolnix webauth-user add operator` and enter a unique password when prompted. The user database persists under /config. Verify that an anonymous browser requires login. If upgrading, change any HTTP proxy upstream to HTTPS and configure trust for the backend certificate. The web login does not protect direct VNC access.

The template maps /srv/media to /storage with write access. Narrow the mount to a working directory where possible. Select the input files and tracks in the multiplexer. Choose a new output filename under /storage and verify write permissions before processing a large file.

[Upstream documentation](https://github.com/jlesage/docker-mkvtoolnix)

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [mkvtoolnix](https://github.com/jlesage/docker-mkvtoolnix) | [mkvtoolnix.env.example](./examples/mkvtoolnix.env.example) → `/etc/mkvtoolnix/mkvtoolnix.env` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
