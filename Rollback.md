# Rollback

Every `arx publish` saves an **immutable state** and flips a symlink to it
(atomically). So you can undo a bad publish in one command.

```bash
arx history                       # list states for every target (* = current)
arx history stable                # one apt dist
arx history myrepo/x86_64         # one yum repo/arch

arx rollback stable               # flip an apt dist to its previous state
arx rollback myrepo/x86_64 --to 000002   # …or to a specific state id
```

A **target** is an apt dist (`stable`) or a yum `repo/arch` (`myrepo/x86_64`).

## How it stays safe

- `dists/<dist>` (apt) and `<arch>/repodata` (yum) are symlinks into a `.states/`
  directory of numbered, immutable states. Rolling back is a single atomic
  symlink swap — no torn reads.
- `arx gc` will **not** prune a pool file that a retained state still references,
  so a rollback can never 404. The number of retained states bounds how long a
  removed package's bytes linger.

## Semantics

Rollback restores old *metadata*. The next `arx publish` regenerates metadata from
the **current pool** — so to make a fix permanent, also `arx rm` the bad package,
then publish.
