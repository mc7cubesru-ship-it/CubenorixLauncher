# Cubenorix Launcher

Minecraft launcher for Windows вЂ” Java and Bedrock, server play, mod catalog, skins and Russian/English UI.

![7Cubes screen](docs/screenshots/07cubes.png)

## Download

Grab the installer from the [latest release](https://github.com/mc7cubesru-ship-it/CubenorixLauncher/releases/latest).

The installer contains both builds:

| Architecture | Windows |
|---|---|
| x64 (64-bit) | Windows 10 / 11 |
| ia32 (32-bit) | Windows 10 / 11 32-bit |

During setup you can pick the interface language (English by default, 52 locales) and the install folder.

## Features

- **Java Edition** вЂ” all Mojang versions from the manifest (releases, snapshots, old builds), Fabric / Forge / NeoForge loaders, per-instance RAM and Java.
- **Bedrock / Dungeons / Legends / Dungeons II** вЂ” detects Microsoft Store editions and launches them.
- **7Cubes** вЂ” server page, live status, IP copy, client mod with AutoJoin.
- **Jubik** вЂ” partner server with its own manifest and mod checks.
- **Mods catalog** вЂ” Modrinth search, required dependencies installed automatically.
- **Server host** вЂ” vanilla/Paper core download, plugin management, ProximaMP tunnel, UPnP port forwarding, LAN address.
- **Repair & optimize** вЂ” one click fixes a broken instance (restores files, moves incompatible mods and duplicates aside) and installs Sodium / Lithium / FerriteCore / ImmediatelyFast.
- **Languages** вЂ” 65 Minecraft locales, remembered between launches; the installer's choice is used on first start.

## Screenshots

| Builds | Catalog |
|---|---|
| ![Builds](docs/screenshots/builds.png) | ![Catalog](docs/screenshots/catalog.png) |

| Settings |
|---|
| ![Settings](docs/screenshots/settings.png) |

## Requirements

- Windows 10 or newer (x64 or 32-bit)
- Internet for the first launch
- Java 21+ for Minecraft 1.21+ (the launcher can download a runtime)

## Documentation

Guides live in the repository: [docs/wiki](docs/wiki) — install, server hosting, mods, troubleshooting. The same pages can be published to the GitHub wiki.

## Security

- No telemetry, no analytics.
- Account data is stored encrypted with Windows DPAPI (`%APPDATA%\cubenorix\profile.enc`).
- The build contains no personal data, tokens or test profiles.
- See [SECURITY.md](SECURITY.md) to report a vulnerability.

## Notes

- The installer is not code-signed, so Windows SmartScreen may warn.
- This repository publishes builds only; no source code is included.

