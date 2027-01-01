# Cockpit web console

This template supplies the browser-facing Cockpit web service using `quay.io/cockpit/ws:latest`.

It mounts the host root and runs privileged with the host PID namespace because Cockpit is an administrative interface to the host.

Review the trust boundary before exposing TCP 9090 and restrict access to intended management networks.

**Host administration access.** Only install this privileged service on a host you intend to manage. The [upstream launcher](https://github.com/cockpit-project/cockpit/blob/main/containers/ws/label-run) enters the host network namespace and binds TCP 9090 directly. A PublishPort directive is unnecessary. Check for an existing listener before activation.

For local-only access use `Exec=/container/label-run --address 127.0.0.1` and connect to https://127.0.0.1:9090. Confirm host SSH authentication is configured for the intended accounts. See [upstream deployment modes](https://github.com/cockpit-project/cockpit/blob/main/containers/ws/README.md).

## Runtime configuration

| Upstream reference | Local configuration |
|---|---|
| [cockpit](https://github.com/cockpit-project/cockpit/blob/main/containers/ws/Containerfile) | [cockpit.env.example](./examples/cockpit.env.example) → `/etc/cockpit/cockpit.env` |

| Quadlet | Image tag |
|---|---|
| [cockpit.container](./cockpit.container) | `quay.io/cockpit/ws:latest` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
