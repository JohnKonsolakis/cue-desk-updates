# Changelog

What changed in each version of Cue Desk, newest first. Format: [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/);
versions: [Semantic Versioning 2.0.0](https://semver.org/) (MAJOR.MINOR.PATCH: a new MAJOR changes something you
rely on, a new MINOR adds features, a new PATCH fixes things).

## [1.0.0-beta.7] - 2026-12-14

### Added
- Cue Sheets: Refresh from project pulls the sent cues again from the picture project. Rows you haven't changed update on their own; rows you edited are listed with the old and new values, a tick each to choose; a cue deleted from the project keeps its row, marked "not in project". Credits and splits are never changed.
- Cue Sheets: cues waiting in a sheet's "Sent, not placed" tray can be placed (in timecode order, remembering their cue) or dismissed one by one, or all placed at once, by someone with Cue Sheets.
- Cue Sheets: File › Send to cue sheet… in a picture project sends the selected cues, or an episode's, to that episode's cue sheet (made the first time, with the programme and timecode from the project). With Cue Sheets the cues are placed in timecode order and remember their cue; without it they wait in the sheet's "Sent, not placed" tray with who sent them. Cues already on the sheet are left alone.

### Changed
- Saving a project to a file (⌘S, Save As…, or opening a .cuedesk) now names the project and its tab after the file.
- Timeline toolbar: the zoom works like the script's (− 100% +; click the number to reset), Follow is a small icon (a page with a line and an arrow), and the estimate/actual legend is gone.
- Drop-down lists open in Cue Desk's own menu style instead of the system's pop-up.
- Rehearse: the scene bands in the GO list say "Sc. 4" and are thinner, in Cue Desk and the rehearsal file.
- Audio Panel: drag the right edge of Loaded audio to widen it, so long file names fit (it remembers the width); hovering a name shows it in full.
- Desktop app on Mac: if Cue Desk isn't in your Applications folder, it offers to move itself there, so macOS asks for folder access once instead of at every launch.

### Fixed
- Switching between light and dark now changes every part of the window at the same moment.
- Settings: scrolling to the bottom marks About in the side column; the Done button no longer covers the settings.

### Removed
- The ring-out band and its drag handle are gone from the script: a cue that fades out now fades its colour at the Out GO, and the GO tag still shows the fade time.

## [1.0.0-beta.6] - 2026-12-13

### Added
- A new Settings window: sections down the side with a search box, each setting on its own card with a short explanation. New in it: show or hide the small diamonds beside stage directions; edit the cue status stages in place (rename, recolour, drag to reorder, mark which count as done); delivery steps for all projects, which every project follows unless you give it its own list (a copy of the default to change freely); the default music cue colour; how often automatic versions are kept; and whether undo may go back into earlier sessions.
- A save notice beside Undo/Redo: "All changes saved" appears only when your latest change is really saved (in the app, and in the project file when there is one). Otherwise it says "Saving…", or "Not saved" with what to do.
- Project files (desktop app): the first ⌘S asks where to create the project's .cuedesk file, and from then on every change is written into it about a second later. Opening a .cuedesk makes it the project's file. A later ⌘S saves at once and keeps a version; ⌘⇧S is Save As…. If the file was changed outside Cue Desk or deleted, Cue Desk asks before writing. In a browser, ⌘S downloads the project file and keeps a version.
- Autosaves (desktop app): every minute you work, Cue Desk keeps a complete copy of the open project, script included, in a folder on your computer, and one more when you close the app. It keeps every copy from the last hour, one an hour for a day and one a day for 30 days, and keeps nothing new while you're away, so good copies are never pushed out. File › Autosaves… lists them with what changed: open one as a separate copy, restore it into the project (Undo goes back), or show it in Finder. The folder can be changed. Needs the new installer.
- Bookmarks: right-click a line › Bookmark below… to mark where a session stopped ("Reading", "Implementation"…). Each name has one bookmark, in its own colour: placing it again moves it. It shows as a dashed line with its name and date on the script, on the timeline and in Rehearse's GO list, and in the rehearsal file. Right-click it to change its colour or remove it. Tier 2 Next and up.
- File › Export rehearsal file…: send the show to people without Cue Desk. Tick the rehearsal file, the show with its audio and a short how-to-open note, and save them as one .zip, a folder (desktop app) or separate files; your choices are remembered. The desktop app includes the rehearsal file and keeps it up to date with each update.
- Rehearsal file: suggest a music cue, stinger or sound effect. Pick the lines, right-click and choose "Suggest a cue…", choose what it is and write a note; ⌘-drag the ends of its dashed band to change its lines. It goes to the show's owner with your notes, shows dashed on their script, and waits in their Feedback tab, where ✓ adds it (numbered, with your note signed by you) and ✕ drops it.
- Rehearsal file: the script map beside the script now works as in Cue Desk: click it to jump, drag it to move through the script.
- Rehearsal file: click anywhere on the thin timeline to go to that place in the script, or drag along it to scrub through the script.
- Rehearsal file: the show owner's inserted lines can be edited or removed (right-click them, or the line menu), like their overwrites. Each change goes to the owner as a suggestion to accept or decline.
- Settings › Cue washes: switch off the washes over the script to see just the cue bars beside the text, as in Export script.
- Deleting a cue or SFX that has audio in it now asks first; Undo still brings both back.
- Export script: a zoom for the preview, up to one page across the full width; click a page to see it full width.
- **Export script** (File menu, Tier 2 Next and up): the script as a PDF that looks like the script in the app, GO tags on their exact words with their delays, cue and SFX bars with their numbers, and the scene on every page; with a live preview of every page. Choose what goes on it (GO markers, music cues and SFX, highlights, scene labels, comments) and whether crossed-out lines are shown or hidden; hidden lines can leave a gap, close up within each page, or reflow onto fewer pages, with the original page breaks marked or numbered afresh. Your choices are remembered.

