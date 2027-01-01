# Prometheus

Prometheus scrapes metrics and evaluates alert rules.

Configuration: `/etc/prometheus/prometheus.yml`.
Rules: `/etc/prometheus/rules/`.
Persistent state: `/var/lib/prometheus`.

The template joins `services.network` as `prometheus`.

Copy [prometheus.yml](./examples/prometheus.yml) to the configuration path above and create the rules directory even when empty. The example sends metrics to [VictoriaMetrics](../victoriametrics/) and alerts to [Alertmanager](../alertmanager/). Remove the corresponding sections when running independently. Add only the scrape jobs you need.

## Runtime configuration

| Upstream reference | Native settings |
|---|---|
| [prometheus](https://prometheus.io/docs/prometheus/latest/installation/) | Use prometheus.yml and rule files for targets, recording rules and alerts. |

| Quadlet | Image tag |
|---|---|
| [prometheus.container](./prometheus.container) | `docker.io/prom/prometheus:latest` |

[Shared network](../../shared/network/) · [Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
