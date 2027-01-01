# AdGuard Home

1. Replace 192.0.2.53 in both DNS mappings with an address assigned to the host. Check that TCP and UDP port 53 are available there. Restrict DNS to trusted clients before starting.
2. Open http://127.0.0.1:3003 on the host. In the wizard, listen on all container interfaces for DNS on port 53 and administration on port 80. Set a strong administrator password.
3. Confirm the console at http://127.0.0.1:8081 and remove the setup port mapping. Test both UDP and TCP queries from a client before changing any network DNS settings. Keep a working fallback.

For optional host networking, remove every PublishPort entry and use `Network=host`. Check port conflicts and limit access with the host firewall before setup. Select the actual host interfaces in the wizard. Host networking exposes listeners directly and may be useful for DHCP.

See the [upstream networking guide](https://github.com/AdguardTeam/AdGuardHome/wiki/Docker).

## Runtime configuration

| Upstream reference | Native settings |
|---|---|
| [adguard-home](https://github.com/AdguardTeam/AdGuardHome/wiki/Docker) | Use the setup wizard and the persisted AdGuardHome.yaml. Stop the service before editing the file. |

| Quadlet | Image tag |
|---|---|
| [adguard-home.container](./adguard-home.container) | `docker.io/adguard/adguardhome:latest` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
