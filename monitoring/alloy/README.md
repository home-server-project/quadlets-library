# Grafana Alloy

Grafana Alloy collects host logs and forwards them according to `/etc/alloy/config.alloy`.

The template mounts the systemd journal read-only and joins `services.network` as `alloy`.

Copy [config.alloy.example](./examples/config.alloy.example) to /etc/alloy/config.alloy. The sample forwards only Alloy's service journal to [Loki](../loki/). Review entries for sensitive content before broadening the filter. Change the destination if using another collector.

The template disables SELinux container labeling and reads host journal data. Check journal permissions and remove the mount for any journal directory absent on your host. See [journal source settings](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.source.journal/).

| Quadlet | Image tag |
|---|---|
| [alloy.container](./alloy.container) | `docker.io/grafana/alloy:latest` |

[Shared network](../../shared/network/) · [Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
