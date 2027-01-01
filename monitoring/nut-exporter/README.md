# NUT Exporter

NUT Exporter reads a local Network UPS Tools server and exposes selected UPS metrics to Prometheus.

Configure the NUT endpoint, metric list and optional credentials in nut-exporter.env. The template expects NUT on `127.0.0.1:3493` and disables device-info metrics by default.

Replace `@@NUT_EXPORTER_LISTEN_ADDRESS@@` before activation. Bind only to an address reachable by the intended Prometheus instance.

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [nut-exporter](https://github.com/DRuggeri/nut_exporter/blob/v3.3.0/README.md) | [nut-exporter.env.example](./examples/nut-exporter.env.example) → `/etc/nut-exporter/nut-exporter.env` |

| Quadlet | Image tag |
|---|---|
| [nut-exporter.container](./nut-exporter.container) | `ghcr.io/druggeri/nut_exporter:3.3.0` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
