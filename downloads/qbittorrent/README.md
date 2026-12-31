# qBittorrent with Gluetun

Install [Gluetun](../../network-access/gluetun/) first. Supply the WireGuard settings required by your provider and verify the tunnel before starting downloads. Keep the Gluetun container name and service name unchanged.

The web interface uses Gluetun's loopback port 8080. Set a permanent password on first login. Configure any inbound peer forwarding with your VPN provider. Port 6881 is the application setting only.

After replacing the VPN container, restart qBittorrent to join its new network namespace.
