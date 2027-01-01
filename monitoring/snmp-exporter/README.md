# SNMP Exporter

SNMP Exporter polls SNMP-capable devices and exposes the results as Prometheus metrics.

Environment file: `/etc/snmp-exporter/snmp.env`.
Additional auth configuration: `/etc/snmp-exporter/snmp-auth.yml`.

The template joins `services.network` as `snmp-exporter` and does not publish port 9116 on the host.

Copy [snmp.env.example](./examples/snmp.env.example) and [snmp-auth.yml](./examples/snmp-auth.yml) to the paths above. Set both local passwords and match the security name and algorithms to the device. Use the monitoring_v3 auth profile in the scrape request.

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [snmp-exporter](https://github.com/prometheus/snmp_exporter) | [snmp.env.example](./examples/snmp.env.example) → `/etc/snmp-exporter/snmp.env` |

| Quadlet | Image tag |
|---|---|
| [snmp-exporter.container](./snmp-exporter.container) | `quay.io/prometheus/snmp-exporter:latest` |

[Shared network](../../shared/network/) · [Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
