# Audiobookshelf

[audiobookshelf.container](./audiobookshelf.container) runs `ghcr.io/advplyr/audiobookshelf:latest`.

Create config and metadata directories under /var/lib/audiobookshelf. Set TZ in audiobookshelf.env. Keep the database on local storage. If using the optional User directive, match its UID and GID to the directory owner. Under /srv/media, prepare audiobooks, ebooks and podcasts. Remove unused mounts and matching mount dependencies.

Complete account setup at http://127.0.0.1:13378. Choose /audiobooks, /ebooks and /podcasts inside the application. Grant write access for podcast downloads and use read-only mounts for collections that never change.

[Upstream documentation](https://www.audiobookshelf.org/docs/)

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [audiobookshelf](https://audiobookshelf.org/docs/documentation/install/docker/) | [audiobookshelf.env.example](./examples/audiobookshelf.env.example) → `/etc/audiobookshelf/audiobookshelf.env` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
