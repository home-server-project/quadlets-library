# Loki

Loki stores logs and exposes them to Grafana.

Configuration: `/etc/loki/loki.yml`.
Persistent state: `/var/lib/loki`.

The template joins `services.network` as `loki`.

For a new single-node installation, copy [loki.yml.example](./examples/loki.yml.example) to /etc/loki/loki.yml. Grant the container user write access to /var/lib/loki. Preserve existing schema history on upgrades.

The example reads LOKI_HTTP_PORT and LOKI_STORAGE_PATH with environment expansion enabled. Keep the storage path aligned with the volume target. Review literal dollar signs in existing YAML before enabling expansion.

The example provides no authentication or automatic retention. Keep port 3100 private, review which containers can reach it and set a retention policy appropriate for the available disk space. See [Loki configuration](https://grafana.com/docs/loki/latest/configure/examples/configuration-examples/).

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [loki](https://grafana.com/docs/loki/latest/configure/) | [loki.env.example](./examples/loki.env.example) → `/etc/loki/loki.env` |

| Quadlet | Image tag |
|---|---|
| [loki.container](./loki.container) | `docker.io/grafana/loki:latest` |

[Shared network](../../shared/network/) · [Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
