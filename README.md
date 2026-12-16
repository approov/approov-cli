# Approov CLI

Command-line tool for managing your Approov account: apps, devices, policies and secrets.

[![Latest release](https://img.shields.io/github/v/release/approov/approov-cli?label=latest&sort=semver)](https://github.com/approov/approov-cli/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/approov/approov-cli/total?label=downloads)](https://github.com/approov/approov-cli/releases)

<p>
  <a href="#macos"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/macos-dark.svg"><img src=".github/assets/macos-light.svg" width="18" height="18" alt=""></picture> macOS</a> &nbsp;&middot;&nbsp;
  <a href="#windows"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/windows-dark.svg"><img src=".github/assets/windows-light.svg" width="18" height="18" alt=""></picture> Windows</a> &nbsp;&middot;&nbsp;
  <a href="#linux"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/linux-dark.svg"><img src=".github/assets/linux-light.svg" width="18" height="18" alt=""></picture> Linux</a>
</p>

The macOS and Windows binaries are code signed (Apple Developer ID and Authenticode). Every release
also has a `SHA256SUMS` file with a PGP signature, see [Verify your download](#verify-your-download).

## Install

The commands below install **<!--VERSION-->3.7.1<!--/VERSION-->**. For an older version, take its
number from the [releases page](https://github.com/approov/approov-cli/releases) and put it in the URL.

<a id="macos"></a>

### <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/macos-dark.svg"><img src=".github/assets/macos-light.svg" width="22" height="22" alt=""></picture> macOS

One universal build runs on both Apple silicon and Intel Macs.

**Homebrew (recommended)**

```bash
brew tap approov/cli
brew install approov
```

Upgrade with `brew upgrade approov`.

Homebrew 7 and later refuse formulae from taps you haven't trusted. If `brew install` says
*Refusing to load formula … from untrusted tap*, trust the tap once and install again:

```bash
brew trust approov/cli
```

**Installer package**

Download `approov-3.7.1-darwin-universal.pkg` from the
[latest release](https://github.com/approov/approov-cli/releases/latest) and open it. It shows the
licence terms and installs the CLI to `/usr/local/bin/approov`.

From the terminal:

```bash
curl -fL -o approov.pkg \
  "https://github.com/approov/approov-cli/releases/download/v3.7.1/approov-3.7.1-darwin-universal.pkg"
sudo installer -pkg approov.pkg -target /
```

**Binary only**

```bash
curl -fL -o approov.tar.gz \
  "https://github.com/approov/approov-cli/releases/download/v3.7.1/approov-3.7.1-darwin-universal.tar.gz"
tar -xzf approov.tar.gz
sudo mv approov /usr/local/bin/
```

The installer package is signed, notarised and stapled, so macOS installs it without warnings. If you
download the binary with a browser instead of `curl`, macOS may quarantine it. Clear that with
`xattr -d com.apple.quarantine ./approov`.

<a id="windows"></a>

### <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/windows-dark.svg"><img src=".github/assets/windows-light.svg" width="22" height="22" alt=""></picture> Windows

**MSI installer (recommended)**

Download `approov-3.7.1-windows-amd64.msi` from the
[latest release](https://github.com/approov/approov-cli/releases/latest) and run it.

It shows the licence terms, lets you pick the install folder (default `%ProgramFiles%\Approov`), adds
that folder to the system `PATH` and replaces any older version. It installs for all users, so
Windows asks for administrator approval.

```powershell
Invoke-WebRequest -Uri "https://github.com/approov/approov-cli/releases/download/v3.7.1/approov-3.7.1-windows-amd64.msi" -OutFile approov.msi
.\approov.msi
```

Open a new terminal afterwards. Terminals that were already open keep their old `PATH` and won't
find `approov`. If a new terminal still can't find it, sign out and back in.

Silent install from an elevated prompt:

```powershell
msiexec /i approov.msi /qn
```

To install somewhere else, set `INSTALLFOLDER`. The `PATH` entry follows it:

```powershell
msiexec /i approov.msi INSTALLFOLDER="C:\Tools\Approov" /qn
```

If the install fails, run it again with logging and send the log to
[support@approov.io](mailto:support@approov.io):

```powershell
msiexec /i approov.msi /qn /l*v approov-install.log
```

Uninstall from *Apps & features*, or with `msiexec /x approov.msi /qn`.

**Zip**

Download `approov-3.7.1-windows-amd64.zip`, unzip it and put `approov.exe` somewhere on your `PATH`:

```powershell
Invoke-WebRequest -Uri "https://github.com/approov/approov-cli/releases/download/v3.7.1/approov-3.7.1-windows-amd64.zip" -OutFile approov.zip
Expand-Archive approov.zip -DestinationPath "$env:LOCALAPPDATA\Approov"
# add "$env:LOCALAPPDATA\Approov" to your PATH
```

The MSI and `approov.exe` are Authenticode signed by **Approov Limited**, and the zip has the same
signed executable. You can check it under *Properties > Digital Signatures*, or with
`Get-AuthenticodeSignature .\approov.exe`.

**Scoop**

Scoop installs for your user only under `~/scoop`, with no administrator rights or UAC prompt, and
adds `approov` to your `PATH`. Use it on machines where you can't elevate:

```powershell
scoop bucket add approov https://github.com/approov/scoop-approov
scoop install approov
```

Upgrade with `scoop update approov`.

**winget** *(coming soon)*

Submitted to winget and waiting for Microsoft's approval. It uses the MSI, so it installs for all
users:

```powershell
winget install Approov.CLI
```

<a id="linux"></a>

### <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/linux-dark.svg"><img src=".github/assets/linux-light.svg" width="22" height="22" alt=""></picture> Linux

Linux packages are x86_64 / amd64 only for now. arm64 is planned.

**Homebrew**

```bash
brew tap approov/cli
brew install approov
```

On Homebrew 7 and later, run `brew trust approov/cli` first if it refuses the untrusted tap.

**Tarball (any distribution)**

```bash
curl -fL -o approov.tar.gz \
  "https://github.com/approov/approov-cli/releases/download/v3.7.1/approov-3.7.1-linux-amd64.tar.gz"
tar -xzf approov.tar.gz
sudo install -m 0755 approov /usr/local/bin/approov
```

**Debian / Ubuntu (`.deb`)**

```bash
curl -fL -o approov.deb \
  "https://github.com/approov/approov-cli/releases/download/v3.7.1/approov-3.7.1-linux-amd64.deb"
sudo dpkg -i approov.deb
```

**RHEL / Fedora / SUSE (`.rpm`)**

```bash
curl -fL -o approov.rpm \
  "https://github.com/approov/approov-cli/releases/download/v3.7.1/approov-3.7.1-linux-amd64.rpm"
sudo rpm -i approov.rpm
```

## Verify your download

Each release has `SHA256SUMS`, covering every file, and `SHA256SUMS.asc`, its PGP signature.

**1. Check the checksum**

```bash
BASE="https://github.com/approov/approov-cli/releases/download/v3.7.1"
curl -fLO "${BASE}/SHA256SUMS"
sha256sum -c SHA256SUMS --ignore-missing
```

On macOS use `shasum -a 256 -c SHA256SUMS --ignore-missing`.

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
curl -fLO "${BASE}/SHA256SUMS.asc"
gpg --verify SHA256SUMS.asc SHA256SUMS
```

You should see:

```
gpg: Good signature from "Approov Releases <support@approov.io>"
Primary key fingerprint: C771 F0E0 02E8 9F5B AB8A  B977 BD92 D991 C53A CA91
```

`gpg: WARNING: This key is not certified with a trusted signature!` next to a good signature is
normal. It only means you haven't signed the key yourself.

The Linux `.tar.gz`, `.deb` and `.rpm` files each have their own `.asc` signature too:

```bash
gpg --verify approov-3.7.1-linux-amd64.tar.gz.asc approov-3.7.1-linux-amd64.tar.gz
```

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

**Windows**: uninstall the MSI from *Apps & features*. For the zip, delete `approov.exe` and remove
its folder from your `PATH`.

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
