# Uptime Kuma

[uptime-kuma.container](./uptime-kuma.container) runs `docker.io/louislam/uptime-kuma:2`. Store the live database on local disk at /var/lib/uptime-kuma, mounted as /app/data. The template adds CAP_NET_RAW for probes.

## Access on TCP 3001

Choose one mode in the local copy.

- **Shared bridge (default).** Copy [services.network](../../shared/network/services.network). A proxy on the same bridge can reach `http://uptime-kuma:3001`. See the [Caddy example](../../network-access/caddy/examples/Caddyfile.example). There is no published host port.
- **Host loopback.** Keep the bridge and add `PublishPort=127.0.0.1:3001:3001/tcp` under `[Container]`. A local browser or host proxy can then use `http://127.0.0.1:3001`.
- **Host networking.** Replace `Network=services.network` with `Network=host` and remove NetworkAlias. Omit PublishPort. Check that TCP 3001 is free and restrict incoming connections before startup. The service can listen directly on host interfaces.

Complete administrator setup before making the dashboard accessible to others. Preserve WebSocket upgrades through the proxy. Set TZ in uptime-kuma.env. If you change UPTIME_KUMA_PORT, adjust proxy and port mappings as well. Leave the external database settings commented for the local database.

[Upstream installation](https://github.com/louislam/uptime-kuma#installation)

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [uptime-kuma](https://github.com/louislam/uptime-kuma/wiki/Environment-Variables) | [uptime-kuma.env.example](./examples/uptime-kuma.env.example) → `/etc/uptime-kuma/uptime-kuma.env` |

[Shared network](../../shared/network/) · [Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
