# Prometheus

Prometheus scrapes metrics and evaluates alert rules.

Configuration: `/etc/prometheus/prometheus.yml`.
Rules: `/etc/prometheus/rules/`.
Persistent state: `/var/lib/prometheus`.

The template joins `services.network` as `prometheus`.

Copy [prometheus.yml](./examples/prometheus.yml) to the configuration path above and create the rules directory even when empty. The example sends metrics to [VictoriaMetrics](../victoriametrics/) and alerts to [Alertmanager](../alertmanager/). Remove the corresponding sections when running independently. Add only the scrape jobs you need.
