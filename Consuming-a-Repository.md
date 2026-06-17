# Consuming a Repository

Point a client at a repo served by `arx serve` (or any static host, e.g. GitHub
Pages). Replace `REPO_URL` with the base URL.

## Debian / Ubuntu (apt)

```bash
sudo install -d /etc/apt/keyrings
sudo curl -fsSL REPO_URL/keys/public.asc -o /etc/apt/keyrings/arx.asc
echo "deb [signed-by=/etc/apt/keyrings/arx.asc] REPO_URL/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/arx.list
sudo apt-get update            # verifies the InRelease signature
sudo apt-get install <package>
```

`stable` is the dist and `main` the component — match what you published.

## RHEL / Rocky / Fedora (dnf)

```ini
# /etc/yum.repos.d/arx.repo
[arx]
name=ArtifactX
baseurl=REPO_URL/yum/myrepo/$basearch
enabled=1
gpgcheck=0          # set to 1 only if the .rpm packages themselves are signed
repo_gpgcheck=1     # verifies repomd.xml.asc (the repo metadata signature)
gpgkey=REPO_URL/keys/public.asc
```

```bash
sudo dnf install <package>
```

> `repo_gpgcheck=1` requires importing the key; with `gpgkey=` set, run a command
> with `-y` (or `assumeyes=1` in the repo) so dnf imports it non-interactively.
