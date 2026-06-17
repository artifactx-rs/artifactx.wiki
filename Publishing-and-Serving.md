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
arx gc --keep 5 --root ./repo                # prune old versions (keeps rollback-pinned files)
```
