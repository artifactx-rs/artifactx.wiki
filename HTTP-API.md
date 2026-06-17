# HTTP API

`arx serve` exposes a small REST API under `/api/v1` — the same operations as the
CLI, for tools and CI. Reads are public if no token is set; **writes always require
`ARX_SERVE_TOKEN`** (bearer auth).

| Method & path | Does | CLI equivalent |
| --- | --- | --- |
| `GET /api/v1/health` | `{name, version}` | — |
| `GET /api/v1/packages` | list pooled packages (JSON) | `arx list` |
| `POST /api/v1/packages` | upload a `.deb`/`.rpm`, then publish | `arx push` |
| `DELETE /api/v1/packages/:name?version=&yum=` | remove + publish | `arx rm` |
| `POST /api/v1/gc?keep=N&dry_run=` | prune old versions + publish | `arx gc` |

Plus `GET /metrics` (Prometheus).

## Upload

Headers: `X-Arx-Filename` (required), optional `X-Arx-Component` (deb) /
`X-Arx-Repo` (rpm).

```bash
# the arx client:
arx push ./app_1.0_amd64.deb --url https://repo.example.com   # token in ARX_SERVE_TOKEN

# or plain curl:
curl -fsSL -H "Authorization: Bearer $ARX_SERVE_TOKEN" \
     -H "X-Arx-Filename: app_1.0_amd64.deb" \
     --data-binary @app_1.0_amd64.deb \
     https://repo.example.com/api/v1/packages
```

Uploads land in the pool (rpm architecture auto-detected), are signed with the
server's key, and the repo is republished atomically under a publish lock.
