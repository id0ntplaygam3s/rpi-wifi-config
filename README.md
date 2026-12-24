# rpi-wifi-config

[![Docker Pulls](https://img.shields.io/docker/pulls/id0ntplaygam3s/rpi-wifi-config)](https://hub.docker.com/r/id0ntplaygam3s/rpi-wifi-config)
[![license: MIT + Commons Clause](https://img.shields.io/badge/license-MIT_+_Commons_Clause-green)](LICENSE)

A lightweight web interface for managing Wi-Fi connections on a Raspberry Pi running Raspberry Pi OS Bullseye or Bookworm (Debian 11/12) with NetworkManager.

Runs as a Docker container. Communicates with NetworkManager over D-Bus. Does not require any privileged container flags.

---

## Table of Contents

- [Quick Start](#quick-start)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Docker](#docker)
- [Configuration](#configuration)
- [Uninstalling](#uninstalling)
- [How it works](#how-it-works)
- [Security notes](#security-notes)
- [Troubleshooting](#troubleshooting)
- [API](#api)
- [File structure](#file-structure)

---

## Quick Start

```bash
git clone https://github.com/id0ntplaygam3s/rpi-wifi-config.git
cd rpi-wifi-config
bash install.sh
```

That's it. The installer checks your Pi, sets up NetworkManager, generates credentials, installs the polkit rule, and starts the container. Access the UI at `http://<PI_IP>:8090`.

---

## Features

- Current Wi-Fi status: SSID, signal strength, frequency, IP address
- Scan for nearby networks
- Connect to a network or update credentials for a saved one
- Add a new network manually (including hidden SSIDs)
- Remove a saved connection
- Automatic rollback if a connection attempt fails — the previous profile is
  restored and the previous network reconnected; ethernet is never affected

---

## Requirements

- Raspberry Pi OS Bullseye or Bookworm (Debian 11/12)
- Docker installed and your user in the `docker` group
- At least one Wi-Fi interface present (e.g. `wlan0` or `wlan1`) and not rfkill-blocked

To verify:

```bash
cat /etc/os-release
ip -o link show | grep -E '^[0-9]+: wl'
rfkill list wifi
```

On Bullseye, the installer will automatically install/enable NetworkManager and disable dhcpcd.

---

## Installation

```bash
git clone https://github.com/id0ntplaygam3s/rpi-wifi-config.git
cd rpi-wifi-config
bash install.sh
```

The installer will:

1. Check system compatibility (OS, Wi-Fi, Docker, polkit, D-Bus)
2. Ask whether to pull the pre-built image from Docker Hub (recommended) or build from source locally
3. Set up NetworkManager and disable dhcpcd conflicts
4. Prompt for web UI credentials (saved to `.env`, chmod 600)
5. Install the polkit rule (substituting your username)
6. Fix permissions on existing Wi-Fi connection profiles
7. Build/pull the Docker image and start the container

The installer is idempotent — re-running it updates the image and preserves your credentials.

---

## Docker

The installer pulls the pre-built image from Docker Hub by default. You can choose to build from source locally during installation.

```bash
docker pull id0ntplaygam3s/rpi-wifi-config:latest
```

The image is built for both `arm/v7` and `arm64` via GitHub Actions.

To manage the container manually:

```bash
docker compose up -d      # Start
docker compose down       # Stop
docker compose logs -f    # View logs
```

To build locally without the installer:

```bash
docker compose build   # builds ./app and tags it with the image name above
docker compose up -d   # runs the local image
```

The compose file defines both `build:` (from `./app`) and `image:` (the Docker
Hub tag). `docker compose up -d` runs the locally built image when one exists
and pulls the Docker Hub image otherwise, so a local build is never silently
replaced by a pull.

---

## Configuration

The installer writes a `.env` file next to `docker-compose.yml` (chmod 600,
gitignored). The container reads these variables at runtime:

| Variable | Required | Default | Purpose |
|----------|----------|---------|---------|
| `WIFI_USER` | yes | `admin`¹ | Web UI username (HTTP Basic Auth) |
| `WIFI_PASS` | yes | — | Web UI password. If empty, every protected route returns `503` (fail-closed) |
| `WIFI_INTERFACE` | no | auto | Pin a specific Wi-Fi interface (e.g. `wlan0`). When unset the app prefers `wl*` devices, then any Wi-Fi device |
| `SECRET_KEY` | recommended | `change-me-in-production`¹ | Flask session-signing key. The installer generates a random 48-char value |
| `HOSTNAME_DISPLAY` | no | host `hostname` | Name shown in the UI header. The installer sets it from the machine hostname |
| `APP_UID` | no | `1000` | uid the container process runs as. The installer sets it to your user's uid so the host polkit rule and Wi-Fi profile permissions (which resolve uid to username) match |

¹ These are the `app.py` defaults. The installer writes `WIFI_USER=pi` and a
random `SECRET_KEY` into `.env`, so these app defaults only apply when running
without the installer.

Values are written double-quoted and escaped, so `WIFI_PASS` may contain any
characters — spaces, quotes, `#` and `$` included.

Never commit `.env` — it holds your Wi-Fi admin credentials. `.gitignore`
covers it and the installer's `.env.XXXXXX` temp files.

---

## Uninstalling

```bash
bash uninstall.sh
```

Stops the container, removes the polkit rule, removes the NetworkManager
`conf.d` drop-in (if the installer created one), and removes `.env`. The repo
is left intact and ready to reinstall.

To fully remove everything:

```bash
cd .. && rm -rf rpi-wifi-config/
```

---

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

---

## Security notes

- Web UI is protected by HTTP Basic Auth
- Wi-Fi passphrases are passed directly to NetworkManager over D-Bus and are never logged
- The container runs as a non-root user (uid from `APP_UID`, default 1000)
- No `--privileged` flag
- Only the D-Bus socket is mounted from the host
- The app never touches eth0 or any non-wireless connection
- Only one connection attempt can run at a time (threading lock)
- Port 8090 is bound to `0.0.0.0` — reachable on your LAN. Do not forward this port through your router.

---

## Troubleshooting

**"D-Bus error: AccessDenied" on connect/update**

The existing connection profile is not owned by the user running the container
(the uid recorded as `APP_UID` in `.env`). Run:

```bash
sudo nmcli connection modify "<connection name>" connection.permissions "user:<username>"
```

Replace `<username>` with the user the installer was run as. The installer does
this automatically for connections that exist at install time. This only occurs
for connections added afterwards via another method.

**"WIFI_PASS environment variable not set" (503 error)**

The `.env` file is missing or `WIFI_PASS` is empty:

```bash
cat ~/rpi-wifi-config/.env
cd ~/rpi-wifi-config && docker compose up -d
```

**Scan returns no results**

NetworkManager rate-limits scan requests. Wait 30 seconds and try again.

**Connection attempt always fails / rolls back**

- Verify the passphrase is correct by testing on another device first
- Check logs: `docker compose logs wifi-config`
- Check Wi-Fi is not rfkill-blocked: `rfkill list wifi`

**App not reachable after Pi reboot**

The container is set to `restart: unless-stopped` and should start automatically:

```bash
docker compose ps
docker compose up -d
```

---

## API

All endpoints require Basic Auth except `/health`.

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/status` | Current Wi-Fi interface status |
| GET | `/api/scan` | Scan for nearby networks |
| GET | `/api/connections` | List saved Wi-Fi connections |
| POST | `/api/connect` | Connect or update a network |
| DELETE | `/api/connections/<uuid>` | Remove a saved connection |
| GET | `/health` | Health check (no auth) |

**POST /api/connect**

```json
{ "ssid": "MyNetwork", "passphrase": "mypassword" }
```

Leave `passphrase` empty or omit it for open networks.

---

## File structure

```
rpi-wifi-config/
├── .github/workflows/
│   └── docker-publish.yml      # CI: builds & pushes to Docker Hub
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
