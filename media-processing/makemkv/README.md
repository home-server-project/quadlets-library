# MakeMKV

[makemkv.container](./makemkv.container) runs `docker.io/jlesage/makemkv:v26.09.1`.

Copy [makemkv.env.example](./examples/makemkv.env.example) to /etc/makemkv/makemkv.env and set WEB_UI_PASSWORD. Match USER_ID and GROUP_ID to the owner of /var/lib/makemkv. The interface listens locally at http://127.0.0.1:5801.

The template maps /srv/media to /storage with write access. Narrow the mount to a working directory where possible. For a physical disc, identify the matching optical drive and generic SCSI node. Adjust both commented AddDevice lines and check permissions. Leave both disabled for file-based input.

[Upstream documentation](https://github.com/jlesage/docker-makemkv)

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
