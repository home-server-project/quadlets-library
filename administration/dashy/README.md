# Dashy

[dashy.container](./dashy.container) runs `docker.io/lissy93/dashy:latest`.

Create /var/lib/dashy and grant the image user (1000:1000 by default) write access. Use the Quadlet User directive for an explicit identity. Place your dashboard configuration in /var/lib/dashy/conf.yml. Keep private links and integration credentials out of the template.

Open http://127.0.0.1:8085 and verify that changes survive a restart. Use an authenticated proxy for remote access.

[Upstream documentation](https://dashy.to/docs/)

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [dashy](https://github.com/lissy93/dashy/blob/master/server.js) | [dashy.env.example](./examples/dashy.env.example) → `/etc/dashy/dashy.env` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
