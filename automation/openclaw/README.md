# OpenClaw

This template provides a request-driven OpenClaw gateway intended for controlled automation or diagnostic workflows.

Environment file: `/etc/openclaw/openclaw.env`.
Application state: `/var/lib/openclaw`.
Provider authentication state: `/var/lib/openclaw-auth`.

The baseline drops all Linux capabilities, enables no-new-privileges, publishes no host port, and joins `services.network` as `openclaw`.

The example configuration intentionally disables elevated tools, browser control, autonomous workshop activity, heartbeat activity, and unrestricted Telegram access.

Copy [openclaw.env.example](./examples/openclaw.env.example) to /etc/openclaw/openclaw.env and [openclaw.json.example](./examples/openclaw.json.example) to /var/lib/openclaw/openclaw.json. Preserve the container paths and keep OPENCLAW_GATEWAY_PORT synchronized with the gateway command. Set a unique gateway token, select a model available to your provider account and configure provider credentials locally.

For Telegram, provide a dedicated bot token and replace both numeric user ID markers. Otherwise disable the Telegram channel and remove its owner and allowlist entries. Limit access to the gateway on TCP 18789 to trusted clients.

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [openclaw](https://docs.openclaw.ai/install/docker) | [openclaw.env.example](./examples/openclaw.env.example) → `/etc/openclaw/openclaw.env` |

| Quadlet | Image tag |
|---|---|
| [openclaw.container](./openclaw.container) | `ghcr.io/openclaw/openclaw:latest` |

[Shared network](../../shared/network/) · [Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
