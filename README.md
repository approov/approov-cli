<h1><img src=".github/assets/cli-header.svg" width="100%" alt="Approov CLI"></h1>

Register apps, inspect devices and manage Approov policies and secrets from your terminal.

[**Download <!--VERSION-->3.7.1<!--/VERSION-->**](https://github.com/approov/approov-cli/releases/latest) · [Verify](#verify-your-download) · [Commands](https://docs.approov.io/cli-tool-reference/) · [Support](#support)

## Install

<a id="macos"></a>
<a id="linux"></a>

### <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/macos-dark.svg"><img src=".github/assets/macos-light.svg" width="20" height="20" alt=""></picture> macOS &nbsp; <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/linux-dark.svg"><img src=".github/assets/linux-light.svg" width="20" height="20" alt=""></picture> Linux

Install with **Homebrew** on macOS (Apple silicon or Intel) or Linux (x86-64).

```bash
brew tap approov/cli
brew install approov
```

<details>
<summary>If Homebrew reports an untrusted tap</summary>

If you trust the [Approov tap](https://github.com/approov/homebrew-cli), authorise it once and retry.

```bash
brew trust approov/cli
brew install approov
```

</details>

<details>
<summary><strong>macOS</strong> · Install without Homebrew</summary>

[Download the universal installer](https://github.com/approov/approov-cli/releases/download/v3.7.1/approov-3.7.1-darwin-universal.pkg), [verify it](#verify-your-download) and open the package. The signed and notarised installer puts `approov` in `/usr/local/bin`.

For a terminal install, run this from the download folder.

```bash
sudo installer -pkg approov-3.7.1-darwin-universal.pkg -target /
```

Prefer the standalone binary? [Download the Mac archive](https://github.com/approov/approov-cli/releases/download/v3.7.1/approov-3.7.1-darwin-universal.tar.gz), verify it and run these commands.

```bash
tar -xzf approov-3.7.1-darwin-universal.tar.gz
sudo install -m 0755 approov /usr/local/bin/approov
```

</details>

<details>
<summary><strong>Linux</strong> · Install a DEB, RPM or tarball</summary>

Choose the package for your distribution. [Verify the download](#verify-your-download), then run the matching command in your download folder. All Linux builds require x86-64 (amd64).

**Debian or Ubuntu** · [Download DEB](https://github.com/approov/approov-cli/releases/download/v3.7.1/approov-3.7.1-linux-amd64.deb)

```bash
sudo dpkg -i approov-3.7.1-linux-amd64.deb
```

**Fedora, RHEL or SUSE** · [Download RPM](https://github.com/approov/approov-cli/releases/download/v3.7.1/approov-3.7.1-linux-amd64.rpm)

```bash
sudo rpm -Uvh approov-3.7.1-linux-amd64.rpm
```

**Other distributions** · [Download tarball](https://github.com/approov/approov-cli/releases/download/v3.7.1/approov-3.7.1-linux-amd64.tar.gz)

```bash
tar -xzf approov-3.7.1-linux-amd64.tar.gz
sudo install -m 0755 approov /usr/local/bin/approov
```

</details>

<a id="windows"></a>

### <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/windows-dark.svg"><img src=".github/assets/windows-light.svg" width="20" height="20" alt=""></picture> Windows

[**Download the Windows x64 installer**](https://github.com/approov/approov-cli/releases/download/v3.7.1/approov-3.7.1-windows-amd64.msi), [verify it](#verify-your-download) and run the MSI as an administrator. It adds `approov` to `PATH` for all users. **Open a new terminal** when it finishes.

Without administrator rights, use **Scoop** to install just for your account.

```powershell
scoop bucket add approov https://github.com/approov/scoop-approov
scoop install approov
```

To install the same MSI for all users from a terminal, use **WinGet**. Windows asks for administrator approval.

```powershell
winget install --id Approov.CLI --exact
```

<details>
<summary>Portable ZIP, silent installation and troubleshooting</summary>

**Portable install** · [Download the Windows ZIP](https://github.com/approov/approov-cli/releases/download/v3.7.1/approov-3.7.1-windows-amd64.zip) and verify it. Extract `approov.exe` to a folder on your user `PATH`.

**Silent install** · From an administrator PowerShell window in the download folder, run the command below. The default folder is `%ProgramFiles%\Approov`.

```powershell
msiexec /i approov-3.7.1-windows-amd64.msi /qn /l*v approov-install.log
```

To choose another folder, add `INSTALLFOLDER="C:\Tools\Approov"` after the MSI filename. The installer updates `PATH` to match.

If a new terminal still cannot find `approov`, sign out and back in. If installation failed, check `approov-install.log` or [contact support](#support).

</details>

## First steps

Run the CLI without arguments to see the installed version and available commands.

```sh
approov
```

To connect your account, run the `approov init` command from your **Approov Onboarding** email. [Select a role](https://docs.approov.io/getting-started/cli-installation/#verify-cli-access), then check which account and role are active.

```sh
approov whoami
```

## Verify your download

Keep the original filename. Save [SHA256SUMS](https://github.com/approov/approov-cli/releases/download/v3.7.1/SHA256SUMS) and [SHA256SUMS.asc](https://github.com/approov/approov-cli/releases/download/v3.7.1/SHA256SUMS.asc) beside your download. For an older version, use both files from [that release](https://github.com/approov/approov-cli/releases).

<details>
<summary><strong>1. Authenticate the checksum file</strong> · All platforms</summary>

From the download folder, use GnuPG to import the Approov Releases key and check the signature.

```sh
gpg --keyserver hkps://keys.openpgp.org --recv-keys C771F0E002E89F5BAB8AB977BD92D991C53ACA91
gpg --verify --with-fingerprint SHA256SUMS.asc SHA256SUMS
```

Look for **Good signature** from `Approov Releases <support@approov.io>`. Confirm the **primary key fingerprint** matches all 40 characters below. The signing subkey can change.

```text
C771 F0E0 02E8 9F5B AB8A  B977 BD92 D991 C53A CA91
```

A key certification warning means GnuPG has not established trust in the key owner. Check the fingerprint even if you see a good signature.

If the keyserver is unavailable, try `hkps://keyserver.ubuntu.com`.

**Optional Linux check** · Each package also has its own signature. To verify a DEB directly, download its [signature](https://github.com/approov/approov-cli/releases/download/v3.7.1/approov-3.7.1-linux-amd64.deb.asc) and check the same primary fingerprint.

```bash
gpg --verify approov-3.7.1-linux-amd64.deb.asc approov-3.7.1-linux-amd64.deb
```

</details>

<details>
<summary><strong>2. Check your file</strong> · macOS, Linux or Windows</summary>

Run the command for your system in the same folder. On macOS and Linux, look for your **exact filename** followed by `OK`.

**macOS**

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing
```

**Linux**

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

**Windows PowerShell** · For a ZIP download, replace `.msi` with `.zip`. Compare the entire hash with the entry for that filename in `SHA256SUMS`, ignoring letter case.

```powershell
(Get-FileHash .\approov-3.7.1-windows-amd64.msi -Algorithm SHA256).Hash
Get-Content .\SHA256SUMS
```

**Publisher signature on macOS** · Check the installer package in Terminal.

```bash
pkgutil --check-signature approov-3.7.1-darwin-universal.pkg
```

Look for `Notarization: trusted by the Apple notary service` and `Developer ID Installer: Approov Limited (653V7L98XW)`. To see the certificate without Terminal, open the package from Finder and click the lock icon in the installer window.

For the standalone binary, extract the archive and check `approov`.

```bash
codesign --verify --strict --verbose=2 approov
codesign -dv --verbose=2 approov
```

Look for `valid on disk` and `Developer ID Application: Approov Limited (653V7L98XW)`.

**Publisher signature on Windows** · Open **Properties → Digital Signatures** for the MSI or the extracted `approov.exe`. The publisher is **Approov Limited**.

</details>

If a signature, fingerprint, publisher or checksum fails to match, stop and [contact support](#support) before installing.

<a id="upgrading"></a>
<a id="uninstalling"></a>

## Upgrade or uninstall

<details>
<summary><strong>Upgrade</strong> with the same method you used to install</summary>

- **Homebrew** · `brew upgrade approov`
- **Scoop** · `scoop update approov`
- **WinGet** · `winget upgrade --id Approov.CLI --exact`
- **Installer or Linux package** · [Install the latest version](#install) over the existing one.
- **ZIP or tarball** · Replace the executable with the new one.

</details>

<details>
<summary><strong>Uninstall</strong> by package or installer type</summary>

- **Homebrew** · `brew uninstall approov`
- **Scoop** · `scoop uninstall approov`
- **WinGet** · `winget uninstall --id Approov.CLI --exact`
- **Windows MSI** · Open **Settings → Apps → Installed apps** and uninstall Approov.
- **Windows ZIP** · Delete `approov.exe` and remove its folder from `PATH` if you added it.
- **Debian or Ubuntu** · `sudo apt remove approov`
- **Fedora, RHEL or SUSE** · `sudo rpm -e approov`
- **macOS package or tarball, Linux tarball** · `sudo rm /usr/local/bin/approov`

</details>

## Support

Email [support@approov.io](mailto:support@approov.io) for help or to report a bug. Include your OS, processor architecture, CLI version and the command that failed. For download problems, include the filename. Remove secrets, tokens and onboarding codes from commands and logs before sharing them.
