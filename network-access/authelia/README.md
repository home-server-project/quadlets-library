# Authelia

Authelia provides authentication for selected self-hosted applications.

Environment file: `/etc/authelia/authelia.env`.
Configuration: `/etc/authelia/config/`.
Secrets: `/etc/authelia/secrets/`.
Persistent state: `/var/lib/authelia`.

The template joins `services.network` as `authelia` and also publishes `127.0.0.1:9091` for local host access.

## First installation

1. Copy [authelia.env.example](./examples/authelia.env.example) to /etc/authelia/authelia.env. Put [configuration.yml.example](./examples/configuration.yml.example) and [users_database.yml.example](./examples/users_database.yml.example) in /etc/authelia/config without the example suffix.
2. Create three independent secret files named reset, session and storage under /etc/authelia/secrets. Generate a fresh value for each with `openssl rand -hex 32`. Restrict access to the service account. Keep the storage key with protected backups.
3. Replace the example domains and disabled account. Generate a hash using `authelia crypto hash generate argon2`, replace the entire password field and enable your account. Protect /var/lib/authelia because the filesystem notifier stores sensitive messages there.
4. Validate the completed configuration with `authelia config validate --config /config/configuration.yml` inside the configured container. Connect a TLS proxy to the authentication portal and configure authorization checks on each protected route. Prevent clients from bypassing the proxy. Test anonymous denial and authenticated access.

The sample permits one-factor access to one named application and denies other domains. See [Authelia configuration](https://www.authelia.com/configuration/prologue/introduction/).

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [authelia](https://www.authelia.com/configuration/methods/secrets/) | [authelia.env.example](./examples/authelia.env.example) → `/etc/authelia/authelia.env` |

| Quadlet | Image tag |
|---|---|
| [authelia.container](./authelia.container) | `docker.io/authelia/authelia:latest` |

[Shared network](../../shared/network/) · [Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
