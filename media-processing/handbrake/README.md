# HandBrake

[handbrake.container](./handbrake.container) runs `docker.io/jlesage/handbrake:latest`.

Copy [handbrake.env.example](./examples/handbrake.env.example) to /etc/handbrake/handbrake.env and set WEB_UI_PASSWORD. Match USER_ID and GROUP_ID to the owner of /var/lib/handbrake. The interface listens locally at http://127.0.0.1:5803.

The template maps /srv/media to /storage with write access. Narrow the mount to a working directory where possible. Select a writable output folder separate from the source. For hardware encoding, map only the required device, grant access to its group and confirm that the encoder appears in the application.

[Upstream documentation](https://github.com/jlesage/docker-handbrake)

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
