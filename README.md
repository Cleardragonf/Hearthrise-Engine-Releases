# Hearthrise Engine — Windows Downloads

This public repository distributes **compiled Hearthrise Engine installers**. The Hearthrise game source remains in a separate private repository.

## Download

Visit [Releases](https://github.com/Cleardragonf/Hearthrise-Engine-Releases/releases) to download the Windows x64 installer and matching checksum.

- `Hearthrise-Engine-<version>-windows-x64.exe` — Windows installer.
- `Hearthrise-Engine-<version>-windows-x64.exe.sha256` — installer checksum.
- `engine-release.json` — version and website-origin compatibility metadata.

**Prereleases are intended for testing.** Each installer targets a specific Hearthrise website origin; check the release notes before installing. Windows may warn about unsigned installers until code signing is configured.

Only install from this repository or the official Hearthrise website. The first installation is user-initiated; afterward the website can launch the local engine.

## Maintenance

Releases are manually authorized, built, and checked in the private Hearth repository, then uploaded here. No source code or automatic GitHub Actions builds are needed in this public distribution repository.
