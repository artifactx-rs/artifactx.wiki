# Publishing & Serving

## Publish

`arx publish` regenerates and **signs** all metadata from the current pool. It is
**atomic** (clients never see a half-written repo) and retains the previous state
for [rollback](Rollback).

```bash
arx publish --root ./repo            # both apt and yum
arx publish --root ./repo --apt      # one side
```

If the signing key is encrypted, provide `ARX_KEY_PASSPHRASE` (or `--passphrase-file`).

### Freshness & resilience

- **`Valid-Until` (freeze protection).** The apt `Release` is stamped with an
  expiry so a stale-metadata (replay/freeze) attack has only a small window.
  `arx init` sets `[apt].valid_days = 7`; republishing refreshes it; `0` disables.
- **One bad package won't block a release.** An unreadable or colliding package is
  skipped with a loud warning (and an `arx_publish_skipped_total` metric); the good
  packages still publish. Pass `--strict` (or set `[apt].strict = true`) to make any
  skip a hard failure instead — over HTTP that returns **422**. Either way the live
  repo is never half-written.

```bash
arx publish --root ./repo --strict   # all-or-nothing (good for CI)
```

## Serve

```bash
arx serve --root ./repo --addr 0.0.0.0:8080
```

- Static file server over the repo tree, plus a Prometheus `/metrics` endpoint.
- **TLS** is delegated to a reverse proxy (nginx/Caddy) — `arx` stays one binary.
- Set **`ARX_SERVE_TOKEN`** to require `Authorization: Bearer <token>` on every
  request (unset = public reads; **writes always require it**).

You don't *have* to use `arx serve` — the repo is just static files, so any web
host works (e.g. GitHub Pages, S3, nginx).

## Push (from CI)

```bash
export ARX_SERVE_TOKEN=…
arx push ./dist/*.deb ./dist/*.rpm --url https://repo.example.com
```

The server stores the upload, signs, and republishes atomically. See [HTTP API](HTTP-API).

## Maintenance

```bash
arx rm myapp --version 1.2.3 --root ./repo   # yank a bad/CVE package
arx gc --keep 5 --root ./repo                # keep the 5 newest VERSIONS, prune the rest
```

`gc` keeps the newest *versions* (dpkg / rpm EVR comparison, not file mtime), so a
re-uploaded old build can't evict a newer one. Files a retained rollback state
still references are never pruned. **Backup & restore:** the repo is just files and
metadata is derived — back up the inputs (`pool/` + `keys/` + `arx.toml`) and
`arx publish` rebuilds the rest. See [Backup & Recovery](Backup-and-Recovery).
