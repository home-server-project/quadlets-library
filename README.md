# Quadlets Library

Reusable Podman Quadlets for self-hosted applications. The [catalog](./CATALOG.md) lists individual services and groups related containers together.

## Quick start

1. Choose an application in the catalog and read its README. Start with the [Uptime Kuma guide](./monitoring/uptime-kuma/) for a single service on the shared bridge.
2. Prepare local copies of only the units you need, including referenced networks. Follow [configuration and storage](./CONFIGURATION.md) for file mounts, environment files and credentials.
3. Review [networking and ports](./NETWORKING.md). Choose a proxy or direct access path and check for port conflicts.
4. Follow the [activation steps](./CONFIGURATION.md#activation-and-boot). Templates are inactive in the repository. Installed containers can start at boot.

## Environment examples

Each application README lists the local configuration for every container, with links to the matching examples and upstream references. [Review the migration notes](./CONFIGURATION.md#updating-a-local-copy) before replacing an installed Quadlet.

## Library conventions

- Each service directory has a README and one or more Quadlet files. Optional settings and starter configurations live under `examples/`.
- Keep local secrets, addresses and storage choices outside the repository. Copy templates rather than linking active units to a changing checkout.
- Use `main` for accepted templates. Review changes before applying them to an existing installation.

## Categories

- [Monitoring](./monitoring/) - metrics, logs, alerting, probes, exporters, and availability monitoring.
- [Administration](./administration/) - dashboards and host administration interfaces.
- [Network & Access](./network-access/) - DNS, reverse proxies, authentication and VPN services.
- [Automation](./automation/) - workflow and diagnostic automation.
- [Shared](./shared/) - reusable Quadlet definitions shared by multiple services.
- [Media](./media/) - Audiobookshelf, Immich, Jellyfin.
- [Media Processing](./media-processing/) - HandBrake, MakeMKV, MKVToolNix.
- [Downloads](./downloads/) - qBittorrent.
- [Security](./security/) - Vaultwarden.
- [Development](./development/) - Forgejo.
- [File Sync](./file-sync/) - Nextcloud, OpenCloud, Syncthing.
- [Health](./health/) - SparkyFitness, wger.
- [Gaming](./gaming/) - Minecraft.
- [Media Automation](./media-automation/) - Prowlarr, Sonarr, Radarr.
- [Home Automation](./home-automation/) - Home Assistant.
- [Documents](./documents/) - BentoPDF, Paperless-ngx, Stirling PDF.
- [Notifications](./notifications/) - ntfy.
