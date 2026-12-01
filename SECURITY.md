# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| 2.0.x | yes |
| 1.x | no |

## Reporting a vulnerability

Please do not open a public issue for security problems.

1. Open a private report: **Security в†’ Report a vulnerability** in this repository (GitHub private advisory).
2. Include: launcher version, Windows version, steps to reproduce, and what you expected.
3. Do not attach your `profile.enc`, `license.dat` or account tokens.

We aim to answer within 7 days and to ship a fix in the next build.

## What counts as a vulnerability

- Remote code execution or arbitrary file write through the launcher (catalog, manifests, update channel).
- Bypassing the signature/hash check of downloaded mods or cores.
- Leaking the account profile, tokens or the license file.
- Path traversal in instance, mod or world names.
- Elevation of privilege through the updater, firewall or UPnP helpers.

Not vulnerabilities: unsigned installer (SmartScreen warning), disabled UPnP on a router, missing mod translations.

## How the launcher protects data

| Area | Protection |
|---|---|
| Account profile | encrypted with Windows DPAPI (`safeStorage`) into `%APPDATA%\cubenorix\profile.enc` |
| Install license | encrypted, bound to the machine UUID (`license.dat`) |
| Downloads | HTTPS only; Modrinth/Mojang files are checked against the published SHA-1/SHA-512 where available |
| Update channel | assets are downloaded over HTTPS from the configured GitHub release; no auto-execution without the user pressing the button |
| Local server | runs as the current user, no elevation; firewall/UPnP actions require an explicit click |
| Logs | no tokens, no passwords; the profile is never written to the log |
| Network | system proxy is respected, localhost is never proxied, dead proxies are skipped |

## Build integrity

- Only release assets are published here; the build contains no personal data, no tokens and no test profiles.
- The launcher keeps an integrity manifest of its own core files and can verify it in **Settings в†’ Protection**.

## Privacy

The launcher does not collect telemetry. Network calls go to: Mojang version manifest, Modrinth API, the catalog worker, the configured GitHub release channel, and the servers you explicitly add.
