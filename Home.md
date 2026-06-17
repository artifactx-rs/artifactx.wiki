# ArtifactX Wiki

**Build Once · Package Once · Publish Everywhere.**

ArtifactX (`arx`) is a single static binary that **packages** your software and
**publishes** it to a signed **apt + yum** repository that `apt-get` and `dnf`
install from directly. No database, no JVM, no web console.

## Get going

- **[Installation](Installation)** — install `arx`.
- **[Quick Start](Quick-Start)** — your own signed repo in 5 minutes.
- **[Packaging](Packaging)** — `arx pack`: a manifest → `.deb`/`.rpm`.
- **[Publishing & Serving](Publishing-and-Serving)** — `publish`, `serve`, `push`.
- **[Consuming a Repository](Consuming-a-Repository)** — point `apt`/`dnf` at it.
- **[Rollback](Rollback)** — undo a bad publish in one command.
- **[HTTP API](HTTP-API)** — manage packages over REST.
- **[FAQ](FAQ)** — why not Nexus/aptly/nfpm? is it production-ready?

## Deeper

- Architecture & design: [`docs/DESIGN.md`](https://github.com/artifactx-rs/artifactx/blob/main/docs/DESIGN.md)
- Decisions (ADRs): [`docs/adr/`](https://github.com/artifactx-rs/artifactx/tree/main/docs/adr)
- Positioning: [`COMPETITORS.md`](https://github.com/artifactx-rs/artifactx/blob/main/COMPETITORS.md)
- Roadmap: [Project board](https://github.com/orgs/artifactx-rs/projects/1)

> ArtifactX is alpha. The core flow is verified end-to-end against real `apt-get`
> and `dnf`. See the [FAQ](FAQ) for what's production-ready and what isn't.
