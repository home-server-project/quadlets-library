# Minecraft Java with Paper

Review the EULA before setting EULA to TRUE. Supply a random RCON password and add player names to WHITELIST. Keep RCON private. Adjust the Java heap and service memory limit together, leaving memory for native allocations.

The default publishes TCP 25565. Check the selected Paper version and any plugins before starting.

## Optional DMZ

Use this example only with a preconfigured bridge, an upstream firewall and Podman support for unmanaged bridges. Ensure the bridge is up before the container starts. Copy examples/minecraft-dmz.network alongside the container. Replace the bridge, subnet, gateway, reserved address range and MTU to match your network. Keep the range outside DHCP allocations.

Remove PublishPort and replace it with the following settings under `[Container]`, substituting a reserved address and a reachable resolver.

```ini
Network=minecraft-dmz.network
IP=192.0.2.130
DNS=192.0.2.1
```

A direct network attachment bypasses host port publishing. Allow only the game port from clients and block RCON on the DMZ firewall.

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [minecraft](https://docker-minecraft-server.readthedocs.io/en/latest/variables/) | [minecraft.env.example](./examples/minecraft.env.example) → `/etc/minecraft/minecraft.env` |

| Quadlet | Image tag |
|---|---|
| [minecraft.container](./minecraft.container) | `docker.io/itzg/minecraft-server:stable` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
