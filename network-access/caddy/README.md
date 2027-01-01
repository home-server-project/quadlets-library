# Caddy with Cloudflare DNS support

This is an optional Caddy template using `ghcr.io/home-server-project/caddy-cloudflare:stable`.

It is not required by the library. Administrators can use their own Caddy image or another reverse proxy.

Environment file: `/etc/caddy/caddy.env`.
Caddyfile: `/etc/caddy/Caddyfile`.
Persistent data: `/var/lib/caddy/data` and `/var/lib/caddy/config`.

Replace `@@CADDY_BIND_ADDRESS@@` before activation. The supplied example keeps HTTPS on port 8443 to make the bind choice explicit.

Copy [caddy.env.example](./examples/caddy.env.example) and [Caddyfile.example](./examples/Caddyfile.example) to the paths above. The sample routes to [Uptime Kuma](../../monitoring/uptime-kuma/) over the shared bridge. Choose a name that resolves to the host, use HTTPS on port 8443 and trust the local CA only on intended clients. The HTTP redirect port is not published.

For optional Cloudflare DNS validation, supply a zone-scoped token locally and replace `tls internal` with the following block for a domain you control.

```caddyfile
tls {
    dns cloudflare {env.CLOUDFLARE_API_TOKEN}
}
```

Use [networking guidance](../../NETWORKING.md) when proxying a service that publishes only to host loopback.

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [caddy](https://github.com/caddy-dns/cloudflare) | [caddy.env.example](./examples/caddy.env.example) → `/etc/caddy/caddy.env` |

| Quadlet | Image tag |
|---|---|
| [caddy.container](./caddy.container) | `ghcr.io/home-server-project/caddy-cloudflare:stable` |

[Shared network](../../shared/network/) · [Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
