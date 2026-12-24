# AGENTS.md

rpi-wifi-config: a small Flask web UI for managing Wi-Fi on a Raspberry Pi
(Raspberry Pi OS Bullseye/Bookworm, NetworkManager). A single Docker container
talks to NetworkManager over the system D-Bus; no privileged container flags
are used — a host polkit rule (scoped to one user) authorises the D-Bus calls.
CI (`.github/workflows/docker-publish.yml`) builds multi-arch images
(`arm/v7`, `arm64`) and pushes them to Docker Hub on every push to `main`.

## Commands

There is no automated test suite. Verify by building the image and exercising
the UI/API on a Pi (or at least syntax-checking the app):

```sh
python -m py_compile app/app.py        # syntax check (no deps needed)
BUILD_LOCAL=true docker compose build  # build the image from ./app
BUILD_LOCAL=true docker compose up -d  # run it locally
docker compose up -d                   # run the Docker Hub image
```

- The app needs `flask`, `dbus-python` and a system D-Bus. On a dev machine
  without NetworkManager only `py_compile` and the Docker build work; full
  behaviour checks need a Pi (or any host with NetworkManager + D-Bus).
- Runtime is Python 3.11 (`python:3.11-slim` in `app/Dockerfile`). Keep the
  source 3.11-compatible.
- `dbus-python` needs system libs at build time (`dbus-bin`,
  `libdbus-1-dev`, `libglib2.0-dev`, `gcc`) plus a `dbus-run-session` stub —
  all handled in `app/Dockerfile`; don't remove them.

## Layout

- `app/app.py` — the entire Flask app (~500 lines): D-Bus/NetworkManager
  helpers, the `require_auth` gate, and every route.
- `app/templates/index.html` — single-page UI; the header hostname comes from
  `HOSTNAME_DISPLAY`.
- `install.sh` / `uninstall.sh` — host-side installer/uninstaller (run as a
  normal user; they `sudo` where needed).
- `polkit/10-wifi-config.rules` — polkit template; the installer substitutes
  the username.
- `docker-compose.yml` — binds `0.0.0.0:8090`, mounts the system D-Bus socket,
  `no-new-privileges`. The `BUILD_LOCAL` env var switches between a local
  build and the Docker Hub image.
- `.github/workflows/docker-publish.yml` — Docker Hub publish (push to `main`
  + `workflow_dispatch`).

## Invariants (do not break)

- **Wi-Fi passphrases are never logged or persisted.** They are handed
  straight to NetworkManager over D-Bus and dropped. (`app.py` imports no
  logging and has no `print()`.)
- **Auth is fail-closed.** If `WIFI_PASS` is empty every protected route
  returns `503` — the app never runs open.
- **No privileged container.** Only the D-Bus socket is mounted; the container
  runs as non-root uid 1000 with `no-new-privileges`.
- **Wireless only.** The app enumerates and acts on Wi-Fi devices only; it
  never touches eth0 or other device types.
- **polkit scope is narrow.** The rule grants `org.freedesktop.NetworkManager`
  actions to the single substituted user and nothing else.
- **One connection attempt at a time** (`_connect_lock`, non-blocking
  acquire). Keep it that way.

## Gotchas

- `Flask-WTF` is pinned in `app/requirements.txt` but never imported — the app
  uses plain Flask + Jinja. Don't assume WTF forms/CSRF exist. (Removal
  candidate; ask the owner before dropping it.)
- Default mismatches: `WIFI_USER` defaults to `admin` in `app.py` but the
  installer writes `pi`; `SECRET_KEY` defaults to `change-me-in-production` in
  the app but the installer generates a random 48-char value;
  `HOSTNAME_DISPLAY` is set from the host `hostname` at install time.
- `WIFI_INTERFACE` (optional) pins a named interface; when unset the app
  prefers `wl*` devices, then any Wi-Fi device.
- Port 8090 binds `0.0.0.0` (LAN-reachable). The README warns against
  port-forwarding it — keep that warning.
- CI re-pushes `latest` and `sha-<long>` tags on every push to `main`. Root
  docs changes don't alter the image (`app/.dockerignore` excludes `*.md`),
  but the workflow still runs.
- Commit subjects: `<area>: <what>`, imperative, ≤72 chars; no machine names,
  IPs or test-run narration in messages (see CONTRIBUTING.md). The existing
  history predates this rule and uses bare imperatives — new commits should
  follow the prefixed form.

## Pointers

- Repo: `git@github.com:id0ntplaygam3s/rpi-wifi-config.git`. Commit identity:
  `id0ntplaygam3s`.
- `.env` is created by `install.sh` (chmod 600) and is gitignored. Never
  commit it.
- `main` is not branch-protected (solo-maintained repo): the owner commits
  directly; outside changes go through a branch + PR.