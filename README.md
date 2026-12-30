# Approov CLI

Command-line tool for managing your Approov account: apps, devices, policies and secrets.

[![Latest release](https://img.shields.io/github/v/release/approov/approov-cli?label=latest&sort=semver)](https://github.com/approov/approov-cli/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/approov/approov-cli/total?label=downloads)](https://github.com/approov/approov-cli/releases)

The macOS and Windows builds are code signed (Apple Developer ID and Authenticode), and every
release has a PGP-signed `SHA256SUMS` file.

## Install

Install commands and downloads for each platform are in the notes of the
**[latest release](https://github.com/approov/approov-cli/releases/latest)**.

| | Package managers | Downloads |
| --- | --- | --- |
| <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/macos-dark.svg"><img src=".github/assets/macos-light.svg" width="18" height="18" alt=""></picture> **macOS** (universal) | Homebrew | `.pkg` installer, binary |
| <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/windows-dark.svg"><img src=".github/assets/windows-light.svg" width="18" height="18" alt=""></picture> **Windows** (x64) | Scoop, winget (pending approval) | `.msi` installer, `.zip` |
| <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/linux-dark.svg"><img src=".github/assets/linux-light.svg" width="18" height="18" alt=""></picture> **Linux** (x86_64) | Homebrew | `.deb`, `.rpm`, `.tar.gz` |

Older versions are on the [releases page](https://github.com/approov/approov-cli/releases).

## Verify your download

Each release has `SHA256SUMS`, covering every file, and `SHA256SUMS.asc`, its PGP signature. The
commands below fetch them from the latest release. For an older one, replace `latest/download` with
`download/v` followed by its version (`download/vX.Y.Z`).

**1. Check the checksum**

Run this in the folder you downloaded into:

```bash
curl -fLO https://github.com/approov/approov-cli/releases/latest/download/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
```

On macOS use `shasum -a 256 -c SHA256SUMS --ignore-missing`. On Windows, compare the output of
`Get-FileHash .\<file>` with the line for that file in `SHA256SUMS`.

**2. Import the Approov signing key** (first time only)

```bash
gpg --keyserver hkps://keys.openpgp.org --recv-keys C771F0E002E89F5BAB8AB977BD92D991C53ACA91
```

It is also on `hkps://keyserver.ubuntu.com`. Check you have the right key:

```bash
gpg --fingerprint C771F0E002E89F5BAB8AB977BD92D991C53ACA91
```

```
pub   rsa4096 2026-08-03 [C] [expires: 2031-08-02]
      C771 F0E0 02E8 9F5B AB8A  B977 BD92 D991 C53A CA91
uid           Approov Releases <support@approov.io>
sub   rsa4096 2026-08-03 [S] [expires: 2028-08-02]
      A30E D464 05D5 B687 7828  C1BF 118C CD57 5A44 D1E0
```

Trust the **primary** fingerprint, `C771F0E0…C53ACA91`. Releases are signed with the subkey
`A30ED464…5A44D1E0`, which we rotate from time to time. The primary stays the same. If the
fingerprint you get doesn't match, don't install anything and email
[support@approov.io](mailto:support@approov.io).

**3. Check the signature**

```bash
curl -fLO https://github.com/approov/approov-cli/releases/latest/download/SHA256SUMS.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
```

You should see:

```
gpg: Good signature from "Approov Releases <support@approov.io>"
Primary key fingerprint: C771 F0E0 02E8 9F5B AB8A  B977 BD92 D991 C53A CA91
```

`gpg: WARNING: This key is not certified with a trusted signature!` next to a good signature is
normal. It only means you haven't signed the key yourself.

The Linux `.tar.gz`, `.deb` and `.rpm` files each have their own `.asc` signature too. Verify one
with `gpg --verify <file>.asc <file>`.

**Code signatures**

The macOS installer package is signed with an Apple Developer ID, notarised and stapled. Check it
with `pkgutil --check-signature <file>.pkg`. The Windows MSI and `approov.exe` are Authenticode
signed by **Approov Limited**. Check them under *Properties > Digital Signatures*, or with
`Get-AuthenticodeSignature .\approov.exe`.

## First steps

Run `approov` with no arguments to check the install. It prints the version, then the list of
commands.

```bash
approov
```

For account setup and every command, see the [Approov documentation](https://approov.io/docs/).

## Upgrading

Upgrade through the package manager you installed with:

```bash
brew upgrade approov          # macOS / Linux
```
```powershell
scoop update approov          # Windows, per-user
winget upgrade Approov.CLI    # Windows, system-wide (once live on winget)
```

Otherwise install the new version the same way as before. Packages and installers upgrade in place.

## Uninstalling

With a package manager:

```bash
brew uninstall approov        # macOS / Linux
```
```powershell
scoop uninstall approov       # Windows, per-user
winget uninstall Approov.CLI  # Windows, system-wide (once live on winget)
```

Otherwise:

**macOS**

```bash
sudo rm /usr/local/bin/approov
```

**Windows**: uninstall the MSI from *Apps & features*, or with `msiexec /x approov.msi /qn`. For
the zip, delete `approov.exe` and remove its folder from your `PATH`.

**Linux**

```bash
sudo apt remove approov          # .deb
sudo rpm -e approov              # .rpm
sudo rm /usr/local/bin/approov   # tarball
```

## Support

Email [support@approov.io](mailto:support@approov.io). Issues are turned off on this repository, so
that includes bug reports.

Please include your OS and architecture, the CLI version (the first line `approov` prints), the
command you ran and its full output. For a download or signature problem, tell us the release and
file name.

[approov.io](https://approov.io) · [Documentation](https://approov.io/docs/)
