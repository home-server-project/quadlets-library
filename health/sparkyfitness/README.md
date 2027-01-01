# SparkyFitness

Copy all three containers and the network. Match the database password in db.env and server.env. If you change the database name or user, update the health check too.

Generate independent values for the application database password, API encryption key (64 random hexadecimal characters) and authentication secret. Retain the encryption key with your backups. Keep the frontend URL identical in both application files.

Only the frontend publishes a port. The database health check reports readiness. Service ordering alone does not guarantee the database has finished initializing.

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [sparkyfitness-db](https://github.com/docker-library/docs/blob/master/postgres/README.md) | [db.env.example](./examples/db.env.example) → `/etc/sparkyfitness/db.env` |
| [sparkyfitness-frontend](https://github.com/CodeWithCJ/SparkyFitness/blob/main/docker/docker-compose.prod.yml) | [frontend.env.example](./examples/frontend.env.example) → `/etc/sparkyfitness/frontend.env` |
| [sparkyfitness-server](https://github.com/CodeWithCJ/SparkyFitness/blob/main/docker/docker-compose.prod.yml) | [server.env.example](./examples/server.env.example) → `/etc/sparkyfitness/server.env` |

| Quadlet | Image tag |
|---|---|
| [sparkyfitness-db.container](./sparkyfitness-db.container) | `docker.io/library/postgres:16-alpine` |
| [sparkyfitness-frontend.container](./sparkyfitness-frontend.container) | `ghcr.io/codewithcj/sparkyfitness-frontend:latest` |
| [sparkyfitness-server.container](./sparkyfitness-server.container) | `ghcr.io/codewithcj/sparkyfitness-server:latest` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
