# Quadlets Library

Reusable Podman Quadlet templates for home servers and self-hosted systems.

## Purpose

This repository is a shared library of inactive Quadlet templates. The templates are intended to be easy to read, copy, customize, and maintain.

## Usage contract

- Templates in this repository do not start automatically.
- Copy the Quadlet you want into `/etc/containers/systemd/` and customize the local copy.
- Keep deployment-specific secrets, hostnames, addresses, and credentials outside this repository.
- Do not symlink a library template directly into the active Quadlet directory when the library is supplied by an OS image. A later image update could otherwise change an active service underneath the administrator.
- Generic templates use normal host locations such as `/etc/<service>/` for configuration and `/var/lib/<service>/` for persistent state. Change those paths when your storage layout requires it.
- `main` is the accepted library. No release or digest-resolution layer is required for normal consumption.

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

See [CATALOG.md](./CATALOG.md) for the complete service index.

## Service layout

A service directory can contain:

- the Quadlet template;
- `docs/` with deployment notes;
- `examples/` with safe example configuration.

The library favors simple copy-and-customize templates over a deployment framework. Any system with Podman Quadlet support can consume the templates independently.

## Before starting a service

- Copy only the selected units. Include any referenced network files. Leave optional examples out unless configured.
- Create the host directories listed in Volume entries. Adjust IDs, ownership, permissions and mount dependencies together. Remove unused mounts and their RequiresMountsFor paths.
- Review SELinux labels. Use private labels only for dedicated directories. Grant access to shared media separately and restrict writable mounts to the folders needed.
- For each EnvironmentFile, copy the matching example to the indicated path without the .example suffix. Restrict it to the administrator (mode 0600), fill required values and replace example URLs. Keep credentials out of Git.
- Review every PublishPort before activation. Entries without a host address listen on all interfaces. Loopback bindings are for local access or a local reverse proxy.
