# VictoriaMetrics

This template runs single-node VictoriaMetrics as a Prometheus-compatible metrics store.

Persistent state: `/var/lib/victoriametrics`.

The unit enables environment flags with the VM_ prefix. Preserve the case of each suffix. Match the storage path to the mounted directory and update Prometheus if changing the port.

The template joins `services.network` as `victoriametrics`.

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [victoriametrics](https://docs.victoriametrics.com/victoriametrics/single-server-victoriametrics/#environment-variables) | [victoriametrics.env.example](./examples/victoriametrics.env.example) → `/etc/victoriametrics/victoriametrics.env` |

| Quadlet | Image tag |
|---|---|
| [victoriametrics.container](./victoriametrics.container) | `docker.io/victoriametrics/victoria-metrics:latest` |

[Shared network](../../shared/network/) · [Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
