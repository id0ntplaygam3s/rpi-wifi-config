# Troubleshooting

Common failure modes and how to fix them.

Applies to: the current `main` branch.

## "D-Bus error: AccessDenied" on connect/update

The existing connection profile is not owned by the user running the container
(the uid recorded as `APP_UID` in `.env`). Run:

```bash
sudo nmcli connection modify "<connection name>" connection.permissions "user:<username>"
```

Replace `<username>` with the user the installer was run as. The installer does
this automatically for connections that exist at install time. This only occurs
for connections added afterwards via another method.

A stale or hand-edited `.env` (wrong `APP_UID`) produces the same error: the
uid in `.env` must match the user named in the polkit rule.

## "WIFI_PASS environment variable not set" (503 error)

The `.env` file is missing or `WIFI_PASS` is empty:

```bash
cat ~/rpi-wifi-config/.env
cd ~/rpi-wifi-config && docker compose up -d
```

## Scan returns no results

NetworkManager rate-limits scan requests. Wait 30 seconds and try again.

## Connection attempt always fails / rolls back

- Verify the passphrase is correct by testing on another device first
- Check logs: `docker compose logs wifi-config`
- Check Wi-Fi is not rfkill-blocked: `rfkill list wifi`

## App not reachable after Pi reboot

The container is set to `restart: unless-stopped` and should start automatically:

```bash
docker compose ps
docker compose up -d
```

## Next steps

- [Configuration](configuration.md) — variable reference and `.env` handling.
- [Architecture](architecture.md) — the permission model behind these errors.