# BentoPDF

The simple build runs PDF tools in the browser and needs no persistent volume. Use http://localhost:8095 locally. For Office conversions, browsers require a secure context and cross-origin isolation.

The optional Caddy example assumes the proxy shares the host network. Replace the hostname, preserve gzip response metadata and check that `window.crossOriginIsolated` is true in the browser console. Add access control if needed.

See the [self-hosting guide](https://www.bentopdf.com/docs/self-hosting).

## Runtime configuration

| Upstream reference | Native settings |
|---|---|
| [bentopdf](https://www.bentopdf.com/docs/self-hosting) | The prebuilt static site uses build options. Configure isolation headers at the proxy. |

| Quadlet | Image tag |
|---|---|
| [bentopdf.container](./bentopdf.container) | `ghcr.io/alam00000/bentopdf-simple:latest` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
