# Quick Start — a signed repo in 5 minutes

```bash
arx init ./repo                     # scaffold + generate a signing key
arx pack ./myapp.toml --add --root ./repo   # build .deb+.rpm → into the pool
# (or: arx add ./some.deb ./some.rpm --root ./repo)
arx publish --root ./repo           # generate + PGP-sign apt & yum metadata
arx serve   --root ./repo           # http://0.0.0.0:8080, ready for apt/dnf
```

That's the whole loop: **package → add → publish → serve**. Point a client at it
with [Consuming a Repository](Consuming-a-Repository).

## Encrypt the signing key (recommended for real use)

```bash
export ARX_KEY_PASSPHRASE='correct horse battery staple'
arx init ./repo          # key is now encrypted at rest; publish needs the passphrase
```

Without `ARX_KEY_PASSPHRASE` (or `--passphrase-file`) the key is stored unencrypted,
which keeps the first-run experience frictionless — fine for trying it out.

## Push from CI (one line)

```bash
export ARX_SERVE_TOKEN=…             # the token the server was started with
arx push ./dist/*.deb --url https://repo.example.com
```

See [Publishing & Serving](Publishing-and-Serving) and the [HTTP API](HTTP-API).
