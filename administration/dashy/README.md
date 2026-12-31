# Dashy

[dashy.container](./dashy.container) runs `docker.io/lissy93/dashy:latest`.

Create /var/lib/dashy and grant the configured PUID and PGID write access. Place your dashboard configuration in /var/lib/dashy/conf.yml. Keep private links and integration credentials out of the template.

Open http://127.0.0.1:8085 and verify that changes survive a restart. Use an authenticated proxy for remote access.

[Upstream documentation](https://dashy.to/docs/)

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
