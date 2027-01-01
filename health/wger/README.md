# wger

Install the network and four containers together. The web process and worker share app.env and db.env. Only the web process reads web.env for startup migrations and static files. The database and Redis use the aliases db and cache. Give the application user (UID and GID 1000 in the upstream example) write access to the static and media directories.

1. Generate independent database and Django secrets. Set the site URL and trusted origin to your HTTPS origin. The example expects one trusted TLS proxy.
2. Generate a fresh JWT pair with the image's `./manage.py generate-jwt-keys` command in a private setup environment. Store both values in app.env before opening access. Never reuse upstream sample keys.
3. Start the database and cache first. Check database readiness, then start the web service. Wait for migrations and static file collection to finish before starting the worker. Create an administrator with `podman exec -it wger-web ./manage.py createsuperuser` and secure any initial accounts.
4. Configure a proxy to serve static and media files. The optional Caddy example assumes host networking. For a containerized proxy, mount both directories read-only at the indicated paths and use a reachable backend. Verify a stylesheet as well as the login page.

The sample serves media to anyone with the URL. Restrict proxy access for private uploads. Only trust forwarded headers from the proxy. This stack runs a worker without a periodic scheduler or PowerSync. See the [upstream deployment](https://github.com/wger-project/docker) for those components.

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [wger-cache](https://github.com/docker-library/docs/blob/master/redis/README.md) | Redis uses its default server settings. Configure cache and broker URLs in app.env. |
| [wger-celery](https://github.com/wger-project/docker/blob/master/docker-compose.yml) | [db.env.example](./examples/db.env.example) → `/etc/wger/db.env`<br>[app.env.example](./examples/app.env.example) → `/etc/wger/app.env` |
| [wger-db](https://github.com/docker-library/docs/blob/master/postgres/README.md) | [db.env.example](./examples/db.env.example) → `/etc/wger/db.env` |
| [wger-web](https://github.com/wger-project/docker/blob/master/config/prod.env) | [web.env.example](./examples/web.env.example) → `/etc/wger/web.env`<br>[db.env.example](./examples/db.env.example) → `/etc/wger/db.env`<br>[app.env.example](./examples/app.env.example) → `/etc/wger/app.env` |

| Quadlet | Image tag |
|---|---|
| [wger-cache.container](./wger-cache.container) | `docker.io/library/redis:7-alpine` |
| [wger-celery.container](./wger-celery.container) | `docker.io/wger/server:latest` |
| [wger-db.container](./wger-db.container) | `docker.io/library/postgres:16-alpine` |
| [wger-web.container](./wger-web.container) | `docker.io/wger/server:latest` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