### Fixed
- Rehearsal file: click a line and drag over others, up or down, to pick them all, as in Cue Desk.
- A save that fails (for example when the app's storage is full) now shows a warning instead of failing silently. The desktop app writes your last change to disk when you close or quit it.
- Opening a project's file again no longer replaces newer work kept in the app: when the two differ, Cue Desk asks which to open (the newer one is the default) or opens the file as a separate copy. If you open the file over it, the app's copy is kept as a version first.
- Opening and closing the Audio Panel is one smooth motion: the script and timeline now move with the panel instead of jumping first.
- Double-clicking the rehearsal file (or the app's page file) to open it in a web browser showed a broken, unlocked page with garbled text. It now opens properly, the same on every computer.
- Rehearsal file: the GO list scrolls freely on its own, and follows the script again as soon as the script moves, even a little (it used to wait, and landed in the wrong place when the list was zoomed).
- Export script: reflowed layouts no longer leave small gaps where the original pages join.
- The desktop app opened empty instead of with your projects whenever they were made from the same script as an old sample. It now asks when it starts: **Open your last project?** shows its name and when you last saved it; choose Open or Not now. A file you open by double-clicking goes straight in.
- The Highlight colour dot sits level with the button's text, and shows the colour (yellow to start) as soon as the app opens.

### Changed
- Undo stops at the start of each session: your undo history from earlier sessions is kept, but ⌘Z asks before going back into it.
- Rehearsal file: the top bar now has two rows, laid out like Cue Desk's: light/dark, the show, undo and redo, Open another show, Stop all, Notes, Help and Settings on top; search, where you are, Audio Panel and Timeline below. A new Settings window holds your name, cue washes, crossed-out lines, the thin timeline and the tour.
- A sound effect that runs over several lines now looks like a music cue on the script page: a band in its colour beside the script (over any music cue band it shares lines with) and a soft wash over its lines, instead of a line under each one. ⌘-drag either end of the band on the script page, or ⌘-drag down from a one-line sound effect's label to stretch it.
- Typing new or overwritten lines: a speaker line is now written `*NAME* words` (was `-NAME- words`), and a whole line written between double dashes (`--words--`) is crossed out. The help under the box explains each form with an example. Works in every tier and in the rehearsal file.
- Export script: pages are always on white paper (in dark mode too) and fill the paper's width.
- The Audio Panel now rolls up from the bottom edge and back down, without fading.
- Theme chips, zoom and Follow are shown to start with; the app remembers if you switch them off.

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

[1.0.0-beta.7]: https://github.com/JohnKonsolakis/cue-desk-updates/releases/tag/v1.0.0-beta.7
[1.0.0-beta.6]: https://github.com/JohnKonsolakis/cue-desk-updates/releases/tag/v1.0.0-beta.6
[1.0.0-beta.5]: https://github.com/JohnKonsolakis/cue-desk-updates/releases/tag/v1.0.0-beta.5
[1.0.0-beta.4]: https://github.com/JohnKonsolakis/cue-desk-updates/releases/tag/v1.0.0-beta.4
[1.0.0-beta.3]: https://github.com/JohnKonsolakis/cue-desk-updates/releases/tag/v1.0.0-beta.3
[1.0.0-beta.2]: https://github.com/JohnKonsolakis/cue-desk-updates/releases/tag/v1.0.0-beta.2
[1.0.0-beta.1]: https://github.com/JohnKonsolakis/cue-desk-updates/releases/tag/v1.0.0-beta.1
