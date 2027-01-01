# Alertmanager

Alertmanager receives alerts from Prometheus and routes notifications.

Configuration: `/etc/alertmanager/alertmanager.yml`.
The default receiver sends no notifications. Configure a receiver before relying on alerts.
Persistent state: `/var/lib/alertmanager`.

The template joins `services.network` as `alertmanager`.

Copy [alertmanager.yml](./examples/alertmanager.yml) into /etc/alertmanager. Check incoming alerts at `http://alertmanager:9093` from the shared network.

## Optional Telegram receiver

Use [alertmanager-telegram.yml.example](./examples/alertmanager-telegram.yml.example) instead of the local configuration. Replace the entire quoted chat ID with an unquoted integer. Store the bot token in /etc/alertmanager/secrets/telegram-bot-token, grant read access to the container user and uncomment the matching Volume line. Check the finished file with `amtool check-config` and confirm delivery of a test alert.

## Runtime configuration

| Upstream reference | Native settings |
|---|---|
| [alertmanager](https://prometheus.io/docs/alerting/latest/configuration/) | Use alertmanager.yml for receivers and routing. The optional Telegram token uses a separate mounted file. |

| Quadlet | Image tag |
|---|---|
| [alertmanager.container](./alertmanager.container) | `docker.io/prom/alertmanager:latest` |

[Shared network](../../shared/network/) · [Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
