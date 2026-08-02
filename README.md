# Approov CLI

Official signed downloads for the **Approov CLI** — the command-line tool for managing your Approov
account, apps, devices, policies and secrets.

[![Latest release](https://img.shields.io/github/v/release/approov/approov-cli?label=latest&sort=semver)](https://github.com/approov/approov-cli/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/approov/approov-cli/total?label=downloads)](https://github.com/approov/approov-cli/releases)

> This repository contains **release downloads only** — no source code. Every binary published here is
> signed, and every release ships checksums with a detached PGP signature so you can verify what you
> downloaded before you run it.

---

## Contents

- [Install](#install)
  - [macOS](#macos)
  - [Windows](#windows)
  - [Linux](#linux)
- [Verify your download](#verify-your-download)
- [First steps](#first-steps)
- [Upgrading](#upgrading)
- [Uninstalling](#uninstalling)
- [Support](#support)

---

## Install

The badge above always shows the current version, and every command below resolves it for you —
nothing to substitute by hand.

**macOS / Linux** — run this once per shell, then paste any command from this page:

```bash
VERSION=$(curl -fsSL https://api.github.com/repos/approov/approov-cli/releases/latest \
  | sed -n 's/.*"tag_name": *"v\([^"]*\)".*/\1/p')
echo "latest is $VERSION"
```

**Windows (PowerShell)**:

```powershell
$Version = (Invoke-RestMethod https://api.github.com/repos/approov/approov-cli/releases/latest).tag_name -replace '^v',''
"latest is $Version"
```

To pin a specific version instead, set it yourself — `VERSION=3.6.1` or `$Version = "3.6.1"` —
and every command still works. Browse all versions on the
[releases page](https://github.com/approov/approov-cli/releases).

> Both the badge and the commands above resolve the latest **stable** release; pre-releases are
> skipped. If the version comes back empty, there is no stable release yet — use the
> [releases page](https://github.com/approov/approov-cli/releases) directly.

### macOS

Universal build — one download works on both Apple silicon (arm64) and Intel (amd64) Macs.

<!-- PLACEHOLDER: the tap is not yet serving from this repo. approov/homebrew-cli#12 must merge
     first, and approov-cli must be public. Until then `brew install` fails. -->

**Homebrew** *(coming soon)*

```bash
brew tap approov/cli
brew install approov
```

Upgrade later with `brew upgrade approov`. Works on macOS and on Linux.

**Installer package (recommended today)**

Download `approov-<VERSION>-darwin-universal.pkg` from the
[latest release](https://github.com/approov/approov-cli/releases/latest) and double-click it. The CLI is
installed to `/usr/local/bin/approov`.

Or from the terminal:

```bash
curl -fL -o approov.pkg \
  "https://github.com/approov/approov-cli/releases/download/v${VERSION}/approov-${VERSION}-darwin-universal.pkg"
sudo installer -pkg approov.pkg -target /
```

**Bare binary**

If you would rather place the binary yourself:

```bash
curl -fL -o approov.tar.gz \
  "https://github.com/approov/approov-cli/releases/download/v${VERSION}/approov-${VERSION}-darwin-universal.tar.gz"
tar -xzf approov.tar.gz
sudo mv approov /usr/local/bin/
```

<!-- PLACEHOLDER: the .pkg is not yet signed/notarised — the Developer ID Installer certificate is not
     on the build runner. Until it is, macOS WILL warn on install. Do not publish this README publicly
     with the reassuring Gatekeeper wording below until the signed pkg actually ships. -->

> **Note on Gatekeeper.** Once the installer package is signed and notarised by Approov, macOS installs
> it without warnings. If you download the bare binary with a browser rather than `curl`, macOS may
> quarantine it; clear the flag with `xattr -d com.apple.quarantine ./approov`.

### Windows

**Setup wizard (recommended)**

Download `approov-<VERSION>-windows-amd64-setup.exe` from the
[latest release](https://github.com/approov/approov-cli/releases/latest) and double-click it.

This is a **graphical installer** — it opens a normal setup wizard where you can choose the
install location and tick **"Add to system PATH"** so `approov` works from any terminal. It
registers an entry in *Apps & features* and installs an uninstaller. Requires administrator
rights, as it installs for all users.

```powershell
Invoke-WebRequest -Uri "https://github.com/approov/approov-cli/releases/download/v$Version/approov-$Version-windows-amd64-setup.exe" -OutFile approov-setup.exe
.\approov-setup.exe
```

It also supports an unattended install, which selects every component including the PATH entry:

```powershell
.\approov-setup.exe /S
```

Uninstall from *Apps & features*, or run `uninstall.exe` from the install directory.

**MSI installer (for automated deployment)**

Download `approov-<VERSION>-windows-amd64.msi` from the
[latest release](https://github.com/approov/approov-cli/releases/latest) and double-click it.
It installs `approov.exe` to `%ProgramFiles%\Approov`, registers an entry in *Apps & features*
so it can be upgraded and uninstalled cleanly, and replaces any previously installed version.

The MSI has **no user interface** — no wizard, no options page and no directory picker. It is
intended for scripted and managed deployment (winget, Intune, Group Policy); if you want to
click through an installer, use the setup wizard above. It installs for all users, so run it
from an **elevated** prompt.

Or silently, from an elevated prompt:

```powershell
Invoke-WebRequest -Uri "https://github.com/approov/approov-cli/releases/download/v$Version/approov-$Version-windows-amd64.msi" -OutFile approov.msi
msiexec /i approov.msi /qn
```

**Choosing a different install location.** Pass `INSTALLDIR` to override the default
`%ProgramFiles%\Approov`:

```powershell
msiexec /i approov.msi INSTALLDIR="C:\Tools\Approov" /qn
```

Use a path with no spaces, or quote it as above. The override must be given on the command
line from an elevated prompt — the installer has no UI in which to choose a location.

**Logging a failed install.** If the install does not behave as expected, capture a verbose
log and send it to [support@approov.io](mailto:support@approov.io):

```powershell
msiexec /i approov.msi /qn /l*v approov-install.log
```

The MSI does not modify `PATH` (the setup wizard does). After installing, add the install
directory yourself so `approov` works from any shell:

```powershell
[Environment]::SetEnvironmentVariable(
  "Path",
  [Environment]::GetEnvironmentVariable("Path", "Machine") + ";$env:ProgramFiles\Approov",
  "Machine")
```

Uninstall from *Apps & features*, or with `msiexec /x approov.msi /qn`.

**Manual install (zip)**

If you would rather not use the installer, download
`approov-<VERSION>-windows-amd64.zip`, unzip it, and place `approov.exe` somewhere on your
`PATH`.

```powershell
Invoke-WebRequest -Uri "https://github.com/approov/approov-cli/releases/download/v$Version/approov-$Version-windows-amd64.zip" -OutFile approov.zip
Expand-Archive approov.zip -DestinationPath "$env:LOCALAPPDATA\Approov"
# add "$env:LOCALAPPDATA\Approov" to your PATH
```

The setup wizard, the MSI and the `approov.exe` inside them are all signed with an Extended
Validation (EV) code-signing certificate, so Windows SmartScreen accepts them without a
reputation warning. All three carry the identical signed executable.

**Package managers — coming soon**

<!-- PLACEHOLDER: neither is live. winget needs the manifest merged into microsoft/winget-pkgs;
     Scoop needs approov/scoop-approov flipped public (Scoop clones buckets anonymously). -->

Once published, the CLI will also be installable with **winget**, which uses the MSI and so
installs system-wide with an *Apps & features* entry:

```powershell
winget install Approov.CLI
# or, once the moniker is live:
winget install approov
```

…or with **Scoop**, which installs per-user under `~/scoop` with **no administrator rights and
no UAC prompt**, and puts `approov` on your `PATH` automatically — the better choice on a
machine where you cannot elevate:

```powershell
scoop bucket add approov https://github.com/approov/scoop-approov
scoop install approov
```

Upgrade later with `scoop update approov`.

### Linux

**Tarball (any distribution)**

```bash
curl -fL -o approov.tar.gz \
  "https://github.com/approov/approov-cli/releases/download/v${VERSION}/approov-${VERSION}-linux-amd64.tar.gz"
tar -xzf approov.tar.gz
sudo install -m 0755 approov /usr/local/bin/approov
```

**Debian / Ubuntu (`.deb`)**

```bash
curl -fL -o approov.deb \
  "https://github.com/approov/approov-cli/releases/download/v${VERSION}/approov-${VERSION}-linux-amd64.deb"
sudo dpkg -i approov.deb
```

**RHEL / Fedora / SUSE (`.rpm`)**

```bash
curl -fL -o approov.rpm \
  "https://github.com/approov/approov-cli/releases/download/v${VERSION}/approov-${VERSION}-linux-amd64.rpm"
sudo rpm -i approov.rpm
```

Packages currently target **x86_64 / amd64**. arm64 builds are planned.

<!-- PLACEHOLDER: apt and dnf repositories with signed metadata are planned so that upgrades arrive
     through the normal package manager. Until then the .deb/.rpm must be downloaded per release. -->

<!-- PLACEHOLDER: same gating as macOS — the tap must serve from this repo first. -->

**Homebrew** *(coming soon)*

Homebrew runs on Linux too, and the formula covers it:

```bash
brew tap approov/cli
brew install approov
```

**Package repositories — coming soon**

Signed `apt` and `dnf` repositories are planned, so that upgrades arrive through your normal package
manager rather than a manual download.

---

## Verify your download

Every release includes `SHA256SUMS` covering all assets, plus `SHA256SUMS.asc`, a detached PGP signature
over that file. Verifying is strongly recommended, and takes a few seconds.

**1. Check the checksum**

```bash
BASE="https://github.com/approov/approov-cli/releases/download/v${VERSION}"   # VERSION resolved above
curl -fLO "${BASE}/SHA256SUMS"
sha256sum -c SHA256SUMS --ignore-missing
```

On macOS use `shasum -a 256 -c SHA256SUMS --ignore-missing`.

**2. Check the PGP signature**

```bash
curl -fLO "${BASE}/SHA256SUMS.asc"
gpg --verify SHA256SUMS.asc SHA256SUMS
```

A good signature confirms the checksum file came from Approov and was not modified in transit.

Individual Linux artifacts also ship their own `.asc` detached signature, verifiable the same way:

```bash
gpg --verify approov-${VERSION}-linux-amd64.tar.gz.asc approov-${VERSION}-linux-amd64.tar.gz
```

<!-- PLACEHOLDER: publish the Approov signing key fingerprint and a keyserver / URL to fetch it from,
     then document `gpg --recv-keys <FINGERPRINT>` here. Verification instructions are incomplete
     without a trustworthy way to obtain the public key. -->

> **Getting the Approov public key.** The public key used for these signatures, and its fingerprint,
> will be published here. Until then, contact [support@approov.io](mailto:support@approov.io) if you
> need to verify signatures.

---

## First steps

Confirm the install and check the version:

```bash
approov --version
approov --help
```

<!-- PLACEHOLDER: confirm the canonical CLI reference URL on approov.io and link it directly. -->

Full usage documentation, including account setup and every subcommand, lives in the
[Approov documentation](https://approov.io/docs/).

---

## Upgrading

If you installed with a package manager, upgrade through it:

```bash
brew upgrade approov          # macOS / Linux
```
```powershell
winget upgrade Approov.CLI    # Windows, system-wide
scoop update approov          # Windows, per-user
```

Otherwise install the newer version the same way you installed the current one — packages and
installers upgrade in place. To see what you are running:

```bash
approov --version
```

---

## Uninstalling

If you installed with a package manager, remove it the same way:

```bash
brew uninstall approov        # macOS / Linux
```
```powershell
winget uninstall Approov.CLI  # Windows, system-wide
scoop uninstall approov       # Windows, per-user
```

Otherwise:

**macOS**

```bash
sudo rm /usr/local/bin/approov
```

**Windows** — if you used the setup wizard or the MSI, uninstall from *Apps & features*. If you
used the zip, delete `approov.exe` and remove its directory from your `PATH`.

**Linux**

```bash
sudo apt remove approov     # if installed from .deb
sudo rpm -e approov         # if installed from .rpm
sudo rm /usr/local/bin/approov   # if installed from the tarball
```

---

## Support

Questions, problems, or something that looks wrong with a download?

**[support@approov.io](mailto:support@approov.io)**

Please include your operating system and architecture, the CLI version (`approov --version`), the exact
command you ran, and the full output. If the problem is with a download or a signature check, tell us
which release and which asset.

Issues are disabled on this repository — it holds published downloads only, so
[support@approov.io](mailto:support@approov.io) is the right route for everything, including bug reports.

More about Approov: [approov.io](https://approov.io) · [documentation](https://approov.io/docs/)
