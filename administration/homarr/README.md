# Homarr

Generate a 64-character hexadecimal key with `openssl rand -hex 32` and set SECRET_ENCRYPTION_KEY in /etc/homarr/homarr.env before starting. Keep a protected copy of the key with your /appdata backup. Replacing the key can make stored credentials unreadable.

Complete onboarding at http://127.0.0.1:7575. The dashboard works without a container socket. If enabling container integration, use an API proxy restricted to the operations you need. A read-only socket mount alone cannot enforce read-only API calls.

See [Homarr installation](https://homarr.dev/docs/getting-started/installation/docker/).

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [homarr](https://homarr.dev/docs/advanced/environment-variables/) | [homarr.env.example](./examples/homarr.env.example) → `/etc/homarr/homarr.env` |

| Quadlet | Image tag |
|---|---|
| [homarr.container](./homarr.container) | `ghcr.io/homarr-labs/homarr:latest` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
