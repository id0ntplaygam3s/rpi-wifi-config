# API

All endpoints require Basic Auth except `/health`.

Applies to: the current `main` branch.

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/status` | Current Wi-Fi interface status |
| GET | `/api/scan` | Scan for nearby networks |
| GET | `/api/connections` | List saved Wi-Fi connections |
| POST | `/api/connect` | Connect or update a network |
| DELETE | `/api/connections/<uuid>` | Remove a saved connection |
| GET | `/health` | Health check (no auth) |

## POST /api/connect

```json
{ "ssid": "MyNetwork", "passphrase": "mypassword" }
```

Leave `passphrase` empty or omit it for open networks.

## Next steps

- [Architecture](architecture.md) — how these calls reach NetworkManager.
- [Troubleshooting](troubleshooting.md) — scan rate limits and rollback behaviour.