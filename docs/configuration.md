# Configuration

The installer writes a `.env` file next to `docker-compose.yml` (chmod 600,
gitignored). The container reads these variables at runtime.

Applies to: the current `main` branch.

## Variables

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

## Value handling

- Values are written double-quoted and escaped, so `WIFI_PASS` may contain any
  characters — spaces, quotes, `#` and `$` included.
- The installer writes `.env` atomically: a `mktemp` file (mode 600) is filled
  in, then renamed into place. The `.env.XXXXXX` temp files are gitignored.
- Never commit `.env` — it holds your Wi-Fi admin credentials. `.gitignore`
  covers it and the installer's temp files.

## Next steps

- [Operations](operations.md) — run or rebuild the container manually.
- [Troubleshooting](troubleshooting.md) — D-Bus `AccessDenied` usually means a
  uid mismatch: check that `APP_UID` in `.env` matches the user named in the
  polkit rule.