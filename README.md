# Durlecode Scoop Bucket

Official [Scoop](https://scoop.sh) bucket for [Repo Observatory](https://github.com/Durlecode/repo-observatory) on Windows x64 (no administrator privileges required).

## Install

### Desktop app + CLI/MCP binary

```powershell
scoop bucket add durlecode https://github.com/Durlecode/scoop-bucket
scoop install durlecode/repo-observatory
```

This installs the portable Windows desktop app (`Repo Observatory` Start Menu shortcut) and shims both `repo-observatory` and `repo-observatory-cli` into your `PATH`.

### Headless CLI & MCP server only

```powershell
scoop bucket add durlecode https://github.com/Durlecode/scoop-bucket
scoop install durlecode/repo-observatory-cli
```

### Online remote companion (`repo-observatory-remote`)

```powershell
scoop bucket add durlecode https://github.com/Durlecode/scoop-bucket
scoop install durlecode/repo-observatory-remote
```

Decoupled online companion (`hosts`, zero-write `probe`, targeted `fetch --prune`, read-only GitLab/GitHub `sync`, `refresh`, and stdio MCP server) that writes `remote-snapshot.json` in `%APPDATA%\dev.durlecode.repo-observatory\` for Repo Observatory v0.8.0+ while keeping the desktop app strictly offline.

## Upgrade

```powershell
scoop update
scoop update repo-observatory
# or CLI / remote companion only:
scoop update repo-observatory-cli
scoop update repo-observatory-remote
```

## Trust & SmartScreen note

Release artifacts are built publicly on GitHub Actions from tagged commits and carry unified `SHA256SUMS.txt` checksums and GitHub Build Provenance Attestations. Windows builds are currently unsigned, so Windows SmartScreen may show a first-run prompt. Settings (`settings.json`) and observed history (`activity.json`) live in `%APPDATA%\dev.durlecode.repo-observatory\` and are preserved across upgrades.
