# VictoriaMetrics

This template runs single-node VictoriaMetrics as a Prometheus-compatible metrics store.

Persistent state: `/var/lib/victoriametrics`.

The template joins `services.network` as `victoriametrics`.

| Quadlet | Image tag |
|---|---|
| [victoriametrics.container](./victoriametrics.container) | `docker.io/victoriametrics/victoria-metrics:latest` |

[Shared network](../../shared/network/) · [Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
