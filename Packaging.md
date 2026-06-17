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

## From a Cargo project (zero config)

In a Rust crate you don't repeat name/version/description — `arx pack` derives them
from `Cargo.toml`, with packaging details in `[package.metadata.arx]`:

```toml
# Cargo.toml
[package.metadata.arx]
section = "utils"
depends = ["libc6"]
# files = [...]   # optional; default = target/release/<name> → /usr/bin/<name>
```

```bash
cargo build --release
arx pack            # reads ./Cargo.toml → <name>_<version>_amd64.deb + .rpm
```

`arx pack <path>/Cargo.toml` is cargo-driven; any other `.toml` is a standalone
[manifest](#manifest). In workspaces, `arx pack` discovers the workspace root and
target directory automatically (`CARGO_TARGET_DIR` → `.cargo/config.toml` →
`<workspace-root>/target`). Workspace-inherited `version` / `license` / `authors`
(`x.workspace = true`) are resolved from `[workspace.package]`. If the crate has
exactly one `[[bin]]`, its name is used for the binary path (so `arx` the binary
in a package named `artifactx` works correctly).

Packages are **reproducible by default**: `.deb` (tar/ar/gzip mtimes all fixed)
and `.rpm` (build time and payload timestamps clamped to epoch 0). Set
`SOURCE_DATE_EPOCH` to stamp a real date; unset = 1970 (deterministic).
Real `dpkg-deb` and `rpm` validate the output in CI — see [ADR-0012].
