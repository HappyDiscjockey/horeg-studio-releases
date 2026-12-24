# HOREG STUDIO — Release Binaries

This repository contains release binaries for **HOREG STUDIO**, a proprietary
multi-platform DAW for Windows, macOS, Linux, Android, and iOS.

**No source code is distributed here.** HOREG STUDIO is proprietary software;
see [LICENSE](LICENSE). Source code is not published.

## Download

- Product page and signed update feed: https://happydiscjockey.my.id/downloads
- Latest release assets: https://github.com/HappyDiscjockey/horeg-studio-releases/releases/latest

Each release publishes:

| Platform | Typical asset |
|---|---|
| Windows (x86_64) | `horeg-studio-v<version>-windows-x86_64-setup.exe` |
| macOS (arm64) | `horeg-studio-v<version>-macos-arm64.tar.gz` |
| Linux (x86_64) | `horeg-studio-v<version>-linux-x86_64.run` |
| Android (arm) | `horeg-studio-android-<version>-arm.apk` |
| iOS | `horeg-studio-ios-<version>.ipa` |

`SHA256SUMS` accompanies every release.

## Verify your download

Linux/macOS:

```sh
sha256sum -c SHA256SUMS
```

Windows (PowerShell):

```powershell
Get-FileHash -Algorithm SHA256 .\horeg-studio-v0.9.9-windows-x86_64-setup.exe
```

Compare with the matching line in `SHA256SUMS`. The signed update feed
(`https://happydiscjockey.my.id/updates.json`) lists the same size and
`sha256:` digest for each asset.

## License

HOREG STUDIO is proprietary software. All rights reserved. Nothing in the
LICENSE grants any right in the source code, and no source code is published.
See [LICENSE](LICENSE).
