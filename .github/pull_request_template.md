## What

<!-- one paragraph: what changes and why -->

## Gate

- [ ] `python -m py_compile app/app.py` passes
- [ ] `BUILD_LOCAL=true docker compose build` succeeds
- [ ] Verified on a Pi / NetworkManager host, or the PR says what could not be

## Checks

- [ ] Invariants intact (passphrases never logged; auth fail-closed; no
      privileged flags; wireless interfaces only)
- [ ] No secrets, real SSIDs, passphrases or machine names in committed files
- [ ] README updated if env vars, API, UI or deployment behaviour changed
- [ ] Screenshots (if any) use synthetic data only