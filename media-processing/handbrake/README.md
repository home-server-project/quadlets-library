# HandBrake

[handbrake.container](./handbrake.container) runs `docker.io/jlesage/handbrake:latest`.

Copy [handbrake.env.example](./examples/handbrake.env.example) to /etc/handbrake/handbrake.env before starting. Match USER_ID and GROUP_ID to the owner of /var/lib/handbrake. The interface listens locally at https://127.0.0.1:5803.

Keep the loopback binding. After startup run `podman exec -it handbrake webauth-user add operator` and enter a unique password when prompted. The user database persists under /config. Verify that an anonymous browser requires login. If upgrading, change any HTTP proxy upstream to HTTPS and configure trust for the backend certificate. The web login does not protect direct VNC access.

The template maps /srv/media to /storage with write access. Narrow the mount to a working directory where possible. Select a writable output folder separate from the source. For hardware encoding, map only the required device, grant access to its group and confirm that the encoder appears in the application.

[Upstream documentation](https://github.com/jlesage/docker-handbrake)

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [handbrake](https://github.com/jlesage/docker-handbrake) | [handbrake.env.example](./examples/handbrake.env.example) → `/etc/handbrake/handbrake.env` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
