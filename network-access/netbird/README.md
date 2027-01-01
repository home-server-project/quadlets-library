# NetBird with embedded identity provider

Install netbird.network and both containers. Copy config.yaml.example and dashboard.env.example into /etc/netbird without the example suffix. Restrict access to the files. Replace vpn.example.com throughout, including the proxy. Keep the issuer, callback URLs and dashboard endpoints consistent.

- Generate authSecret with `openssl rand -base64 32 | tr -d '='`. Generate sessionCookieEncryptionKey and the store encryptionKey separately with `openssl rand -base64 32`, retaining padding. Fill all three empty YAML fields. The dashboard is a public client and its client secret stays empty.
- Replace the documentation CIDR with the exact trusted proxy source seen inside the server. Protect the configuration and SQLite data together. Retain the encryption key across upgrades.
- Serve HTTPS on TCP 443. The optional Caddy example uses the host network namespace. Route gRPC over h2c, preserve WebSocket upgrades and pass API and identity requests to the combined server. A proxy in a separate container needs reachable private upstreams.
- UDP 3478 is published directly on all host interfaces for STUN. Allow it only where intended. An HTTP proxy cannot forward this traffic.
- Restrict dashboard access during setup. Create the initial administrator before wider exposure. Verify sign-in, client enrollment and connectivity from another network.

See the [external proxy guide](https://docs.netbird.io/selfhosted/reverse-proxy) and the [upstream configuration generator](https://github.com/netbirdio/netbird/blob/v0.86.1/infrastructure_files/getting-started.sh).

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [netbird-dashboard](https://github.com/netbirdio/netbird/blob/main/infrastructure_files/getting-started.sh) | [dashboard.env.example](./examples/dashboard.env.example) → `/etc/netbird/dashboard.env` |
| [netbird-server](https://docs.netbird.io/selfhosted/reverse-proxy) | Use config.yaml for the server, keys and identity provider. Only the dashboard reads dashboard.env. |

| Quadlet | Image tag |
|---|---|
| [netbird-dashboard.container](./netbird-dashboard.container) | `docker.io/netbirdio/dashboard:latest` |
| [netbird-server.container](./netbird-server.container) | `docker.io/netbirdio/netbird-server:latest` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
