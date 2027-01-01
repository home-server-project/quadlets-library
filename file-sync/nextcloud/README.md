# Nextcloud with Apache

Copy the three containers and nextcloud.network. Set a generated database password in postgres.env and adjust trusted domains in app.env. Keep the database and cache on this dedicated network. On first installation start the database and cache first and check database readiness before starting the app. Service ordering alone does not wait for readiness.

Complete setup locally on port 11000 or through a secured proxy. Keep the installer private until an administrator exists. For a proxy running in another network namespace, use a reachable private upstream instead of its own loopback.

## Background jobs

After setup, schedule `podman exec --user www-data nextcloud-app php -f /var/www/html/cron.php` every five minutes as the account managing the container. Select Cron in the administration settings and check the last run time.

Back up the HTML volume and database together. Upgrade one major version at a time. Review the [image settings](https://github.com/nextcloud/docker) and [background job guide](https://docs.nextcloud.com/server/latest/admin_manual/configuration_server/background_jobs_configuration.html).

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [nextcloud-app](https://github.com/nextcloud/docker) | [postgres.env.example](./examples/postgres.env.example) → `/etc/nextcloud/postgres.env`<br>[app.env.example](./examples/app.env.example) → `/etc/nextcloud/app.env` |
| [nextcloud-postgres](https://github.com/docker-library/docs/blob/master/postgres/README.md) | [postgres.env.example](./examples/postgres.env.example) → `/etc/nextcloud/postgres.env` |
| [nextcloud-redis](https://github.com/docker-library/docs/blob/master/redis/README.md) | Use Redis defaults on the private network. For custom settings mount redis.conf and pass its path to redis-server. |

| Quadlet | Image tag |
|---|---|
| [nextcloud-app.container](./nextcloud-app.container) | `docker.io/library/nextcloud:35-apache` |
| [nextcloud-postgres.container](./nextcloud-postgres.container) | `docker.io/library/postgres:16-alpine` |
| [nextcloud-redis.container](./nextcloud-redis.container) | `docker.io/library/redis:7-alpine` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
