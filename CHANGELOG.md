# Changelog

What changed in each version of Cue Desk, newest first. Format: [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/);
versions: [Semantic Versioning 2.0.0](https://semver.org/) (MAJOR.MINOR.PATCH: a new MAJOR changes something you
rely on, a new MINOR adds features, a new PATCH fixes things).

## [1.0.0-beta.5] - 2026-12-12

### Added
- **Hide crossed-out lines**: a button beside the script zoom hides them: they disappear and each page gets shorter, while page numbers and page breaks stay as printed. Crossed-out suggestions from rehearsal that are still waiting for a decision stay visible. The setting is remembered, and the rehearsal file has it too.
- Themes tab: a + New theme tile after the last theme adds a theme in one click.

### Changed
- The Audio Panel now rises gently into place when it opens and sinks away when it closes, instead of appearing and disappearing abruptly.
- The divider between the script and the timeline can now be dragged from its left side (the script map's edge) as well as its right.
- Cues tab: the progress bar fills from the left as cues are done.
- Cues tab: scene labels read "Sc. 1" and are thinner, so a scene with one cue is no taller than its row.
- The Changes tab appears only when there is something to compare, after a newer draft of the script is loaded.
- The explanation line at the bottom of the timeline is gone, leaving more room for the timeline.
- The Highlight button shows a small dot in the current colour instead of a drop-down arrow; click the dot to change the colour.
- The top bar's Load audio… button is gone (it is in the File menu); right-click the Audio Panel button to load audio straight away.
- File menu: the trigger list is now the last item, named "Export trigger list…".

### Fixed
- Dropping a file into the Audio Panel now always lands where the tip said, even if the panel re-fitted its zoom during the drag.
- Switching between light and dark now changes every part of the window at the same moment, with one soft fade, instead of some panels lagging behind.
- Stop all with nothing playing now says that no audio is playing, instead of saying it stopped everything.

## [1.0.0-beta.4] - 2026-12-10

### Fixed
- The window title now shows your edition (Basic, Next or Complete) instead of always saying Complete.
- Desktop app: no longer opens the old sample script left over from early test versions. It stays in your list of projects.
- Desktop app: Settings no longer shows two different versions, and an app built from an older copy now takes the newest update instead of thinking it already has it.

### Changed
- A new cue between two others takes the number after the cue before it (M5 → M6), or a point number when that one is taken (M5.1, M5.2…), never a letter. Existing cues keep their numbers.
- Rehearse GO list: the play buttons after the GO numbers now line up, with the number column as wide as the longest GO number.
- Undo and redo have a new, cleaner arrow icon (also in the Audio panel).
- The Rehearse button turns blue, the rehearsal colour, while you are rehearsing.
- The top bar's Audio button is now called Audio Panel, and it is filled in while the panel is open.
- Menu buttons (File, + Add, and the rest) now close their menu when you click them a second time.
- The File menu no longer lists the Audio panel: open it from its button in the top bar (or ⌥A / Alt+A).
- The rehearsal file addresses notes to the person whose Cue Desk made the show file, by first name, taken from their licence. Show files made without a licence say "the sound designer".
- Requesting a licence now asks for your full name and explains that collaborators see your first name in the files you send them.

## [1.0.0-beta.3] - 2026-12-10

### Added
- **Desktop app: licences and a free trial.** Without a licence the desktop app is **Basic**; a 14-day trial of
  **Complete** can be started whenever you like, once per computer. A licence works offline, for good, on the computer
  it was issued for. Nothing is ever switched off while the app is open. A licence includes updates until a date: later
  versions aren't installed, and the installed one keeps working.
- **Settings › Licence** (desktop app): start the trial, request a licence for this computer, activate it from the
  licence file (or by double-clicking the file), see who it is licensed to and until when updates are included, or
  remove it from this computer.

### Changed
- This version needs the new desktop installer: installed copies show **Get the new installer** in Settings ›
  Updates instead of updating themselves.

### Fixed
- **Privacy**: despite the fix in 1.0.0-beta.2, the desktop app still downloaded a spell-check dictionary from Google
  each time it started. It no longer does; the update check is the only connection it makes.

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

[1.0.0-beta.3]: https://github.com/JohnKonsolakis/cue-desk-updates/releases/tag/v1.0.0-beta.3
[1.0.0-beta.2]: https://github.com/JohnKonsolakis/cue-desk-updates/releases/tag/v1.0.0-beta.2
[1.0.0-beta.1]: https://github.com/JohnKonsolakis/cue-desk-updates/releases/tag/v1.0.0-beta.1
