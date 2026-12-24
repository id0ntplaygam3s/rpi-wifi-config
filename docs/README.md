# Documentation

Reference pages for rpi-wifi-config. The [project README](../README.md) is the
front door: what the tool does, its features, and the quick start.

Applies to: the current `main` branch — the project has no version tags yet.

| Page | What it covers |
|------|----------------|
| [Configuration](configuration.md) | Every environment variable, its default, and how the installer writes `.env` |
| [Operations](operations.md) | Installing, uninstalling, and managing the container by hand |
| [Architecture](architecture.md) | How the container talks to NetworkManager, the security model, and the file layout |
| [Troubleshooting](troubleshooting.md) | Common failure modes and how to fix them |
| [API](api.md) | The HTTP endpoints behind the web UI |

## Conventions

- Task-first, plain English, present tense; no marketing language.
- Placeholders (`<username>`, `<SSID>`) stand in for real data; never commit
  real credentials, SSIDs, passphrases or machine names.
- One topic per file, lower-kebab-case filenames.
- British spelling throughout (behaviour, licence, authorise).

## Next steps

- First time here? Run the [quick start](../README.md#quick-start), then read
  [Configuration](configuration.md) before changing anything.