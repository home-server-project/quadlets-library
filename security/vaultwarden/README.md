# Vaultwarden

[vaultwarden.container](./vaultwarden.container) runs `docker.io/vaultwarden/server:latest`.

Copy [vaultwarden.env.example](./examples/vaultwarden.env.example) to /etc/vaultwarden/vaultwarden.env. Set DOMAIN to the browser-facing HTTPS origin. Prepare /var/lib/vaultwarden for persistent data and keep protected backups.

Route a trusted TLS proxy to the loopback listener on port 8222. Public registration is disabled. If needed, restrict access to the setup operator before temporarily enabling signup. Disable signup and restart the service before opening access. Leave the admin interface disabled unless configured with a separate strong admin token.

[Upstream documentation](https://github.com/dani-garcia/vaultwarden/wiki)

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [vaultwarden](https://github.com/dani-garcia/vaultwarden/blob/main/.env.template) | [vaultwarden.env.example](./examples/vaultwarden.env.example) → `/etc/vaultwarden/vaultwarden.env` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
