# Freelancer Studio — Downloads

Public download and update channel for **Freelancer Studio**, the
offline-first desktop workspace for freelancers, companion to
Freelancer Network.

> **This repository contains no source code.** It exists only to host
> release installers and update metadata. Freelancer Studio and
> Freelancer Network are proprietary, closed-source products.

## Download

Get the latest installer from the
[Releases page](https://github.com/aboudeif/freelancer-studio-releases/releases/latest):

- **Windows:** `Freelancer.Studio_<version>_x64-setup.exe`
- **macOS / Linux:** when published, listed on the same release.

Each release lists its version, changes, and known limitations.
Older releases stay available for rollback; asset filenames always
carry their version.

> Installers are currently unsigned, so Windows SmartScreen / macOS
> Gatekeeper may warn on first run. Only download from this page.

## Updates

Freelancer Studio checks for updates the market-standard way
(Docker / Chrome / VS Code pattern): a non-blocking notice with
release notes, install on your schedule or on restart, snoozable,
never forced. The Tauri updater reads `latest.json` from the latest
release in this repository and verifies the minisign signature
before installing — see [`docs/UPDATER.md`](docs/UPDATER.md) and
[`latest.json.example`](latest.json.example).

## License / proprietary notice

Copyright © Abdullah Aboudeif. All rights reserved.

The binaries published here are proprietary software. Downloading
them grants you a personal, non-transferable right to install and
use Freelancer Studio. No source code is published in this
repository, and nothing here grants rights to copy, modify,
redistribute, or reverse-engineer the software except as permitted
by applicable law.

## Support

Bug reports and questions: open an issue in this repository.
Please include your Studio version and operating system.
