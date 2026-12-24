# rpi-wifi-config

[![Docker Pulls](https://img.shields.io/docker/pulls/id0ntplaygam3s/rpi-wifi-config)](https://hub.docker.com/r/id0ntplaygam3s/rpi-wifi-config)
[![license: MIT + Commons Clause](https://img.shields.io/badge/license-MIT_+_Commons_Clause-green)](LICENSE)

A lightweight web interface for managing Wi-Fi connections on a Raspberry Pi running Raspberry Pi OS Bullseye or Bookworm (Debian 11/12) with NetworkManager.

Runs as a Docker container. Communicates with NetworkManager over D-Bus. Does not require any privileged container flags.

---

## Quick start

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

## Documentation

Full reference lives in [`docs/`](docs/README.md):

- [Configuration](docs/configuration.md) — environment variables and `.env` handling
- [Operations](docs/operations.md) — install, uninstall and manual container management
- [Architecture](docs/architecture.md) — D-Bus/polkit security model and file layout
- [Troubleshooting](docs/troubleshooting.md) — common failure modes and fixes
- [API](docs/api.md) — the HTTP endpoints behind the UI

---

## License

MIT License + "Commons Clause" License Condition v1.0 — see [LICENSE](LICENSE).
