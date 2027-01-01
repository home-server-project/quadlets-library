# Paperless-ngx

Install all five containers and both networks. Keep the JavaScript restriction and local file allowlist in gotenberg.env when replacing the old command flags. The optional Valkey tuning belongs in valkey.env. The web application connects to the backend and the internal processing network. Only the web application publishes a port.

1. Match POSTGRES_PASSWORD and PAPERLESS_DBPASS. Generate a separate persistent PAPERLESS_SECRET_KEY. Set PAPERLESS_URL to the exact browser origin. Adjust the user and group IDs for writable document directories.
2. Use a dedicated PostgreSQL 18 directory mounted at /var/lib/postgresql. Migrate an existing database before changing its major version or storage layout.
3. Start the database, broker, Tika and Gotenberg. Check readiness before starting the web application. After migrations, run `podman exec -it paperless-web createsuperuser` if an administrator is needed.
4. Import a sample copy through consume. Successful imports can remove source files. Subfolders create tags, which do not control access. Configure document permissions separately. Enable polling for mounts without reliable filesystem events.

For multilingual OCR, use space-separated extra language packs in PAPERLESS_OCR_LANGUAGES and a plus-separated selection such as `eng+tur+ces` in PAPERLESS_OCR_LANGUAGE. Keep the database, media, data and settings together in your backup plan.

See the [upstream service layout](https://github.com/paperless-ngx/paperless-ngx/blob/v3.6.3/docker/compose/docker-compose.postgres-tika.yml) and [configuration reference](https://docs.paperless-ngx.com/configuration/).

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [paperless-broker](https://github.com/valkey-io/valkey-container/blob/mainline/9.0/alpine/docker-entrypoint.sh) | [valkey.env.example](./examples/valkey.env.example) → `/etc/paperless/valkey.env` |
| [paperless-db](https://github.com/docker-library/docs/blob/master/postgres/README.md) | [postgres.env.example](./examples/postgres.env.example) → `/etc/paperless/postgres.env` |
| [paperless-gotenberg](https://gotenberg.dev/docs/configuration) | [gotenberg.env.example](./examples/gotenberg.env.example) → `/etc/paperless/gotenberg.env` |
| [paperless-tika](https://github.com/apache/tika-docker) | Use the image defaults. The endpoint belongs in paperless.env. |
| [paperless-web](https://docs.paperless-ngx.com/configuration/) | [paperless.env.example](./examples/paperless.env.example) → `/etc/paperless/paperless.env` |

| Quadlet | Image tag |
|---|---|
| [paperless-broker.container](./paperless-broker.container) | `docker.io/valkey/valkey:9-alpine` |
| [paperless-db.container](./paperless-db.container) | `docker.io/library/postgres:18` |
| [paperless-gotenberg.container](./paperless-gotenberg.container) | `docker.io/gotenberg/gotenberg:8.38` |
| [paperless-tika.container](./paperless-tika.container) | `docker.io/apache/tika:3.3.1.0` |
| [paperless-web.container](./paperless-web.container) | `ghcr.io/paperless-ngx/paperless-ngx:latest` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
