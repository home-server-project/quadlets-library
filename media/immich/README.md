# Immich v3

Copy all four containers and the network together. Use server.env for database and cache connections, postgres.env for initialization, valkey.env for cache flags and machine-learning.env for model caching. Keep worker count low until you have measured memory use. Use the same generated password in postgres.env and server.env. Keep the database on local storage. Adjust the shared memory size and disk type for the database.

The server listens on port 2283 on all interfaces. Set the machine learning URL to `http://immich-machine-learning:3003` in the administration settings if needed. Only the server publishes a port.

These images form a versioned set. Check compatibility and back up both the database and library before upgrades. Never initialize a new database over an existing installation.

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [immich-machine-learning](https://docs.immich.app/install/environment-variables/) | [machine-learning.env.example](./examples/machine-learning.env.example) → `/etc/immich/machine-learning.env` |
| [immich-postgres](https://github.com/immich-app/immich/blob/v3.0.0/docker/docker-compose.yml) | [postgres.env.example](./examples/postgres.env.example) → `/etc/immich/postgres.env` |
| [immich-redis](https://github.com/valkey-io/valkey-container/blob/mainline/9.0/alpine/docker-entrypoint.sh) | [valkey.env.example](./examples/valkey.env.example) → `/etc/immich/valkey.env` |
| [immich-server](https://docs.immich.app/install/environment-variables/) | [server.env.example](./examples/server.env.example) → `/etc/immich/server.env` |

| Quadlet | Image tag |
|---|---|
| [immich-machine-learning.container](./immich-machine-learning.container) | `ghcr.io/immich-app/immich-machine-learning:v3` |
| [immich-postgres.container](./immich-postgres.container) | `ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0` |
| [immich-redis.container](./immich-redis.container) | `docker.io/valkey/valkey:9` |
| [immich-server.container](./immich-server.container) | `ghcr.io/immich-app/immich-server:v3` |

The database and cache units also pin image digests. Use the complete references in the files.

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
