<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/goze-dark.png">
    <img src="images/goze.png" alt="Goze" width="186">
  </picture>
  <h1 align="center">Make Claude more affordable.</h1>
  <p align="center">Use your existing proxy. No extra VPS needed.</p>
  <p><a href="#download-status"><strong>Download for Windows</strong></a></p>
  <p>The Windows x64 beta is in testing. Downloads are not available yet.</p>
</div>

<p align="center">
  <img src="images/workspace.png" alt="Goze beta workspace with a sample project environment" width="100%">
</p>

## Quick start

Goze sets up a local Linux workspace on Windows. Bring your own proxy and an account with access to Claude Code.

1. **Install Goze.** Once the beta is released, download the Windows x64 installer.
2. **Connect.** Import a proxy configuration, select a node and run the connection check.
3. **Open a project.** Start a Claude terminal and sign in. Changes to an open local folder affect its files.

## Download status

**The current beta is v0.5.1-beta.1. No public installer is available yet.** Once published, open Releases in the `goze0830/Goze` repository on GitHub. Look for the `v0.5.1-beta.1` tag marked **Pre-release** and download the Windows x64 installer, checksums and third-party materials there.

Use `Goze-0.5.1-beta.1-Setup-x64.exe` to install Goze. The app downloads and verifies `Goze-0.5.1-beta.1-Update-x64.zip` for in-app updates. Do not extract the archive over your installation.

<details>
<summary>System requirements, verification and installation</summary>

1. Use Windows 10 22H2 or later on x64 with WebView2 Runtime, hardware virtualization and Windows Hypervisor Platform. Allow space for the virtual disk and projects.
2. Open PowerShell in your download folder. Replace the example filename below. Compare the entire hash with the entry in the same release’s `SHA256SUMS.txt`. Stop if the checksum differs or the publisher signature is invalid.

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath .\Goze-0.5.1-beta.1-Setup-x64.exe
   Get-AuthenticodeSignature -LiteralPath .\Goze-0.5.1-beta.1-Setup-x64.exe
   ```

3. Confirm the installation and storage locations. Select and test your proxy. Import a pristine Debian 13 image if you have one. Goze verifies its SHA-512 digest. Otherwise, allow about 325 MiB for the image plus additional downloads for tools.
4. Wait for initial checks to finish before opening a project, terminal or browser. Restore your proxy before resuming interrupted work. Back up important files before uninstalling and choose the option to keep data for a reinstall.

<img src="images/setup.png" alt="Goze setup wizard with a sample drive" width="690">

*Offscreen rendering of the installer with a sample drive. Your settings may differ.*

</details>

<details>
<summary>Updates and data</summary>

The suffixes `dev`, `alpha` and `beta` identify development, internal testing and beta builds. A stable version such as `v0.5.1` has no suffix. Expanding beta access leaves the build unchanged. Stable builds are released separately. Windows may show an internal number in its app list. Use the public version shown in Goze settings when reporting issues.

Managed updates do not require a user account. A check sends a random device key, platform and version. The service keeps a derived identifier, group, version and delivery status. It does not need your chats, project contents or proxy credentials. Browsing, online tools and email communicate with their respective services.

Mandatory offers must be applied before continuing. During a service outage, a previously verified local build may start if the last accepted policy permits it, its files pass verification and it has not been withdrawn. Initial verification and pending mandatory upgrades may require connectivity.

</details>

---

Goze is proprietary software. This repository contains product and release information. Goze’s proprietary source code is private. Third-party components retain their respective licenses.

[简体中文](README.md) · [Changelog](CHANGELOG.md) · [Third-party software](THIRD-PARTY.md)
