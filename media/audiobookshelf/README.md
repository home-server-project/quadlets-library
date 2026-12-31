# Audiobookshelf

[audiobookshelf.container](./audiobookshelf.container) runs `ghcr.io/advplyr/audiobookshelf:latest`.

Create config and metadata directories under /var/lib/audiobookshelf. Match the configured UID and GID to their owner. Under /srv/media, prepare audiobooks, ebooks and podcasts. Remove unused mounts and matching mount dependencies.

Complete account setup at http://127.0.0.1:13378. Choose /audiobooks, /ebooks and /podcasts inside the application. Grant write access for podcast downloads and use read-only mounts for collections that never change.

[Upstream documentation](https://www.audiobookshelf.org/docs/)

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
