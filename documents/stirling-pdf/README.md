# Stirling PDF

Create the six dedicated mount directories. Finish the setup wizard at http://127.0.0.1:8090 before allowing other clients to connect. Restart the service when prompted. Choose authentication during setup and use TLS for remote access.

This service processes documents on the server. Restrict access to its storage, pipeline and logs. Place extra OCR language files in the tessdata directory. Allow memory for concurrent conversion jobs.

See the [container installation guide](https://docs.stirlingpdf.com/Server/Install/Docker/).

| Quadlet | Image tag |
|---|---|
| [stirling-pdf.container](./stirling-pdf.container) | `docker.stirlingpdf.com/stirlingtools/stirling-pdf:latest` |

[Configuration](../../CONFIGURATION.md) · [Networking](../../NETWORKING.md) · [Catalog](../../CATALOG.md)
