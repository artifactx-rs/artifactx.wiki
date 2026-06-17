# FAQ

### Is it production-ready?

It's **alpha**. The core *package → publish → install* loop is verified end-to-end
against real `apt-get` and `dnf`, publishes are atomic and signed, and there's
rollback. Known gaps: TLS is via a reverse proxy (not built in), retention is by
recency (semver-aware ordering is planned), and it's young. Use it; don't bet a
Fortune-500 release train on it yet.

### Why not Nexus / JFrog Artifactory?

They're JVM platforms with a database, a setup guide, and a license. ArtifactX is
one static binary you run in under five minutes. If you wanted to operate a Java app
to host a `.deb`, you'd have stopped reading.

### Why not aptly?

aptly is a powerful toolkit — and a multi-step workflow, a database to clean, and a
publish that's slow even when nothing changed. ArtifactX gives you `push`, `rm`,
`rollback`: the same multi-version safety and atomic publish, none of the bookkeeping.

### Why not nfpm / FPM?

They package beautifully and stop at a file on disk (and FPM needs Ruby + tar).
ArtifactX packages **and publishes** from one manifest — Build, Package, Publish,
end to end, in a single pure-Rust binary.

More: [COMPETITORS.md](https://github.com/artifactx-rs/artifactx/blob/main/COMPETITORS.md).

### Do I need `arx serve` running in production?

No. A repository is just static files (pool + signed indices). Host them anywhere —
GitHub Pages, S3, nginx. `arx serve` is a convenience (and powers `arx push`).

### How are signing keys handled?

`arx init` generates a **v4 RSA** key (verifiable by old and new gpg/apt/dnf). Set
`ARX_KEY_PASSPHRASE` to encrypt it at rest. The public key lives at
`<repo>/keys/public.asc` for clients to import.

### Which platforms?

The repo/serving/packaging run on Linux and macOS. The symlink-based rollback needs
a Unix filesystem. Generated packages target Debian/Ubuntu (`.deb`) and
RHEL/Rocky/Fedora (`.rpm`).
