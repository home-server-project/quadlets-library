# Local configuration

## Prepare the files

Read the service README and the selected Quadlets together. Replace markers such as `@@…@@`, example domains, documentation addresses and sample device paths. Keep only the dependencies you intend to use.

- For each EnvironmentFile, copy the matching example to the exact absolute path in the unit. Remove the .example suffix. Set required values locally before startup. Blank credentials require attention even when a program accepts them.
- Keep secrets out of Git. Restrict host environment files to the administrator (normally mode 0600). For mounted secret files, allow the actual container user to read them and traverse parent directories. Keep persistent encryption keys with protected backups.
- For a Volume, the first path belongs to the host and the second belongs to the container. Create directories for state and storage. Create actual files for file mounts such as a Caddyfile. Check existing host files like /etc/localtime before use.
- Match ownership to the image and selected user IDs. Update RequiresMountsFor when changing storage paths. Keep live databases on suitable storage and back up before changing database images.
- On SELinux hosts, :Z labels dedicated content for one container and :z labels shared content. Both can relabel recursively. Avoid relabeling system directories. Use read-only access where possible and grant write access only to the directories that need it.

## Environment files

Open **Runtime configuration** in the application README for the upstream references and local paths. A container can read multiple files. Install every listed file for the services you select, even when its only settings are optional. Services configured exclusively through native files, flags or a setup screen describe that method instead.

Use one literal `NAME=value` per line. Leave unused optional lines commented out. The files go to Podman through [Quadlet EnvironmentFile](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html). Avoid shell substitutions, export commands and Compose interpolation. Keep host settings such as device access, port mappings and volume paths in the Quadlet. Changing an application listener may also require updating its port mapping, proxy or health check.

### Updating a local copy

Compare your local settings with each new example. Preserve credentials and encryption keys. Move any customized inline Environment values to the indicated files before replacing a unit. Remove duplicate assignments. Install the files before reloading systemd, then restart the affected service to read its new environment.

- Update Alloy and Loki configuration files alongside their units. For ntfy, move the external URL and optional upstream to ntfy.env.
- The HandBrake, MakeMKV and MKVToolNix examples enable HTTPS and browser authentication. Follow the application README to create a user and adjust any proxy before reconnecting.
- Review all files in a stack together. Keep database names and credentials consistent, and only share an environment file with containers that need its contents.

## Activation and boot

The examples assume system-wide Podman units. Copy selected .container files and their referenced .network files into /etc/containers/systemd/ after customization. Leave optional variants and examples outside this directory. A host install is separate from updating the library.

Run `sudo systemctl daemon-reload` to regenerate services. A container named example.container generates example.service. Review it with `sudo systemctl cat example.service`, then start the selected service with `sudo systemctl start example.service`. Check `sudo systemctl status example.service` and `sudo journalctl -u example.service -b`. Redact logs before sharing.

The supplied container units include `WantedBy=multi-user.target` and can start at boot once installed. For manual startup, remove that line from the local copy before installation. Dependencies may still start a service. Apply later Quadlet changes with daemon-reload and restart only the affected units. Review [network exposure](./NETWORKING.md) before first start.
