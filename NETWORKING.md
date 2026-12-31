# Networking and ports

## Choose a path to the application

| Proxy location | Application endpoint | Example |
|---|---|---|
| Same Podman bridge | Network alias and internal port | `http://uptime-kuma:3001` |
| Host or host-networked container | Published loopback port | `http://127.0.0.1:8222` |
| Separate bridge | Join the intended application network first | Add a Network entry to the local proxy and use the application alias |

Loopback belongs to the current network namespace. A bridged proxy cannot use its own 127.0.0.1 to reach host loopback. The [library Caddy template](./network-access/caddy/) uses the [shared bridge](./shared/network/). Copy services.network alongside each selected unit referencing it. Members can reach one another even when no port is published. Limit membership to trusted workloads.

For a host-networked Caddy, replace the bridge with `Network=host`, remove NetworkAlias and all PublishPort lines and set listener addresses and ports in the Caddyfile. Port translation no longer applies. Check for conflicts on 80 and 443. The [BentoPDF](./documents/bentopdf/), [wger](./health/wger/) and [NetBird](./network-access/netbird/) proxy examples assume host loopback access.

Use a stack's own network files for its internal dependencies. Keep Paperless document processing isolated. [qBittorrent](./downloads/qbittorrent/) shares the Gluetun network namespace, so its host mapping belongs to Gluetun.

## Default host bindings

Ports are TCP unless marked otherwise. Check availability before copying units. Adjust the host side of a mapping and update related browser URLs, callbacks and proxy targets together.

| Scope | Service and host port |
|---|---|
| Loopback | Forgejo 3000, AdGuard setup 3003 and console 8081, Authelia 9091 |
| Loopback | MakeMKV 5801, MKVToolNix 5802, HandBrake 5803, Audiobookshelf 13378 |
| Loopback | Homarr 7575, Dashy 8085, Syncthing GUI 8384, Vaultwarden 8222 |
| Loopback | wger 8010, SparkyFitness 8020, Paperless 8025, Stirling PDF 8090, BentoPDF 8095 |
| Loopback | NetBird dashboard 8030 and server 8031, Gluetun client UI 8080 |
| Loopback | ntfy 2586, OpenCloud 9200, Nextcloud 11000 |
| Loopback | Prowlarr 9696, Sonarr 8989, Radarr 7878 |
| Explicit address required | AdGuard DNS 53 TCP/UDP, Caddy 8443 TCP/UDP, Node Exporter 9100, NUT Exporter 9199 |
| All interfaces | Jellyfin 8096, Immich 2283, Minecraft 25565, NetBird STUN 3478 UDP |
| All interfaces | Syncthing 22000 TCP/UDP and 21027 UDP |
| Direct host listeners | Home Assistant 8123 and Cockpit 9090 |

[Uptime Kuma](./monitoring/uptime-kuma/) uses internal port 3001 by default. Other bridge-only services also have no host mapping. A bare port in `podman ps` is insufficient to determine reachability. Check `Network=`, `podman port CONTAINER` and the actual listeners with `ss -lntu`.

Review firewall rules before exposing a service. Keep first-run installers private and test from an intended client after configuration.
