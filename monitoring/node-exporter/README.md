# Node Exporter

Node Exporter exposes host hardware and operating-system metrics.

The template uses host networking, the host PID namespace, and the host root mounted read-only at `/host`. SELinux container labeling is disabled for that host-root mount.

Replace `@@NODE_EXPORTER_LISTEN_ADDRESS@@` before activation. Bind only to an address reachable by the intended Prometheus instance.

## Runtime configuration

| Upstream reference | Native settings |
|---|---|
| [node-exporter](https://github.com/prometheus/node_exporter) | Set the listen address and host paths in the unit flags. |

| Quadlet | Image tag |
|---|---|
| [node-exporter.container](./node-exporter.container) | `quay.io/prometheus/node-exporter:latest` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
