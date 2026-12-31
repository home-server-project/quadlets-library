# MKVToolNix

[mkvtoolnix.container](./mkvtoolnix.container) runs `docker.io/jlesage/mkvtoolnix:latest`.

Copy [mkvtoolnix.env.example](./examples/mkvtoolnix.env.example) to /etc/mkvtoolnix/mkvtoolnix.env and set WEB_UI_PASSWORD. Match USER_ID and GROUP_ID to the owner of /var/lib/mkvtoolnix. The interface listens locally at http://127.0.0.1:5802.

The template maps /srv/media to /storage with write access. Narrow the mount to a working directory where possible. Select the input files and tracks in the multiplexer. Choose a new output filename under /storage and verify write permissions before processing a large file.

[Upstream documentation](https://github.com/jlesage/docker-mkvtoolnix)

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
