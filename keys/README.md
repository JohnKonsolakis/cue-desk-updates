# Release keys

Public keys (Ed25519) that sign Cue Desk's releases. The desktop app carries the same keys and refuses any update
whose `manifest.json` is not signed by one of them.

| Key ID | Use | Public key |
|---|---|---|
| `38852c864ac9223e` | signs releases | [release.pub](release.pub) |
| `ae15e7f9f5871c0a` | spare, kept offline; used only if the release key is ever replaced | [spare.pub](spare.pub) |

Each `.pub` file holds the raw 32-byte public key in base64. The key ID is the first 16 hex characters of the
SHA-256 of those 32 bytes.
