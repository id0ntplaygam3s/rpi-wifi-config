# Architecture

How the container reaches NetworkManager, and what keeps it contained.

Applies to: the current `main` branch.

## How it works

The app is a Flask server running inside a Docker container as a non-root
user — the uid recorded in `.env` (`APP_UID`, set by the installer to your
user's uid, default 1000). It communicates with NetworkManager on the host via the D-Bus system socket, which is bind-mounted into the container at `/run/dbus/system_bus_socket`.

A polkit rule grants the configured user permission to call NetworkManager D-Bus methods without a password prompt. This is the only host-level privilege required — no `--privileged` flag, no `sudo` inside the container.

When a connection attempt is made, the app snapshots the existing profile (if
any) and the currently active connection first. If activation fails or does
not complete within 30 seconds, the previous profile is restored and the
previously active network is reconnected; the status message reports exactly
what was restored.

## Security model

- Web UI is protected by HTTP Basic Auth
- Wi-Fi passphrases are passed directly to NetworkManager over D-Bus and are never logged
- The container runs as a non-root user (uid from `APP_UID`, default 1000)
- No `--privileged` flag
- Only the D-Bus socket is mounted from the host
- The app never touches eth0 or any non-wireless connection
- Only one connection attempt can run at a time (threading lock)
- Port 8090 is bound to `0.0.0.0` — reachable on your LAN. Do not forward this port through your router.

## File layout

```text
rpi-wifi-config/
├── .github/
│   ├── workflows/
│   │   └── docker-publish.yml  # CI: builds & pushes to Docker Hub
│   └── pull_request_template.md
├── docs/                       # Reference documentation (index: docs/README.md)
├── install.sh                  # Run to install or update
├── uninstall.sh                # Run to remove
├── README.md
├── docker-compose.yml          # Uses pre-built image from Docker Hub
├── .env                        # Created by installer (not in git)
├── app/
│   ├── Dockerfile              # Base image for Docker Hub
│   ├── .dockerignore
│   ├── requirements.txt
│   ├── app.py
│   └── templates/
│       └── index.html          # Hostname is rendered from HOSTNAME_DISPLAY
└── polkit/
    └── 10-wifi-config.rules    # Template — username substituted by installer
```

## Next steps

- [Operations](operations.md) — deploy and manage the container.
- [Troubleshooting](troubleshooting.md) — D-Bus permission failures.