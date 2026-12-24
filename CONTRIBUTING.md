# Contributing

rpi-wifi-config is a small single-container Wi-Fi manager for Raspberry Pi.
Contributions are welcome as pull requests from a branch off `main`.

## Build and verify

There is no automated test suite. Verify a change by building the image and
exercising the UI/API:

```sh
# Compose needs the .env that install.sh creates; on a dev box, stub one
# first (see the variable table in docs/configuration.md).
python -m py_compile app/app.py        # syntax check
docker compose build                   # image builds clean
docker compose up -d                   # UI loads, API responds
```

Full behaviour checks (scan / connect / forget) need a Raspberry Pi or a Linux
host with NetworkManager and the system D-Bus. Note in the PR description what
you could and could not verify.

Requirements: Docker for the build/run; Python 3.11+ for `py_compile`. The app
itself targets Python 3.11 (the Docker base image).

## Conventions

- Commit subjects: `<area>: <what>` (e.g. `fix: ...`, `docs: ...`,
  `ci: ...`), imperative mood, max 72 characters. No test-run narration,
  branch/commit hashes, or machine names, IPs or hostnames in commit messages.
- Keep the invariants listed in `AGENTS.md`: passphrases never logged or
  persisted, auth fail-closed, no privileged container, wireless interfaces
  only.
- No secrets in the repo. Committed config carries only env-var *names* or
  neutral placeholders (`change-me`, `192.0.2.x`). Real credentials live in
  `.env` (gitignored, chmod 600).
- Keep sources mostly ASCII; the odd Unicode character (em dashes,
  box-drawing comment rules) is fine — don't re-encode whole files for this.
- `app/requirements.txt` pins direct *and* transitive dependencies
  (regenerate with `uv pip compile app/requirements.in --python-version 3.11`).
  If you touch dependencies, confirm each one is actually imported before
  keeping it.

## Pull requests

- One logical change per PR.
- The build gate (`py_compile` + `docker compose build`) must be green; state
  the result and any manual verification in the PR description.
- Update the README and the relevant `docs/` page when env vars, API routes,
  the UI or deployment behaviour change (routing table in `AGENTS.md`).
- UI changes: screenshots on synthetic data only — no real SSIDs or
  passphrases.
- `main` is branch-protected: linear history is required, and force-pushes and
  branch deletions are blocked (admins included). Keep history linear; rewrites
  need explicit owner approval and a temporary protection change.