# Cue Desk

Cue Desk is for theatre sound: read the script, place and shape cues against it, rehearse them, and share a
rehearsal file with the director and cast.

This repository holds **Cue Desk's releases and update channels only**. The source code is not here.

## Download

The latest version is on the [Releases](../../releases) page:

| | File |
|---|---|
| Mac (Apple silicon and Intel) | `Cue-Desk-<version>-universal.dmg` |
| Windows | `Cue-Desk-<version>-x64.exe` (or `-arm64.exe`) |
| Linux | `Cue-Desk-<version>-x86_64.AppImage` or `-amd64.deb` |
| Rehearsal file (opens in a browser) | `cue-desk-rehearsal-<version>.html` |

Installed copies update themselves; see [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

## Checking a download

Every release lists the SHA-256 checksum of each file in `SHA256SUMS`, and includes `manifest.json`, which records
each file's size and checksum and is signed with Cue Desk's release key (public keys in [keys/](keys/)). Installed
copies check that signature before updating. Releases are immutable: once published, their files can't be changed.

## Support and security

Questions and bug reports: john.konsolakis.sound@gmail.com.
Security problems: please report them privately, as described in [SECURITY.md](SECURITY.md).

© John Konsolakis. See [LICENSE.md](LICENSE.md) and [PRIVACY.md](PRIVACY.md).
