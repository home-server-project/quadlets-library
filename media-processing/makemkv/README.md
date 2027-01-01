# MakeMKV

[makemkv.container](./makemkv.container) runs `docker.io/jlesage/makemkv:v26.09.1`.

Copy [makemkv.env.example](./examples/makemkv.env.example) to /etc/makemkv/makemkv.env before starting. Match USER_ID and GROUP_ID to the owner of /var/lib/makemkv. The interface listens locally at https://127.0.0.1:5801.

Keep the loopback binding. After startup run `podman exec -it makemkv webauth-user add operator` and enter a unique password when prompted. The user database persists under /config. Verify that an anonymous browser requires login. If upgrading, change any HTTP proxy upstream to HTTPS and configure trust for the backend certificate. The web login does not protect direct VNC access.

The template maps /srv/media to /storage with write access. Narrow the mount to a working directory where possible. For a physical disc, identify the matching optical drive and generic SCSI node. Adjust both commented AddDevice lines and check permissions. Leave both disabled for file-based input.

[Upstream documentation](https://github.com/jlesage/docker-makemkv)

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [makemkv](https://github.com/jlesage/docker-makemkv/blob/v26.09.1/README.md) | [makemkv.env.example](./examples/makemkv.env.example) → `/etc/makemkv/makemkv.env` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
