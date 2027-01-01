# n8n

n8n provides workflow automation.

Environment file: `/etc/n8n/n8n.env`.
Persistent state: `/var/lib/n8n`.

The template joins `services.network` as `n8n`, publishes no host port, drops all Linux capabilities, enables no-new-privileges, and uses a local health check.

Keep the live n8n SQLite database on local storage rather than NFS or another network filesystem.

Copy [n8n.env.example](./examples/n8n.env.example) to the environment path above. Set N8N_ENCRYPTION_KEY with `openssl rand -hex 32` before first start and retain it with your backups. Match the editor and webhook URLs to the public origin and the proxy hop count to your deployment. The internal upstream is `http://n8n:5678`.

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [n8n](https://docs.n8n.io/hosting/configuration/environment-variables/deployment/) | [n8n.env.example](./examples/n8n.env.example) → `/etc/n8n/n8n.env` |

| Quadlet | Image tag |
|---|---|
| [n8n.container](./n8n.container) | `docker.io/n8nio/n8n:latest` |

[Shared network](../../shared/network/) · [Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
