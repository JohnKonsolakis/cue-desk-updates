# Changelog

What changed in each version of Cue Desk, newest first. Format: [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/);
versions: [Semantic Versioning 2.0.0](https://semver.org/) (MAJOR.MINOR.PATCH: a new MAJOR changes something you
rely on, a new MINOR adds features, a new PATCH fixes things).

## [1.0.0-beta.2] - 2026-12-09

### Fixed
- **Desktop app**: 1.0.0-beta.1 didn't start ("Cannot find module './updater'"): a part of the app was left out of
  the installer. Install this version over it; your projects are kept.
- **Privacy**: the desktop app no longer contacts Google for spell-check dictionaries; the update check is the
  only connection it makes.

## [1.0.0-beta.1] - 2026-12-09 [YANKED]

Withdrawn: the desktop app did not start. Use 1.0.0-beta.2.

### Added
- **Automatic updates** in the desktop app: new versions download in the background and start the next time you
  open Cue Desk, never during a show. Settings › Updates chooses Stable or Beta versions, checks now, or restarts
  into a downloaded version. Only updates signed by Cue Desk are installed; if a new version fails to start, Cue Desk
  goes back to the one before.
- **Version number** at the bottom of Settings.

### Changed
- **Version numbers**: Cue Desk now uses standard version numbers (MAJOR.MINOR.PATCH); this is the first, and
  the first beta before version 1.0.0.

[1.0.0-beta.2]: https://github.com/JohnKonsolakis/cue-desk-updates/releases/tag/v1.0.0-beta.2
[1.0.0-beta.1]: https://github.com/JohnKonsolakis/cue-desk-updates/releases/tag/v1.0.0-beta.1
