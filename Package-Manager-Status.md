# Package Manager Status

This page tracks the current state of Cmder packages in Windows package managers. The canonical GitHub issue for coordinating ownership, blockers, release workflow, and community work is:

- [cmderdev/cmder#3094](https://github.com/cmderdev/cmder/issues/3094)

The official Cmder install path is still the [latest GitHub release](https://github.com/cmderdev/cmder/releases). Package-manager entries listed below may be community-maintained unless noted otherwise.

## Channel Snapshot

| Package manager | Commands | Current status | Ownership | Next action |
| --- | --- | --- | --- | --- |
| [WinGet](https://learn.microsoft.com/en-us/windows/package-manager/winget/) | [`winget search --query cmder --source winget`](https://learn.microsoft.com/en-us/windows/package-manager/winget/search) | [No default-source package is available yet](https://github.com/cmderdev/cmder/issues/2552). WinGet can use ZIP archive manifests with portable nested installers, so Cmder can start from existing release archives. | [No `microsoft/winget-pkgs` package exists yet](https://github.com/microsoft/winget-pkgs). Core team approval is needed before presenting any package as official. | Submit [full and mini manifests](https://learn.microsoft.com/en-us/windows/package-manager/package/manifest) built from [official Cmder release assets](https://github.com/cmderdev/cmder/releases). |
| [Chocolatey](https://community.chocolatey.org/) | [`choco install cmder`](https://community.chocolatey.org/packages/Cmder) or [`choco install cmdermini`](https://community.chocolatey.org/packages/cmdermini) | [Community packages exist](https://github.com/cmderdev/cmder/issues/959), but they are not owned by `cmderdev`. | Package pages currently point to [`automatic/cmder`](https://github.com/AdmiringWorm/chocolatey-packages/tree/master/automatic/cmder) and [`automatic/cmdermini`](https://github.com/AdmiringWorm/chocolatey-packages/tree/master/automatic/cmdermini); listed owners include [`AdmiringWorm`](https://github.com/AdmiringWorm) and [`dtgm`](https://github.com/dtgm). | Follow [Chocolatey's vendor guidance](https://docs.chocolatey.org/en-us/community-repository/users/software-vendor/) to request co-maintenance or transfer/coordination. |
| [Scoop](https://scoop.sh/) | [`scoop install cmder`](https://github.com/ScoopInstaller/Main/blob/master/bucket/cmder.json) or [`scoop install cmder-full`](https://github.com/ScoopInstaller/Main/blob/master/bucket/cmder-full.json) | [Community manifests exist in `ScoopInstaller/Main`](https://github.com/ScoopInstaller/Main), using official Cmder release assets and hashes. | Maintained through [Scoop's main bucket](https://github.com/ScoopInstaller/Main). | Keep Main manifests healthy through PRs, or decide whether `cmderdev` wants an additional official bucket. |

## Decisions Needed

- [ ] Decide whether each channel should be official, supported community-maintained, or explicitly unofficial-but-documented.
- [ ] Confirm WinGet package identity. Proposed starting point: `Cmder.Cmder` for full and `Cmder.CmderMini` for mini.
- [ ] Confirm whether WinGet should publish both full and mini.
- [ ] Choose who from the core team should own or co-own Chocolatey package maintenance.
- [ ] Decide whether Scoop should remain primarily in `ScoopInstaller/Main`, or whether `cmderdev` wants an additional official Scoop bucket.
- [ ] Define release workflow expectations for manifest generation, validation, submission, and documentation.

## Next Actions

### WinGet

- [ ] Generate archive/portable manifests from the official `cmder.zip` and `cmder_mini.zip` release assets.
- [ ] Validate generated manifests locally with WinGet tooling.
- [ ] Submit the manifests to [`microsoft/winget-pkgs`](https://github.com/microsoft/winget-pkgs) after package IDs and ownership wording are approved.
- [ ] Link accepted PRs back to [#3094](https://github.com/cmderdev/cmder/issues/3094).

### Chocolatey

- [ ] Contact the current package maintainers from the public package pages.
- [ ] Ask whether Cmder maintainers can be added as co-maintainers or whether ownership should be coordinated another way.
- [ ] Preserve clear package-source links so users can report Chocolatey-specific problems in the right place.
- [ ] If maintainers do not respond after the vendor-guidance waiting period, collect the contact record and ask Chocolatey site admins for help.

### Scoop

- [ ] Keep [`cmder.json`](https://github.com/ScoopInstaller/Main/blob/master/bucket/cmder.json) and [`cmder-full.json`](https://github.com/ScoopInstaller/Main/blob/master/bucket/cmder-full.json) aligned with Cmder releases.
- [ ] Decide whether documentation should endorse `ScoopInstaller/Main` as the preferred Scoop route.
- [ ] If an official bucket is desired, define ownership, release responsibilities, and migration messaging.

### Repository Release Prep

- [ ] Add or maintain package-manager templates/scripts in this repository.
- [ ] Document release-time commands and handoff steps.
- [ ] Keep registry submission and publishing manual until credentials, ownership, and policy are approved.
- [ ] Update this page whenever ownership or package availability changes.

## Related Threads

### WinGet

- [#2552](https://github.com/cmderdev/cmder/issues/2552) - active WinGet feature request.
- [#2355](https://github.com/cmderdev/cmder/issues/2355) - older WinGet pipeline request, closed as duplicate of #2552.

### Chocolatey

- [#959](https://github.com/cmderdev/cmder/issues/959) - Chocolatey ownership and community-maintained package discussion.
- [#762](https://github.com/cmderdev/cmder/issues/762) - older Chocolatey package support request redirected away from this repo.

### Scoop

- [#42](https://github.com/cmderdev/cmder/issues/42) - early Scoop/package-manager discussion.

### Installer And Updater Work

- [#1818](https://github.com/cmderdev/cmder/issues/1818) - installer/updater proposal.
- [#2729](https://github.com/cmderdev/cmder/issues/2729) - installer/MSI request.

### Implementation

- [#3095](https://github.com/cmderdev/cmder/pull/3095) - Cmder-side package-manager release prep.

## External References

- [WinGet manifest creation](https://learn.microsoft.com/en-us/windows/package-manager/package/manifest)
- [WinGet manifest submission](https://learn.microsoft.com/en-us/windows/package-manager/package/repository)
- [WinGet portable package docs](https://learn.microsoft.com/en-us/windows/package-manager/package/portable)
- [Chocolatey vendor/author package guidance](https://docs.chocolatey.org/en-us/community-repository/users/software-vendor/)
- [Chocolatey package triage process](https://docs.chocolatey.org/en-us/community-repository/users/package-triage-process/)
- [Chocolatey maintainer handover guidance](https://docs.chocolatey.org/en-us/community-repository/maintainers/package-maintainer-handover/)
