# Alertmanager

Alertmanager receives alerts from Prometheus and routes notifications.

Configuration: `/etc/alertmanager/alertmanager.yml`.
The default receiver sends no notifications. Configure a receiver before relying on alerts.
Persistent state: `/var/lib/alertmanager`.

The template joins `services.network` as `alertmanager`.
