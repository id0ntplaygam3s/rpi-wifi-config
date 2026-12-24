# Operations

Installing, uninstalling, and day-to-day management of the container.

Applies to: the current `main` branch.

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

## Installing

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

## The Docker image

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

## Next steps

- [Configuration](configuration.md) — what the installer writes and why.
- [Troubleshooting](troubleshooting.md) — if the UI does not come back after a reboot.