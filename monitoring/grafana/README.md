# Grafana

Grafana provides dashboards and query access to observability data.

Environment file: `/etc/grafana/grafana.env`.
Persistent state: `/var/lib/grafana`.

The template joins `services.network` as `grafana` and publishes no host port.

Check ownership of the persistent data directory for the Grafana container user before activation.

Copy [grafana.env.example](./examples/grafana.env.example) to /etc/grafana/grafana.env. Set a unique initial password before starting. For a proxy, set the external root URL and use `http://grafana:3000` on the shared bridge. Add only the data sources you run, such as `http://prometheus:9090` or `http://loki:3100`.

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [grafana](https://grafana.com/docs/grafana/latest/setup-grafana/configure-docker/) | [grafana.env.example](./examples/grafana.env.example) → `/etc/grafana/grafana.env` |

| Quadlet | Image tag |
|---|---|
| [grafana.container](./grafana.container) | `docker.io/grafana/grafana:latest` |

[Shared network](../../shared/network/) · [Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
