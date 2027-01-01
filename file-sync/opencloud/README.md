# OpenCloud

Set OC_URL to a reachable HTTPS origin with a trusted certificate. Route that origin to the local HTTP backend on port 9200. PROXY_TLS controls the internal listener. Keep outbound certificate verification enabled.

## First installation

Create /etc/opencloud/config and /var/lib/opencloud writable by the configured UID and GID. Install the environment file and initialize empty directories once before starting the Quadlet. Run this as the same Podman account that manages the service.

```sh
podman run --rm -it --user 1000:1000 \
  --env-file /etc/opencloud/opencloud.env \
  -v /etc/opencloud/config:/etc/opencloud:Z \
  -v /var/lib/opencloud:/var/lib/opencloud:Z \
  docker.io/opencloudeu/opencloud-rolling:latest init
```

Protect the generated credentials and configuration. Use the same image for initialization and startup. Copy opencloud.network and opencloud.container. Back up both directories and review configuration changes before upgrading the rolling image.

## Optional content search

Copy opencloud-tika.container only if needed. Start it first, enable all three search settings in the environment file and restart OpenCloud. The base Tika image extracts text. Choose a compatible full variant for image OCR. Keep the extraction port private.

See [initialization](https://docs.opencloud.eu/docs/admin/getting-started/container/docker) and the [search service example](https://github.com/opencloud-eu/opencloud-compose/blob/main/search/tika.yml).

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [opencloud-tika](https://github.com/opencloud-eu/opencloud-compose/blob/main/search/tika.yml) | Use the image defaults. Enable search and set the Tika endpoint in opencloud.env. |
| [opencloud](https://github.com/opencloud-eu/opencloud-compose/blob/main/docker-compose.yml) | [opencloud.env.example](./examples/opencloud.env.example) → `/etc/opencloud/opencloud.env` |

| Quadlet | Image tag |
|---|---|
| [opencloud-tika.container](./opencloud-tika.container) | `docker.io/apache/tika:4.2.0` |
| [opencloud.container](./opencloud.container) | `docker.io/opencloudeu/opencloud-rolling:latest` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
