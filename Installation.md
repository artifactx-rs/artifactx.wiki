# Installation

`arx` is a single binary with no runtime dependencies.

## From source

```bash
git clone https://github.com/artifactx-rs/artifactx
cd artifactx
cargo install --path crates/arx     # installs `arx`
```

## Static single-file build (Linux)

```bash
cargo build --release --target x86_64-unknown-linux-musl -p artifactx
# → target/x86_64-unknown-linux-musl/release/arx  (drops into a scratch image)
```

## From the ArtifactX repo (dogfooded)

ArtifactX publishes itself. Once a release is out, install it like any package —
see [Consuming a Repository](Consuming-a-Repository) and the install page printed at
the repo's root URL.

## Verify

```bash
arx --version      # e.g. arx 0.1.0 (<git sha>, built <time>, rustc <ver>)
arx --help
```
