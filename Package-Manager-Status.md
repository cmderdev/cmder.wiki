# 📦 Package Manager Status

Cmder can be installed through the package managers below. The [latest GitHub release](https://github.com/cmderdev/cmder/releases) remains the source of truth for release assets, checksums, and portable archives.

> **TODO/TBA links:** Links marked `TBA` are placeholders for package registry pages or manifest locations that should be replaced with the final public URLs once each package listing is published. Planning and coordination belong in [cmderdev/cmder#3094](https://github.com/cmderdev/cmder/issues/3094), not on this wiki page.

## ✅ Quick Install

| Package manager | Full Cmder | Mini Cmder | Package page |
| --- | --- | --- | --- |
| [🪟 WinGet](https://learn.microsoft.com/en-us/windows/package-manager/winget/) | [`winget install Cmder.Cmder`](https://github.com/microsoft/winget-pkgs/tree/master/manifests/c/Cmder/Cmder) | [`winget install Cmder.CmderMini`](https://github.com/microsoft/winget-pkgs/tree/master/manifests/c/Cmder/CmderMini) | [WinGet manifests](https://github.com/microsoft/winget-pkgs/tree/master/manifests/c/Cmder) |
| [🍫 Chocolatey](https://community.chocolatey.org/) | [`choco install cmder`](https://community.chocolatey.org/packages/Cmder) | [`choco install cmdermini`](https://community.chocolatey.org/packages/cmdermini) | [Chocolatey packages](https://community.chocolatey.org/packages?q=cmder) |
| [🥄 Scoop](https://scoop.sh/) | [`scoop install cmder-full`](https://github.com/ScoopInstaller/Main/blob/master/bucket/cmder-full.json) | [`scoop install cmder`](https://github.com/ScoopInstaller/Main/blob/master/bucket/cmder.json) | [Scoop Main bucket](https://github.com/ScoopInstaller/Main) |

> **TODO/TBA links:** If a command links to a `TBA` page or a manifest path that does not exist yet, replace it with the registry's live package page after publication. The table should always point users to installable package entries.

## 🪟 WinGet

WinGet packages are published from Cmder release archives:

| Package | Command | Release asset | Manifest |
| --- | --- | --- | --- |
| [Cmder full](https://github.com/microsoft/winget-pkgs/tree/master/manifests/c/Cmder/Cmder) | [`winget install Cmder.Cmder`](https://learn.microsoft.com/en-us/windows/package-manager/winget/install) | [`cmder.zip`](https://github.com/cmderdev/cmder/releases) | [TBA: `Cmder.Cmder`](https://github.com/microsoft/winget-pkgs/tree/master/manifests/c/Cmder/Cmder) |
| [Cmder mini](https://github.com/microsoft/winget-pkgs/tree/master/manifests/c/Cmder/CmderMini) | [`winget install Cmder.CmderMini`](https://learn.microsoft.com/en-us/windows/package-manager/winget/install) | [`cmder_mini.zip`](https://github.com/cmderdev/cmder/releases) | [TBA: `Cmder.CmderMini`](https://github.com/microsoft/winget-pkgs/tree/master/manifests/c/Cmder/CmderMini) |

> **TODO/TBA links:** Replace the `TBA` manifest links with the accepted `microsoft/winget-pkgs` manifest folders after the WinGet submissions are merged. Keep this section focused on user installation commands and package identity.

## 🍫 Chocolatey

Chocolatey packages provide the standard Cmder and mini variants:

| Package | Command | Package page | Source |
| --- | --- | --- | --- |
| [Cmder full](https://community.chocolatey.org/packages/Cmder) | [`choco install cmder`](https://community.chocolatey.org/packages/Cmder) | [Chocolatey `Cmder`](https://community.chocolatey.org/packages/Cmder) | [TBA: package source](https://github.com/cmderdev/cmder) |
| [Cmder mini](https://community.chocolatey.org/packages/cmdermini) | [`choco install cmdermini`](https://community.chocolatey.org/packages/cmdermini) | [Chocolatey `cmdermini`](https://community.chocolatey.org/packages/cmdermini) | [TBA: package source](https://github.com/cmderdev/cmder) |

> **TODO/TBA links:** Replace the `TBA` source links with the final Chocolatey package source repository or folder once package ownership/source layout is settled. End users should only need the package pages and commands here.

## 🥄 Scoop

Scoop packages are available from the main Scoop bucket:

| Package | Command | Manifest | Bucket |
| --- | --- | --- | --- |
| [Cmder full](https://github.com/ScoopInstaller/Main/blob/master/bucket/cmder-full.json) | [`scoop install cmder-full`](https://github.com/ScoopInstaller/Main/blob/master/bucket/cmder-full.json) | [`cmder-full.json`](https://github.com/ScoopInstaller/Main/blob/master/bucket/cmder-full.json) | [ScoopInstaller/Main](https://github.com/ScoopInstaller/Main) |
| [Cmder mini](https://github.com/ScoopInstaller/Main/blob/master/bucket/cmder.json) | [`scoop install cmder`](https://github.com/ScoopInstaller/Main/blob/master/bucket/cmder.json) | [`cmder.json`](https://github.com/ScoopInstaller/Main/blob/master/bucket/cmder.json) | [ScoopInstaller/Main](https://github.com/ScoopInstaller/Main) |

> **TODO/TBA links:** If Cmder ever publishes an additional official Scoop bucket, add it here as an install option and keep the `ScoopInstaller/Main` links for users who prefer the default bucket.

## 🔎 Choosing A Package

| Need | Recommended package |
| --- | --- |
| [Full Cmder experience with bundled Git for Windows](https://github.com/cmderdev/cmder/releases) | [Cmder full](https://github.com/cmderdev/cmder/releases) |
| [Smaller Cmder install without bundled Git](https://github.com/cmderdev/cmder/releases) | [Cmder mini](https://github.com/cmderdev/cmder/releases) |
| [Windows' built-in package-manager workflow](https://learn.microsoft.com/en-us/windows/package-manager/winget/) | [WinGet](https://learn.microsoft.com/en-us/windows/package-manager/winget/) |
| [Scripted Windows software management](https://community.chocolatey.org/) | [Chocolatey](https://community.chocolatey.org/) |
| [Lightweight portable app management](https://scoop.sh/) | [Scoop](https://scoop.sh/) |

> **TODO/TBA links:** Keep recommendation links pointed at stable user-facing documentation. If a package-manager registry adds a better product page later, update the link target without adding coordination notes here.

## 🧭 Related Pages

- [📥 Releases](https://github.com/cmderdev/cmder/releases)
- [⬆️ Upgrading](Upgrading)
- [⚙️ Setting up Environment Variables](Setting-up-Environment-Variables)
- [🚀 Launch Cmder from anywhere](How-to-start-Cmder-from-anywhere)

> **TODO/TBA links:** This section should link only to finished documentation. Put open questions, ownership notes, and release-process tasks in [cmderdev/cmder#3094](https://github.com/cmderdev/cmder/issues/3094).
