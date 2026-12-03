# DynamicIsland Releases

Official public distribution repository for **Dynamic Island for Windows** — installers, portable builds, release history, cryptographic checksums, and automatic update manifests.

> [!NOTE]
> This repository contains **only compiled release artifacts, installers, changelogs, and update metadata**. Application source code is maintained privately.

---

## Downloads

- **Latest Release:** [GitHub Releases (`latest`)](https://github.com/jainis-Patel/DynamicIsland-Releases/releases/latest)
- **All Releases & Changelogs:** [Release History](https://github.com/jainis-Patel/DynamicIsland-Releases/releases)

### Available Release Assets

| Asset | Description |
|---|---|
| `DynamicIsland-Setup.exe` | Per-user Windows installer (`%LocalAppData%\Programs\DynamicIsland`, no admin required) |
| `DynamicIsland-Portable.zip` | Self-contained `win-x64` portable archive |
| `DynamicIsland.exe` | Standalone single-file executable |
| `release-manifest.json` | Auto-updater manifest with version, channel, and SHA-256 checksums |
| `checksums.sha256` | SHA-256 verification checksums for all binaries |

---

## System Requirements

- Windows 10 (build `19041` / 2004 or later) or Windows 11 (`x64`)
- No separate .NET runtime installation required (self-contained `.NET 8` build)

---

## Verifying Downloads (SHA-256)

After downloading `DynamicIsland-Setup.exe` or `DynamicIsland-Portable.zip`, verify its SHA-256 checksum against `checksums.sha256` or `release-manifest.json`:

```powershell
Get-FileHash .\DynamicIsland-Setup.exe -Algorithm SHA256
```

---

## Automatic Updates

Dynamic Island checks this repository's public GitHub Releases API (and `release-manifest.json` CDN fallback) without requiring any authentication or GitHub token. All downloaded packages are verified against their SHA-256 checksum before installation.
