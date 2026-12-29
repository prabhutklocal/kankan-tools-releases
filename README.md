# Kankan Tools: downloads

Official downloads for Kankan Tools desktop apps. This repository contains
release files only; the source code is private.

## File Parser

Parse CSV, fixed-width, Excel, JSON and XML files with reusable templates, and
convert every record to JSON, XML, YAML or delimited text, with a full report of
any rows that could not be parsed.

**Latest version:** see [Releases](https://github.com/prabhutklocal/kankan-tools-releases/releases/latest).

| Platform | Download | Requirements |
|---|---|---|
| macOS (Apple Silicon and Intel) | [FileParser-macos-universal.dmg](https://github.com/prabhutklocal/kankan-tools-releases/releases/latest/download/FileParser-macos-universal.dmg) | macOS 10.15 or later |
| Windows (installer) | [FileParser-windows-x64-setup.exe](https://github.com/prabhutklocal/kankan-tools-releases/releases/latest/download/FileParser-windows-x64-setup.exe) | Windows 10 or later, 64-bit |
| Windows (MSI, for managed deployment) | [FileParser-windows-x64.msi](https://github.com/prabhutklocal/kankan-tools-releases/releases/latest/download/FileParser-windows-x64.msi) | Windows 10 or later, 64-bit |
| Linux (any distribution) | [FileParser-linux-x64.AppImage](https://github.com/prabhutklocal/kankan-tools-releases/releases/latest/download/FileParser-linux-x64.AppImage) | 64-bit, glibc 2.35+ (e.g. Ubuntu 22.04+) |
| Linux (Debian, Ubuntu) | [FileParser-linux-x64.deb](https://github.com/prabhutklocal/kankan-tools-releases/releases/latest/download/FileParser-linux-x64.deb) | Ubuntu 22.04+ / Debian 12+ |
| Linux (Fedora, RHEL) | [FileParser-linux-x64.rpm](https://github.com/prabhutklocal/kankan-tools-releases/releases/latest/download/FileParser-linux-x64.rpm) | Fedora 36+ / RHEL 9+ |

Command-line tool (for automation): [macOS](https://github.com/prabhutklocal/kankan-tools-releases/releases/latest/download/file-parser-cli-macos-universal.tar.gz) ·
[Windows](https://github.com/prabhutklocal/kankan-tools-releases/releases/latest/download/file-parser-cli-windows-x64.zip) ·
[Linux](https://github.com/prabhutklocal/kankan-tools-releases/releases/latest/download/file-parser-cli-linux-x64.tar.gz)

### Installing a preview build

Until code signing is in place, releases are marked **unsigned preview** and your
system will warn before the first launch:

- **macOS:** open the `.dmg` and drag File Parser to Applications. The first time,
  right-click the app and choose **Open**, then **Open** again. If macOS says the app
  "is damaged", run `xattr -dr com.apple.quarantine "/Applications/File Parser.app"`.
- **Windows:** if SmartScreen shows "Windows protected your PC", click **More info**,
  then **Run anyway**.
- **Linux:** for the AppImage, run `chmod +x FileParser-linux-x64.AppImage`, then run it.
  For packages: `sudo apt install ./FileParser-linux-x64.deb` or
  `sudo dnf install ./FileParser-linux-x64.rpm`.

### Verifying a download

Each release includes `SHA256SUMS.txt`:

```sh
sha256sum -c SHA256SUMS.txt --ignore-missing          # Linux
shasum -a 256 -c SHA256SUMS.txt --ignore-missing      # macOS
Get-FileHash .\FileParser-windows-x64-setup.exe        # Windows (PowerShell): compare with the file
```

### Previous versions and release notes

All versions and their notes are listed under [Releases](https://github.com/prabhutklocal/kankan-tools-releases/releases).
