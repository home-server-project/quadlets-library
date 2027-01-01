# Forgejo

[forgejo.container](./forgejo.container) runs `data.forgejo.org/forgejo/forgejo:17`.

Copy [forgejo.env.example](./examples/forgejo.env.example) to /etc/forgejo/forgejo.env. Match USER_UID and USER_GID to the owner of /var/lib/forgejo. Set the public ROOT_URL, including the trailing slash.

Finish the installer privately through the loopback listener on port 3000. Choose a database and create the first administrator. Back up /data and any external database together.

For optional Git over SSH, disable the DISABLE_SSH flag and publish a free host port to container TCP 22. Set FORGEJO__server__SSH_PORT to the advertised host port and check the clone URL.

[Upstream documentation](https://forgejo.org/docs/latest/admin/installation/docker/)

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [forgejo](https://forgejo.org/docs/latest/admin/installation/docker/) | [forgejo.env.example](./examples/forgejo.env.example) → `/etc/forgejo/forgejo.env` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
