# Packaging with `arx pack`

`arx pack` builds a `.deb` **and** an `.rpm` from one TOML manifest — pure Rust, no
`dpkg-deb`/`rpmbuild`, no toolchain.

```bash
arx pack ./myapp.toml --out dist           # → dist/myapp_1.2.3_amd64.deb + .rpm
arx pack ./myapp.toml --add --root ./repo  # also drop them into the repo pool
arx pack ./myapp.toml --deb                # one format only
```

## Manifest

```toml
name = "myapp"
version = "1.2.3"
arch = "amd64"             # mapped to x86_64 for the .rpm automatically
maintainer = "You <you@example.com>"
description = """A one-line summary.
A longer paragraph for the extended description."""
license = "MIT"
section = "utils"          # deb Section; reused as rpm Group

depends   = ["libc6"]
conflicts = ["myapp-old"]
provides  = ["myapp-virtual"]
replaces  = ["myapp-old"]  # rpm Obsoletes

[[files]]
source = "build/myapp"     # path on the build host
dest   = "/usr/bin/myapp"  # install path
mode   = "0755"            # octal, as a string

[scripts]
postinst = "scripts/postinst.sh"   # optional maintainer scripts
prerm    = "scripts/prerm.sh"
```

Each native format is **rendered** from the manifest — ArtifactX never *converts*
one package into another (that silently drops scripts/deps). Output is deterministic.
