# Blackbox Exporter

Blackbox Exporter performs active HTTP, TCP, ICMP, and DNS probes for Prometheus.

Configuration: `/etc/blackbox-exporter/blackbox.yml`.

The template joins `services.network` as `blackbox-exporter` and does not publish port 9115 on the host.

| Quadlet | Image tag |
|---|---|
| [blackbox-exporter.container](./blackbox-exporter.container) | `quay.io/prometheus/blackbox-exporter:latest` |

[Shared network](../../shared/network/) · [Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
