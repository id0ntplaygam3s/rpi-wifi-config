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
docker compose build                   # build the image from ./app
docker compose up -d                   # run it (local image if built, else Hub pull)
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

- `app/app.py` — the entire Flask app (~570 lines): D-Bus/NetworkManager
  helpers, the `require_auth` gate, and every route.
- `app/templates/index.html` — single-page UI; the header hostname comes from
  `HOSTNAME_DISPLAY`.
- `install.sh` / `uninstall.sh` — host-side installer/uninstaller (run as a
  normal user; they `sudo` where needed).
- `polkit/10-wifi-config.rules` — polkit template; the installer substitutes
  the username.
- `docker-compose.yml` — binds `0.0.0.0:8090`, mounts the system D-Bus socket,
  `no-new-privileges`, runs as `APP_UID` (default 1000). Defines both `build:`
  (./app) and `image:` (Hub tag): `docker compose build` tags the local build
  as the Hub image name; `up -d` prefers the local image, else pulls. (The old
  `BUILD_LOCAL` key-conditional syntax never worked — compose interpolates
  values, not keys.)
- `docs/` — reference documentation; index at `docs/README.md`. `README.md`
  is the front door: keep it short.
- `.github/workflows/docker-publish.yml` — Docker Hub publish (push to `main`
  + `workflow_dispatch`).

## Invariants (do not break)

- **Wi-Fi passphrases are never logged or persisted.** They are handed
  straight to NetworkManager over D-Bus and dropped. (`app.py` imports no
  logging and has no `print()`.)
- **Auth is fail-closed.** If `WIFI_PASS` is empty every protected route
  returns `503` — the app never runs open.
- **No privileged container.** Only the D-Bus socket is mounted; the container
  runs as a non-root user (uid from `APP_UID` in `.env`, installer-set,
  default 1000) with `no-new-privileges`.
- **Wireless only.** The app enumerates and acts on Wi-Fi devices only; it
  never touches eth0 or other device types.
- **polkit scope is narrow.** The rule grants `org.freedesktop.NetworkManager`
  actions to the single substituted user and nothing else.
- **One connection attempt at a time** (`_connect_lock`, non-blocking
  acquire). Keep it that way.

## Gotchas

- The app is plain Flask + Jinja — no WTF/CSRF layer.
  `app/requirements.txt` pins direct *and* transitive deps; regenerate with
  `uv pip compile app/requirements.in --python-version 3.11` after changing
  `requirements.in`.
- Default mismatches: `WIFI_USER` defaults to `admin` in `app.py` but the
  installer writes `pi`; `SECRET_KEY` defaults to `change-me-in-production` in
  the app but the installer generates a random 48-char value;
  `HOSTNAME_DISPLAY` is set from the host `hostname` at install time.
- `WIFI_INTERFACE` (optional) pins a named interface; when unset the app
  prefers `wl*` devices, then any Wi-Fi device.
- Port 8090 binds `0.0.0.0` (LAN-reachable). `docs/architecture.md` carries
  the warning against port-forwarding it — keep that warning.
- The container's uid comes from `APP_UID` in `.env` (compose default 1000);
  the installer writes the invoking user's uid there so it matches the polkit
  rule and `connection.permissions` (both resolve uid → username). A stale or
  hand-edited `.env` therefore makes every D-Bus call fail with AccessDenied —
  check this before debugging auth (FINDINGS M4, applied 2026-12-24).
- CI re-pushes `latest` and the bare 40-char commit-sha tag on every push to
  `main` (`type=sha,prefix=,suffix=,format=long` — no `sha-` prefix).
  Docs-only pushes (`**.md`, `LICENSE`) are skipped via `paths-ignore`;
  anything else (e.g. `install.sh`, even a comment-only edit) rebuilds and
  re-publishes.
- Commit subjects: `<area>: <what>`, imperative, ≤72 chars; no machine names,
  IPs or test-run narration in messages (see CONTRIBUTING.md). The whole
  history conforms — the 2026-11-01 commits were rewritten to this form on
  2026-12-24 (pre-rewrite mirror: `../_audit/backup-mirror.git`).

## Documentation routing

- User-facing intro, feature list and quick start → `README.md` (front door).
- Env vars and `.env` handling → `docs/configuration.md`.
- HTTP endpoints → `docs/api.md`.
- Failure modes and fixes → `docs/troubleshooting.md`.
- D-Bus/polkit security model and file layout → `docs/architecture.md`.
- Install, uninstall and container management → `docs/operations.md`.
- Every `docs/` page opens with an "Applies to" line and ends with a
  "Next steps" section; keep that convention.

## Pull request description

State what you verified (exact commands and their results) and what you could
not — full behaviour checks (scan / connect / forget) need a Pi or a host with
NetworkManager and the system D-Bus. UI changes: screenshots on synthetic data
only, never real SSIDs or passphrases. Note which doc pages you updated
(routing table above).

## Releases

None — the project is unversioned (0 tags, no GitHub releases). CI publishes
`latest` and the bare sha tag on qualifying pushes to `main`; that is the whole
publishing story. If versioning starts, add tags and a `CHANGELOG.md` and
revisit this section.

## Pointers

- Repo: `git@github.com:id0ntplaygam3s/rpi-wifi-config.git`. Commit identity:
  `id0ntplaygam3s`.
- `.env` is created by `install.sh` (chmod 600) and is gitignored. Never
  commit it.
- License: MIT License + "Commons Clause" License Condition v1.0
  (source-available: any use including commercial/internal business use,
  forks and redistribution OK; selling the Software is not). Replaced
  PolyForm Noncommercial 1.0.0 on 2026-12-24 by owner decision — don't
  revert it.
- `main` is branch-protected: linear history required; force-pushes and branch
  deletions blocked; `enforce_admins=true` (no required checks or reviews).
  Owner exception: the owner commits and merges directly to `main`; outside
  changes go through a branch + PR. A history rewrite needs owner approval and
  a temporary protection change (last done 2026-12-24).
- Discovery notes from the 2026-12-24 review live outside the repo, in
  `../_discovery/`: SUMMARY.md, FINDINGS.md, ROADMAP.md, stage notes
  (01-map, 02-understand), and the pre-update backup of this file
  (`AGENTS.md.rpi-wifi-config.orig`). The Phase 1 audit lives in `../_audit/`
  (REPORT.md + backup mirror).
