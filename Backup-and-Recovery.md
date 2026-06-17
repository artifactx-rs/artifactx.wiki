# Backup & Recovery

ArtifactX is stateless and file-based — no database, no daemon state. A repository
*is* its directory, so operations are boring: back up with `tar`, restore by
extracting, recover from a bad publish with one command.

## Metadata is derived

Everything clients download (`Packages`, `Release`/`InRelease`, `repomd.xml`, the
`*.xml.gz` streams, signatures) is **regenerated deterministically** from the
inputs. So you only need to protect the inputs:

| Inputs (back these up) | Derived (rebuilt by `arx publish`) |
| --- | --- |
| `arx.toml`, `keys/`, `apt/pool/`, `yum/**/*.rpm` | `apt/dists/`, `yum/**/repodata/` (incl. `.states/`) |

## Backup

```bash
# Minimal — inputs only (restore then `arx publish`)
tar czpf arx-backup.tgz arx.toml keys/ apt/pool/ \
  --exclude='yum/*/*/repodata' yum/

# Full — inputs + derived + rollback history (-p preserves the dist symlinks)
tar czpf arx-full.tgz arx.toml keys/ apt/ yum/
```

The **signing key** (`keys/private.asc`) cannot be regenerated — back it up
separately and encrypted (use a passphrase-encrypted key at rest). It is
git-ignored on purpose; never commit it.

## Restore

```bash
mkdir restored && cd restored
tar xzpf /path/to/arx-backup.tgz   # -p keeps perms + symlinks
arx publish                         # only needed for a minimal (inputs-only) backup
arx serve
```

## Rollback vs restore

| Situation | Tool |
| --- | --- |
| A publish went out wrong; the previous index was fine | `arx rollback` |
| A package is bad and must be withdrawn | `arx rm <name> [--version]` → `arx publish` |
| Metadata corrupt but the pool is intact | `arx publish` (rebuilds everything) |
| The repo directory/disk is lost | restore from backup |

Retained rollback states are a short-horizon safety net (newest few per target),
**not** a backup — take real backups for long-term recovery. Full details:
[`docs/OPERATIONS.md`](https://github.com/artifactx-rs/artifactx/blob/main/docs/OPERATIONS.md).
