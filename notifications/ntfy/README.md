# ntfy

Copy examples/server.yml.example to /etc/ntfy/server.yml before starting. Set NTFY_BASE_URL in ntfy.env to the exact URL used by clients. Provide writable cache and state directories. The HTTP listener is published on loopback for a local TLS proxy.

Create a user with `podman exec -it ntfy ntfy user add operator`. Grant access to one topic with `podman exec ntfy ntfy access operator alerts rw`. Use separate accounts with narrower grants for automated publishers and subscribers. Verify that anonymous requests are denied.

The optional upstream sends wake-up requests to an external service for iOS. Review the [ntfy configuration guide](https://docs.ntfy.sh/config/) before enabling it.

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [ntfy](https://docs.ntfy.sh/config/) | [ntfy.env.example](./examples/ntfy.env.example) → `/etc/ntfy/ntfy.env` |

| Quadlet | Image tag |
|---|---|
| [ntfy.container](./ntfy.container) | `docker.io/binwiederhier/ntfy:latest` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
