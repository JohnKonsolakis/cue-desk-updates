# Changelog

What changed in each version of Cue Desk, newest first. Format: [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/);
versions: [Semantic Versioning 2.0.0](https://semver.org/) (MAJOR.MINOR.PATCH: a new MAJOR changes something you
rely on, a new MINOR adds features, a new PATCH fixes things).

## [1.0.0-beta.21] - 2026-12-26

### Added
- Film projects now open in the **Composer view**, one screen with the film (player, strip of frames or both), the timeline, the cues and the comments, and come back the way you left them; the earlier film views are under Arrange. New: the cue list **by scene**, as in a spotting sheet, and the **cue panel** with what comes next on top, the version, temp, steps with who does each, and the cue's sound files.
- **Recording** (film), a tab of its own: name the instruments to record and who plays them, then opt cues in with a click, or drag over several. Each recording has five steps: export backing, sheet music, recorded, comped, incorporated. See how much music there is and how much is still to record, for one instrument or all, and show only what is due, such as sheet music to make or what is ready to record.
- Recording: each instrument has its own **difficulty** in each cue: easy, medium or hard. The cue list can be filtered by instrument, and difficulty and instruments can be set for several cues at once.
- **Films and series.** A new picture project asks which it is; importing a sheet suggests one, and Settings › General changes it at any time. A film has no episodes or seasons anywhere: not in the bar, the exports or the file names.
- **Reels.** Split a film where the playhead is (at the start of that scene). Each reel numbers its own cues, 1M1, 2M1; they share the one video, or a reel gets a video of its own and its cues move to that timecode. Join them again, or add a reel after the last one.
- Film: **the scene after the cue number**, a choice in Settings › General: 2M2 (2.5) in the cue column, with the scene the cue enters in.
- Film: a **calmer bar**. The timeline and the lists are always there, a click on a cue opens its panel, and Export, Review file and New cut are in the File menu. **Export** and **Make review file** open as a window in the middle. Series is now called **Series Overview**, and the timeline's direction is two small pictures beside Arrange that say what they are when pointed at. Attaching the film and **Set timecode** are in File too, which says which film is attached; Timecode on the picture is in View.
- Recording: **rearrange the instruments** by dragging their names, their column heads, or the grip in the Instruments menu.
- Recording: **recording days**. Give an instrument a day and all its cues follow; a cue can have a day of its own, or set a day for all that are shown. **By day** lists each session with its cues and minutes, over one episode or the whole series. The next session and what is late are shown at the top, and the days are in the Excel sheet.
- Series (film): a **Recording** view with every episode's recordings, and Rows and Columns can show one instrument. The Excel cue list gets a sheet with all recordings.
- **Series** (film) shows all episodes three ways, with a switch. **Rows**: every episode on one time axis, with what is written, approved and left. **Columns**: episodes side by side, down the page. **Themes**: where each theme plays through the series, and for how long. Colour by status or theme, show one alone, click a cue to see what it is, and zoom with ⌘ (Ctrl) and the wheel. "Next for you" stays beside it and can be hidden.
- Composer view: **⌘ (Ctrl) and the wheel, or a pinch, zooms** wherever the pointer is: the timeline, the strip of frames, the audio panel and the lists. The moment under the pointer stays there.
- Cue lists and timeline (film): **every column and row is sized by dragging its edge**. Double-click an edge in a list to fit what is in the column; in the timeline, to put it back.
- Cue list by scene (film): **themes** stand beside the cues, several for each. A scene without a cue can have themes too; a cue made from it takes them over.
- Cue list (film): **pick several cues by dragging** down their tick boxes; the list moves on at its edges, and Escape gives it up.
- Cue list (film): **change all picked cues at once**: status, themes (add or take away), any step to any state, who does it, type, or delete. Each change is one undo step and the cues stay picked.
- Cue list (film): **Scenes** shows the scenes beside their cues, as in a spotting sheet: a cue runs down the scenes it covers.
- Cue list (film): the **status is a whole pill in its colour**, and the length stands right after the cue's name.
- Review file: the film's **second sound can go in too**, for example the film without its temp music. The director changes between Film and Second while it plays, and the page begins with the one you were hearing. A WAV of any length works; other sound files up to 40 minutes.
- Composer view: **People**, on the Series page: everyone named in the project, with what they do. Type a new name and it changes everywhere (approval, steps, comments) in one undo step. Where you choose who does a step or who approves, the names you already use are there to pick.
- Composer view: when the film changes, for example with a new cut, a **second sound lined up with the earlier film** is pointed out beside the Film / Second switch, also while the mixer is closed.
- Composer view: a **second sound for the film**, such as another mix or the dialogue alone. Cue Desk finds the blip near the start of both and lines them up; without a blip it uses the timecode, and you can always move it by a frame or by milliseconds. Film / Second (X) changes over at once while it plays. The file stays where it is on your disk and comes back by itself, like the film.
- Composer view: **Sound**, a small mixer under the player: mute, solo and volume for the film's sound, the second sound and your music.
- The **film comes back by itself** when you open the project. In the desktop app it just appears; in Chrome and Edge the browser may ask once, and a button in the picture waits until you allow it. If the file was moved, Cue Desk asks you to find it and changes nothing else.
- **ProRes and DNxHD films** (desktop app): Cue Desk offers to make a light H.264 copy beside the film, with the converter your computer already has: macOS's own, or FFmpeg if you installed it. Cue Desk brings no codecs of its own. The film is never changed, its timecode is kept, and you can go on working meanwhile. This one needs the next desktop installer; an update alone does not bring it.
- Film cues: **Export WAV**, in the cue panel and the audio panel. It writes one cue's sound as you hear it now, edits included, as a 24-bit broadcast WAV with its timecode in it, so a music program can put it at its place in the film. All cue exports now also hold the frame rate, and are right at 23.976 and 29.97.
- Composer view: **Review file**, one web page to send to the director with the film and the music as it is now. It opens in any browser: comments beside the picture, Approve for each cue, and a small file to send back. Bringing that in shows a list with ticks; every comment finds its cue by the file that was playing, doubles are skipped, and what fits two cues waits under "To sort".
- Composer view: **New cut**. Give it the new video and it is compared with the one before, on your computer: pictures side by side, and for every cue whether it stays, just moves, or has an edit inside. Untick a cue or a change that doesn't matter, then move the rest in one step. Cues that only move keep their approval. You can also type the shift by hand.
- Composer view: **Series**, every episode as a strip of its cues with what is left before each delivery and how much a day that is, beside what is next for you and what waits for others. Each episode can have its own delivery date.
- Composer view: **Export**: the cue list as an Excel file (cues, scenes, comments), markers for Cubase as a MIDI file or as a table, and the music as it is now, edits included, as WAV files with their timecode in one ZIP. For one episode or all of them.
- Composer view: **comments**. Write one at the playhead (M), in your own name or someone else's; it belongs to the cue and to the file that was playing, and moves with the music. Where there is no music it says "music wanted"; where two cues play it asks which. Markers in their own column, a card to answer, turn into a revision or make a cue of, and a Comments tab.
- Film audio panel: **time stretch** at the same pitch, typed, dragged (Shift and the edge) or fitted to the cue, for trying a fit; and **Save as new version**, which writes your edits as a 24-bit WAV with its timecode and gives it the next number (V2.1 to V2.2).
- Composer view: the **music plays with the picture**, and an **audio panel** for film (A): move, trim, cut (C), fade and cross-fade the sound of a cue, set its level and add more sounds on lanes. Your files are never changed. An edited cue is called that ("V2.1 edited") and comes up for review until you mark it reviewed or undo the edits.
- Composer view: **split** a cue at the playhead (S) and **merge** it with the next one. The second part asks for its number; themes, steps, files and comments go where they belong, the sound is cut at the same spot, and a cue that was already approved asks for another look.
- Composer view: the **cue list**, edited in place: progress, planning or every column, your own columns, search, filters, sorting, groups and several cues at once. Steps go from to do to under way, done and not needed with a click. Temp music is told apart from the status. A **Themes** tab shows where each theme plays, and the bottom line how much music is written and how many seconds a day are left to the delivery.
- Composer view: the **timeline** beside the film, down the page or sideways, always on the same line as the strip of frames. Drag on empty space to make a cue, drag cues and their edges (they snap to scenes and other cues; hold Alt not to), I and O for in and out, N for a new cue. A cue that falls between two numbers asks each time: a letter, or renumber the ones after.
- Film projects: each cue now keeps its production steps (MIDI, Orchestrate, Record, Mix, Export) with four states and a person, its temp, and a version label like V2.1. Existing film projects get their steps from the ticks they have.

### Changed
- **Going between a script and a film or a cue sheet is quick.** A big show took up to a second to come back; its pages now stay ready and appear as you left them. The first click on a script after starting in a film is quicker too: the script is read beforehand, in a quiet moment.
- Film projects have a **top bar of their own**: Film and Audio Panel as buttons there, and no Rehearse, Stop all or Stage Panel, which belong to scripts. The **File menu** holds what a film needs: attach the film, a second film sound, a new cut, cue audio, the review file and exports.
- Cue list by scene (film): the cue's cell has a **light tint of its status colour** over all the scenes it covers, a strong edge, and the status as a pill.

### Fixed
- Composer view: Escape gives up a drag (moving a cue, its edges, a clip) again.
- Details panel: the cursor stays in the field you are typing in when the page redraws (just after V, when the window changes size, when a side panel opens), with what you had typed. Before, it could leave the field, and the next letters acted as shortcuts.
- Films at 23.976 and 29.97: the timecode stays with the picture. It drifted by 3.6 seconds an hour, in the earlier film views too.

## [1.0.0-beta.19] - 2026-12-25

### Changed
- Film and TV projects now stand on their own inside the app, separate from script projects, so film can grow without touching how scripts work. Nothing looks or works differently in this version, and your projects open as before.

## [1.0.0-beta.18] - 2026-12-25

### Added
- **Settings › Stage set-up**: the picture, zones and characters of the show can be set up from Settings too, as well as from the Stage panel.
- Cropping the stage picture: "Keep zones and characters where they are on the picture" moves them with the new crop, so they stay on their spots. The zones show on the picture while you crop.

### Changed
- With the Stage panel open, clicking a cue or SFX brings the Audio panel to the front with it, as clicking a staging square already brings the Stage panel.
- The top bar makes room as the window narrows: words give way to icons, so everything stays on one row and the show's name stays readable. The Audio Panel icon is now a waveform.
- Waveforms appear at once when you open the Audio panel or choose another cue. Each file's waveform is worked out once and remembered; its sound loads behind it.
- **Settings** opens one tab at a time instead of one long page to scroll, with a new **Stage** tab for how the staging looks. Search still looks through all of them.
- Stage set-up snaps while you drag: edges and middles catch the nearest line, the centre lines catch first and always show, also for the crop frame.

### Fixed
- Switching between the Stage and Audio panels: the new one takes the old one's place in one smooth move. They used to slide over each other.
- With a stage picture loaded, opening the Stage panel no longer freezes for a moment, and moving a character no longer loads the picture again.
- Cropping the stage picture: Use this crop and the other buttons stand in front, no longer dimmed like the background.
- Audio panel: a GO you place and give a start to shows its right number on the ruler straight away, the same as on the clip. It showed the cue's first GO until Apply.
- Audio panel: what you put on one GO stays on one GO, also when two cues share it. Apply, and Move to (copy) with changes not applied yet, could split it in two at the same moment.
- Audio panel: GO, clicking a GO's flag, dragging a GO that crosses many clips and Move to (copy) respond at once. In a big show they took seconds.
- **Stage**: a large stage picture no longer slows a show with many moves. The pictures beside the script are drawn from one small copy; the picture you loaded is kept as it is.
- Adding or removing a GO in a big show redraws the script and the timeline faster.

## [1.0.0-beta.17] - 2026-12-23

### Changed
- Audio panel: New GO at the caret and New GO at the playhead (right-click a clip, an empty lane or the ruler) now place a GO, with a dashed flag and a + on every clip it crosses. Click each + to say what that clip does; all of them are on the one GO. Drag the flag to move it, right-click it or press Delete to remove it. Undo covers it.
- The music folder is linked per project: another show no longer gets this show's files filed under its cue numbers. A project that already plays files from a folder keeps its link.

### Fixed
- Jumping to a line right after the window opened or changed size no longer throws the script back to where it was.
- Audio panel: the right-click menu opens at once. In a show with many cues it took from one to six seconds.
- Audio panel: Loaded audio has one row per track, its newest export. Not filed lists the tracks no cue plays that are in the music folder now, or that you loaded. Old exports, second formats and files deleted from the folder no longer pile up there. Files waiting in the folder can be dragged from the list to a clip.
- Load audio and the music folder file a track with the cue that plays it, by its name, before they look at the number. With two cues playing "M21 - Opening Theme" and "M21 - Opening Theme (PIANO)", newer exports of both went to the cue numbered M21, and only the last one was used.
- Another piece with the same number no longer takes a cue's place by itself. Load audio asks; the music folder leaves it in Loaded audio and says so.
- A file replaced by a newer export is replaced wherever it plays, also on a cue's second clip or after a synced switch. The new file used to take over the cue's first clip.
- A file called M14.1 or M14a is no longer filed under M14, and a number typed with a Greek letter that looks like a Latin one (Μ15) is recognised.
- When a WAV and an MP3 of the same mix are there, only the newest is loaded.
- The music folder waits until an export is finished before it loads it, and a load you undo stays undone after a restart.
- Putting missing audio back no longer changes which version a cue plays.

## [1.0.0-beta.16] - 2026-12-23

### Added
- Synced switch works on looping cues: every version plays the cue's own loop, in step, and the switch lands at the same point of the loop. The clip's right-click menu offers it at any moment, not only on a GO that is already there. In QLab the loop of such a cue joins with a cut instead of a cross-fade, so that the versions stay in step; the export says so.
- Audio panel: Fade out and Stop work on one file of a cue while its other files play on. Only that file goes silent; until now it was refused, because the cue had other GOs after it.
- Audio panel: a looping clip can move on to a copy. Right-click it, or pick a GO, and choose **Move to (copy)**: the copy starts where the GO crosses the waveform, so a GO past the loop goes on from that later part, and the copy doesn't loop.
- Audio panel: **Leave the loop** works on any GO while the clip loops, also when the cue has more GOs after it.

### Fixed
- After a synced switch, the menu offers the way back to the version before it.
- Rehearse: after a pause in a loop with a cross-fade, the music resumes where it paused.
- QLab export: a loop with a cross-fade that fades down (Fade down, or Move to (copy)) stays silent. QLab puts the levels back each time such a loop repeats, so it was heard again on the next pass. If a later GO fades it back up, its loop joins with a cut instead of the cross-fade, and the export says so.
- QLab export: a pause on a cue with synced switches pauses all its versions, so they stay in step.
- Audio panel: with two cues shown, a cue that starts on another cue's transition is drawn at that GO, not after the whole of the other cue, and a cue that follows one with several files comes after its last file.
- Audio panel: a new GO at the end of a cue no longer takes over the script word of the GO that also starts the next cue. The next cue then started on the wrong GO.
- Audio panel: fades, pauses and stops are no longer offered on a stinger, or on an SFX that can't take them. They looked applied but never happened in the show.
- Audio panel: when one GO ends a cue and starts the next, fading the first cue out earlier puts the new GO before the old one on the script, and the next cue keeps its own GO. The new GO could land after it, and the next cue then jumped to the wrong place in the panel.
- Audio panel: right-clicking the part of a clip after a jump or a synced switch offers the GOs again.
- Audio panel: Move to (copy) works after a pause or a synced switch, and copies the version playing at that point. After a jump the copy goes on from where the music has got to; it started from the wrong place.
- Audio panel: with two or more cues selected, the GO tools work on every one of them, not only the first. Pick a GO and they act on the clip it belongs to; with several clips picked, on each one that can take it.
- Audio panel: Fade out and Stop are no longer offered on a GO after a clip's music has ended.
- Timeline and script: when a cue with no Out GO starts another cue on its last GO, the two now show as a hand-off, like any other: the next cue sits right under it, with the arrow between them.
- Script: a cue that starts on the line after another one plays out sits right under it beside the page again, not one lane further out.
- Audio panel: a loop drawn in any lane below a cue's first one no longer fades out the whole cue. It only loops, until a GO you add ends it, and the clip says so while there is none. Removing a loop also takes away the fade-out that a loop on the first lane brings, unless you changed that fade.

## [1.0.0-beta.15] - 2026-12-22

### Changed
- Audio panel: Fade out, Stop and Leave the loop chosen on a GO that is already there now join that GO: one press does both. Until now the cue kept its own Out GO on its script word, which made two GOs at the same moment. At a free moment nothing changes: the cue's own Out GO keeps its word and only its timing moves. If it shares its Out GO with another cue, it gets a new one.

### Fixed
- Audio panel: one GO stays one GO, whatever it does. After Move to (copy), adding another GO and pressing Apply could leave two GOs at the same moment, one starting the copy and one fading the original. A project where this happened is put right when you open it.
- Scrolling the script right after opening or closing the Audio panel no longer jumps the page back to where it was.
- Audio panel: removing a copy while other changes wait for Apply no longer leaves its GOs behind. Such a GO did nothing when pressed but still counted in the show; projects that have one lose it when you open them, so later GO numbers can go down.
- Audio panel: dragging a GO's flag, deleting the GO from its menu, or moving it on the script now takes everything the cue does on it along. Deleting the GO that starts a copy no longer makes the copy start with the cue.
- Audio panel: a new GO never lands on another GO's word by accident; it joins one only when you choose that GO. It also shows its number and its place at once, not only after Apply.

## [1.0.0-beta.14] - 2026-12-22

### Added
- Rehearsal file: it keeps a short record of freezes and errors on that computer: when, how long, what was pressed and how much memory was in use, nothing anyone wrote. It goes along in the notes file, and **Something froze?** in the notes window saves it on its own. Nothing is sent by itself.

### Changed
- Desktop app (needs the next installer): autosaves of cue sheets go to a folder of their own, **Cue Sheets**, inside the autosave folder, as .cuesheet files. Sheets autosaved before move there by themselves. Script and picture projects stay where they are.
- Autosaves and saved versions of a cue sheet say how many cues it has, and the Autosaves window marks which projects are cue sheets.
- Audio panel: empty lanes go away and the lanes below move up. The panel shows only the lanes that the cues you are looking at use, plus lanes with a name and a lane you just added with + Lane.

### Fixed
- Rehearsal file freezing until it was reloaded, three causes: in a short window with the Audio panel open, the GO button could slide out of view with no way back; after the computer slept or its sound output changed, GOs were silent and the times stood still; and all of a show's audio was held in memory at once, gigabytes for a big show. GO now stays in view, the sound comes back by itself and goes on from where it was, and only the audio needed next is kept ready. The last two also apply to Rehearse in Cue Desk.
- Rehearsal file: a GO with the Audio panel open takes less work again (it held everything up for 2–3 seconds in big shows until 1.0.0-beta.12).
- Back up all projects now includes cue sheets. They were left out without a word: if you rely on such a backup, make a new one.
- A closed cue sheet or picture project opens again from Recent and with Reopen closed project. It said its script was no longer stored.
- Opening the file of a cue sheet or picture project that has newer work on this computer asks which one to open, as for script projects, instead of putting the older file over it.
- Autosaves, saved versions and backups of a cue sheet open as separate copies, and its versions download as .cuesheet files.
- Desktop app: cues sent to a cue sheet that isn't open are written into its file and its autosaves at once. A picture project's file, once opened, is kept up to date like a script project's.
- Audio panel: dragging the copy made by Move to (copy) to the right keeps its start and its fade-in on its GO and plays from earlier in the file, instead of leaving a gap after the GO. Only past the beginning of the file does it start late. The same goes for a file with its own GO from ▶ Start here.
- Audio panel: the GO made by Move to (copy) works on its own. In the panel's GO test the copy started together with the cue's first GO; it now waits for its GO, as it already did in Rehearse. The same goes for a file given its own GO with ▶ Start here. A cue's second file is also no longer started twice there.
- Audio panel: that GO looks like any other GO. The bold coloured line is only for a GO that starts another cue over one that is still playing.

## [1.0.0-beta.13] - 2026-12-22

### Added
- Audio panel: each cue shown has its own **region**, a border in its colour that starts at its first GO and reaches as far right and down as its audio files. It follows while you drag, add or delete files. With several cues shown, each keeps its own region, also when their lanes are mixed; a cue's extra files now have the cue's colour.
- Audio panel: a region's **name**, at its top left, is a handle. Drag it up or down to move all of the cue's lanes together; click it to pick all of its files.

### Changed
- Audio panel: no file of a cue is special any more. When a cue's first file is deleted, its next one moves up and takes its place, with its own trims, fades, loops and GOs. Projects where a cue showed “no audio yet” although another file in it plays are put right when they open.
- Audio panel: a file dragged from Loaded audio onto a cue's clip now replaces that clip's audio (the cue keeps its place, its GOs and its settings; the old file stays in the cue's versions). Onto a cue with no audio yet, it becomes its audio. Hold ⌥ (Alt) to add it as another file instead; dropped beside the clips it is another file too, as before.

### Fixed
- Audio panel: a file just dropped is picked, so Delete takes it off again right away; and Delete on a cue's empty clip says where its audio is instead of doing nothing useful.
- Audio panel: dragging a file from Loaded audio, and dropping it, no longer lags in projects with many cues; picking another cue is quicker too.

## [1.0.0-beta.12] - 2026-12-22

### Added
- Cue Sheets: an import that matches cues already on the sheet is reviewed first, in an **Incoming** list beside the cues, like rehearsal feedback. A row finds its cue by its name (or part of it), by the cue number, or by its times when the name is another one. For each: Update (with a tick per value), Add as new, or leave out; accept all the clear ones at once, and put any of them back. New values show in blue until you accept them, and an export tells you when some still wait. It works for B-WAV files, pasted lists, Nuendo markers and MIDI.
- Cue Sheets: Import list… reads broadcast WAV files. Pick one or many: each becomes a cue, from the timecode in the file to its end, named after the file. It tells you which files have no timecode, or were made at another frame rate.
- Project tabs show an icon for what each one is: a script, a picture project or a cue sheet.

### Changed
- Audio panel: Delete (or Backspace) removes the files picked in the panel and leaves the cue alone; the files go to Loaded audio. Click the cue on the timeline or the script first to delete the cue itself.
- Deleting a cue or SFX that has audio asks first. Its files stay in Loaded audio, also when several cues are deleted together (those files used to disappear from the list).
- Audio panel: **Move to (copy)** (was "Transition to a copy at the caret") is in a clip's right-click menu, in a GO's menu on a clip and in the GO bar. From that point a copy of the file on a new lane below takes over with a 2 s cross-fade; the two clips then drag separately. It also works while the panel has changes not applied yet (they are applied first), and the clip's later GOs go to the copy.
- Audio panel: Fade down and Fade & pause happen on the clip itself. The rest of the clip goes silent (faint) instead of showing a second copy of the file below it, and no extra GO is added: to bring the music back, right-click the silent part › Fade back up (or Resume after a pause).

### Fixed
- Cue Sheets: “Replace the cues on this sheet” keeps the credits and use of cues that have the same title.
- Audio panel: a clip's fade, stop or pause icon is no longer hidden under the empty + of a GO next to it, so it can always be right-clicked and removed (for example the fade that stays after you delete a copy). The zoom also stays where it was when a file is added or deleted.
- Audio panel: a GO that does something to two clips is drawn once, not as two flags on top of each other; and right-clicking a clip right on a GO's line uses that GO instead of adding another one at the same place.
- Audio panel: clips below one with several loops no longer disappear from the picture.
- Audio panel: dragging the length of a fade down no longer changes the fade that brings the music back.
- Audio panel: after an undo or redo, a clip's right-click menu offers what fits the clip as it is now (it went by the clip as it was before the undo).
- Cue Sheets: a sheet opened right after cues were sent to it always has the send in its undo history (it could be missing).

## [1.0.0-beta.11] - 2026-12-20

### Added
- **Music folder** is watched while Cue Desk is open. A new mix is filed under its cue as the version in use, and a newer export of a loaded track replaces it (an export saved over the same file is read again). Each time, a window says what came in, and one Undo takes it back. Trims, level, fades and GO timings stay.
- Audio panel: right-click a clip › Transition to a copy at the caret. A copy of its file goes on a new lane just below, starting on a new GO from the point the caret marks; on that GO the rest of the original goes silent.
- Audio panel: ▶ Start here — an extra audio file in a cue can start on any GO whose line crosses it (right-click the joint); ✕ No longer start it here leaves it waiting, shown dashed with "no GO starts it". Rehearse, the rehearsal file and the QLab export follow it.
- Audio panel: every audio file in a cue can have its own loops and its own fade down / fade back up, fade & pause / resume and leave-the-loop GOs, set the same way as on the cue's first file. They act on that file alone, in Rehearse, the rehearsal file and the QLab export.
- Several audio files in one cue. ⌥-drag a clip in the Audio panel, or drag a file from Loaded audio onto a cue's clip or into the space beside the clips (hold ⌥ for a new version, or beside the clips a new cue, instead), and the cue plays another file: it looks like any other clip, on a lane of its own, with its own trims and fade-in. The cue's GOs act on every file: its GO starts them all, its Out GO fades them all, fade down/up and pause/resume take them all. Outside the Audio panel the cue looks as it always did (Rehearse shows it as one playing row); the QLab export gives each file its own Audio cue in the same GO group. Right-click a file › Remove this file takes it out again.
- Several loops in one cue: draw a loop on the strip above a clip, then draw another after it. Right-click a later point › ⟲ Leave the loop (or use the pin or GO bar) to add a GO that leaves the loop that is playing; the music plays on into the next loop. Rehearse, the test GO and the QLab export follow it: the QLab Audio cue gets one vamp slice per loop and that GO a Devamp cue (a QLab licence is needed for Devamp). Several loops play without the loop cross-fade.
- QLab export: when the clips on one GO have different fade shapes, each Fade cue is named with its own shape (curved or linear) instead of one cross-fade style for the GO.
- Audio panel: synced switch on a GO. Click the playing clip's pin on a GO › ⇆ Synced switch to, and choose another music clip or one of the cue's versions; or pick both clips, select the GO and press ⇆ Synced switch in the GO bar. The other audio runs silently in step from the clip's start (dotted orange outline, "silent until GO n", ▷ where it starts) and cross-fades in on that GO (⇆ on both).
- Audio panel: each clip has its own lane. Projects where several clips share a lane are converted when the panel shows them (one step you can undo; nothing about playback or GO numbers changes). A clip dragged or copied onto a lane that already has a clip goes onto a new lane just below it.
- Audio panel: GO pins sit in the middle of each clip's waveform.
- Audio panel: moving a GO in the panel only changes its timing; GOs never move on the script from the panel. Choosing Fade out on another GO moves the fade to that GO's moment and leaves the cue's own GO on its script word.
- Audio panel: select GOs and clips together. ⇧-click adds or removes a clip or a GO (a selected GO's flag gets an orange ring); drag any selected item and the whole selection moves in time, so a GO and a clip keep their relation. A click on an empty part of the lanes clears the selection. The GO bar is now always one row above the lanes, so selecting a GO no longer moves the lanes. (A GO that starts a cue stays on its script word.)
- Audio panel: while dragging a clip, hold ⌘ (Ctrl on Windows) to keep its time and only change its lane, or ⌥ (Alt) to drop a copy: another file of the same cue, playing from where you drop it. You can press or let go of either key in the middle of a drag. A "+ new lane" row appears under the last lane while you drag; drop a clip there to give it a lane of its own.
- Audio panel: drag a lane by its ⠿ grip to move it up or down; its clips go with it. Unnamed lanes are numbered top to bottom, so they renumber when moved; a renamed lane keeps its name.
- Audio panel: what each GO does to each clip. Wherever a GO line crosses a clip there is a small pin: a dashed + when the GO does nothing to it, or a sign for what it does (▶ start, ↘ fade out, ■ stop, ↓ fade down, ↑ fade back up, ‖ fade and pause, ⏵ resume, ⟲ leave the loop). Click a pin for that clip's choices on that GO. A GO bar above the lanes selects a GO, applies an action to the picked clips and lists what the GO does, each with ×; ⛓ Same fades keeps every fade on that GO one length and shape. Right-click anywhere on the lanes for a new GO at the caret (a short line that follows the mouse and snaps to GOs and clip edges) or at the playhead, or to move the playhead there.
- Audio panel: each clip's fades are its own. A round handle at the top of the clip sets a fade's length, the fade is drawn in its shape across the waveform, and a small toggle inside it switches between equal power (curved) and equal gain (linear). Fading one clip in on a GO no longer changes the fade-out of the clip leaving on it.
- Audio panel: a GO is a moment on the timeline. Drag a clip left or right and its GO stays put: dragged left, the GO starts the clip later in its file (the part before the GO line stays on the clip, silent); dragged right, it starts after its GO. Dragging a clip's left edge trims it while the waveform stays where it is.
- Audio panel: lanes are always there (a new project starts with Lane 1); a clip shows a hand when you can move it; the volume line shows its level in dB when you point at it or drag it, and ⌘/Ctrl-double-click puts it back to 0 dB.
- Inserted lines, part two: a new cue, SFX or visual made while an inserted line is selected starts on that line; Rehearse, the trigger sheet and QLab notes name its words; on PDF scripts inserted lines can be clicked, right-clicked and have GOs dragged onto them, in the rehearsal file too.
- Inserted lines now behave like the script's own lines: the same pointer, a click selects them, and GO markers and stage moves can be dragged onto their words (they stay there after saving; if the inserted lines are removed, they go back to the line the insert belonged to).
- Imported staging suggestions now show on the script, outlined in blue like other suggestions: a suggested new move appears as a move of its own, and a suggested change splits that move's picture and number into "now" and "new". Accept or drop them in the Stage panel; an accepted change becomes the move's newest entry, marked "imported" with the date it was suggested.

### Changed
- Loaded audio lists only the files in use: loading a newer file into a cue replaces its row instead of adding another. Older versions stay with the cue, so you can still switch back to them.
- Audio panel: while a right-click menu is open, the caret stays where it was, also after a right-click on the ruler, and it now shows on the ruler too.
- The rehearsal file's Settings is now the same page as Cue Desk's, with a side column and search: appearance, how the script looks, the stage pictures, your name, the thin timeline and the tour.
- Audio panel: the Loop and Copy buttons are gone (draw loops on the loop strip; ⌥-drag copies). ⌘/Ctrl-C copies the picked clips and ⌘/Ctrl-V pastes them at the caret, each on a new lane so nothing overlaps.
- Audio panel: a loop's cross-fade shows as a labelled button after the loop ("1.0 s cross-fade"): drag it sideways to change the length, with the fade-shape button beside it. Loop labels read in dark mode.
- Audio panel: the New GO menu is smaller — New GO at the caret, New GO at the playhead (each showing the GO it would make) and Move the playhead here — and it also opens from a right-click on the time ruler.
- Audio panel: much faster — drawing the lanes is about 20 times quicker, so hovering and dragging clips stay smooth.
- Audio panel: scrolling through lanes is smooth again: the lane names and the lanes move together, and the time ruler with its GO markers stays fixed above them.
- Audio panel: the GO bar at the top reads like the approved design: the selected GO and its time with its actions (Start here, Fade out here, Stop here, …), a line saying what that GO does for the picked clips (each with × to take it off), and a line saying what is selected. The GO button lists the GOs to pick from.
- Audio panel: loops have a lighter look (a hatch on the clip, a slim bar with round handles above it); the empty loop strip says how to draw a loop.
- Audio panel: picked clips get a soft glowing outline that changes slowly, and only clips you picked in the panel show it (the selected cue no longer looks picked on its own).
- Audio panel: lanes and clips are thinner, and a clip's waveform grows or shrinks with its volume.
- Audio panel: a clip can be dragged by its faint part (the part of the file that does not play) too.
- Audio panel: when there are more lanes than fit, the lanes scroll under the time ruler, so the GO markers stay in view.
- Audio panel: right-clicking a GO marker opens a small menu (move the playhead to it, or delete it) instead of deleting it straight away; the panel's menus are smaller, and a joint's menu names the clip, the GO and where in its file the GO crosses it.
- Audio panel: the ↓ Fade… and ↘ Fade out buttons are gone: right-click a clip for a new GO at the playhead (or where you clicked) that fades it out, fades it down or pauses it; for GOs already there, use the pins or the GO bar. Right-click a clip with a loop to remove the loop.
- Audio panel: a cross-fade is drawn as an orange link from one clip to the other at its GO, with a label showing the GO and the fade length, whether the clips are on the same lane or not.
- Audio panel: a clip keeps its whole file. Where a GO or fade-out stops it early, the rest stays on the clip, faint (solid = heard, faint = silent). A cue that cross-fades in on the previous cue's GO now sits on the same line instead of dropping a row.
- Audio panel: only a click on the time ruler at the top moves the playhead. Clicking a clip selects it (hold and drag to move it), and clicking empty lanes clears the selection, without moving the playhead. The rehearsal file works the same way.
- Audio panel: clips have rounded ends with their name on a soft label, and GO flags are small rounded pills centred on their line, easier to read.
- Deleting a cue or SFX that has audio no longer asks first: its files go to Loaded audio, so nothing is lost (Undo brings everything back).
- Character colours are one brighter set: speakers' names on the script now match the vivid colours of the stage directions (new characters get them too).
- Character names in their staging colour: speakers who are not set up as characters get an automatic colour; Stage › Set up starts with the script's speakers as characters in those colours, so they can be changed there; a character picked from a speaker keeps that speaker's lines after it is renamed.

### Fixed
- Export rehearsal file: the show includes only the audio its cues, stingers and SFX use, without older versions or Loaded audio. Mixes played from the music folder are now included too, so they play in the rehearsal file.
- Escape with a menu open now only closes the menu; it no longer also deselects the cue and empties the Audio panel.
- Audio panel: a GO you have just added (not applied yet) no longer merges with a later GO in the panel.
- Audio panel: the caret and the line saying what is selected can be seen in dark mode.
- Audio panel: a second loop drawn on a clip is added and shown straight away (a loop drawn before the first one used to replace it, and one the music did not reach yet was not shown).
- Audio panel: dragging the copy row of a transition marker (from an older project) moves that copy, not the cue above it.
- Rehearsal file: Settings opens again for a show whose stage is set up but has no moves yet.
- Drop-down lists (in Settings and everywhere else) close again when you click them a second time, like the other menus.
- QLab export: a fade down or fade & pause on music that loops with a cross-fade now fades (and pauses) the loop too, not only the part before it; resume brings back what was paused.
- Audio panel: the ▶ pin at a clip's start no longer blocks its trim edge: drag there to trim, click without moving to open the pin's menu.
- Audio panel undo: ↶ and ⌘Z undo whatever you did last in the panel, whether a change not applied yet or a saved one (moving a clip to another lane, a copy, a synced switch, Apply). They stay available after Apply, and undoing Apply brings its changes back so you can adjust and apply them again. A cue that an undo brings back shows in the panel again.

### Removed
- Audio panel: the ⤳ Marker and ⤳ Plain copy buttons are gone; ⌘/Ctrl-C and ⌘/Ctrl-V copy clips, and Transition to a copy at the caret does the rest. Markers in shows saved before still play in Rehearse and the rehearsal file and still export to QLab, and you can still set or remove them.

## [1.0.0-beta.10] - 2026-12-19

### Added
- Settings › Initials in margin pictures: each character's initials in their token instead of a plain dot (two letters when two characters would share them). The Stage panel uses the same initials. In the rehearsal file too.
- Settings › Big zone abbreviations: the stage positions' short names drawn bigger and centred in their zones, in the Stage panel and the margin pictures. In the rehearsal file too.

### Changed
- Stage: clicking an italic direction printed in the script no longer opens the Stage panel; the move's square on the script does that.
- Feedback: a sub-tab (Script, Audio, Stage) shows only while it has something to address, and the Feedback tab itself hides once everything is addressed.

### Fixed
- Stage: after clicking a stage direction (a move's square), the squares no longer grey out until the pointer moves.
- Timeline: an SFX or stinger that shows only its pill now sits evenly in its ring on all four sides.
- Stage: clicking a move's square (or its tag) on the script a second time now unselects it and closes the Stage panel; every further click toggles again. In the rehearsal file too.
- Settings › Character names: names now take their staging colour even when the character was typed differently from the script (accents, lower case, a colon), and also when the name stands on its own line above the speech. In the rehearsal file, choosing from its drop-downs now works.
- Hiding or showing the staging (zoom bar): the scene bands and audio marks now move together with the page as it slides, instead of lagging behind and catching up. In the rehearsal file too.
- Stage: a move's start can be ⌘-dragged onto inserted lines (it lands on the line they belong to), and the pointer over inserted lines no longer changes to a menu cursor. In the rehearsal file too.

## [1.0.0-beta.9] - 2026-12-15

### Added
- Stage: clicking a stage direction in the script opens it in the Stage panel (its move, or the whole stage); clicking it again closes the panel. In the rehearsal file too.

### Changed
- Stage › Set up › Characters: a colour picker (eight colours or any other) and a drop-down of the script's speakers for each name, instead of the colour changing on every click.

### Fixed
- Stage panel: "+ Character" is now a menu of its own (✓ marks who is in the move; a second click closes it), so picking a character works in the rehearsal file too.
- Rehearsal file: suggested moves work as moves do in Cue Desk: numbered in script order (not B0), characters start where they were and show their arrow, a suggested change can add a character (who now appears in the panel and on the margin picture), and the margin picture shows your suggested change.
- Clicking a selected stage direction again closes the Stage panel and unselects it; a click while the panel is closing opens it again instead of being lost.
- Stage: moving a character in an earlier move no longer moves the bend of their next arrow; the bend point stays where it was on the stage.
- Hiding or showing the staging (zoom bar) no longer makes the script jump elsewhere and back: the line at the top stays put while the page slides.
- Settings › Character names now works on PDF scripts: each speaker's printed name takes their staging colour.
- Right-clicking inserted lines opens the line's menu (with Stage move here and Edit inserted lines…) instead of the edit window, like crossed-out and overwritten lines, in Cue Desk and the rehearsal file; the hover note is gone.
- Rehearsal file: suggested stage moves show on the script with their margin pictures like moves, also in a show that has no moves yet.
- Desktop app (with the new installer): a Complete licence (Audio + Stage) is recognised as Complete; the app now passes every module in a licence to the page, so modules added later work without a new installer.

## [1.0.0-beta.8] - 2026-12-15

### Changed
- Stage panel: the characters in its default view are cards (token, name, how many moves they are in and the first one) instead of colour squares over the names.
- Stage panel: a lighter look, with hairline zones and plain labels, a quiet audience edge instead of the black bar, the move's label in its colour, and softer history cards.
- Stage: a margin picture's number moves to a free corner so it never covers a character, and is left out when no corner is free.
- Stage: margin pictures sit on white cards with a soft shadow and a ring in their move's colour, so they stand out in light mode; their number is a coloured badge.
- Stage: each move has its own colour, shared by its tag, underline, leader and margin picture. Leaders are solid lines that run in their own lanes, so moves close together never share a line, and hovering a move fades the others.
- Editions: what was Complete is now called Audio; Complete is Audio plus the coming Stage module, and Stage (Next plus Stage) is its own edition. Existing licences keep exactly what they had.
- Search: matches are amber and the current one is orange and pulses twice, in light and dark mode, so it is easy to spot. Searching ignores accents and case (παιδι finds παιδί) and treats final ς as σ.

### Fixed
- The Stage Panel button shows its icon, like Audio Panel.
- Rehearsal file: the Stage Panel button is always there for a script show; if the show has no staging yet, the panel says who sets it up.
- Rehearsal file: the light/dark button showed the sun and the moon at once; it now shows the one for the current mode.
- Dark mode: words found with the search box are highlighted on the script again (the highlight turned light on the white page).
- Dark mode: the box around the standing-by GO's word, the reading line, deleted-line marks and selected cue bands keep their light-mode colours on the script page, which stays light, so they are easy to see again.

### Added
- Audio panel: lanes of your own, as in the approved design. "+ Lane" (beside Snap) puts every clip on Lane 1; more lanes are added at the foot of the Lanes column, named by double-clicking, and moved or removed from their ⋯ menu. Drag a clip (or its grip) onto another lane. Each clip shows the GO that starts it; a GO that starts clips while another plays on gets a bold line in their colour; a cross-fade between lanes is drawn as a dashed link with its GO and length; during a test GO run, clips whose GO hasn't come yet are hollow. Loaded audio is a panel button, dark when open, showing how many files are not on a clip.
- Script: at high zoom a slim scrollbar appears along the bottom of the script, so wide pages can be scrolled sideways with a mouse too (rehearsal file too).
- Settings: Stage picture shows the imported picture of the set or only its zones, in the Stage panel and the margin pictures (rehearsal file too).
- Settings: Audience edge in margin pictures (off by default) adds a quiet audience edge to the small stage pictures beside the script, in the rehearsal file too.
- Stage set-up: while you drag a zone, pink guides show what it lines up with and the gaps in pixels on each side, like Figma. Zones snap to the stage's centre line and to mirror positions of other zones, for symmetry; hold ⌥/Alt to place freely.
- Stage: drag the handle in the middle of a move's arrow to bend it (around furniture, along a wall); double-click it to straighten. Bends show in the margin pictures, carry into a new entry, and can be suggested from the rehearsal file.
- Script zoom bar: two buttons beside the crossed-out one hide the staging (move tags, leaders and margin pictures) and the audio (cues, GOs, sound effects, markers) on the script, and show them again. Also in the rehearsal file.
- Settings: zone names (none, short or full) and zone lines in the stage's margin pictures, also in the rehearsal file. Each zone gets a short name in Stage › Set up, made from its name unless you type your own.
- Stage: ⌘-drag (Ctrl-drag) a move's tag onto another word to move it; the word is boxed as you drag, like a GO marker. In the rehearsal file this works on your own suggested moves.
- Settings › Margin pictures: Small, Medium or Large stage pictures beside the script (in the rehearsal file too).
- Stage set-up: a 4-zone preset (Up and Down, Right and Left).
- Stage: right-click a line and choose Stage move here to add a move on the word you clicked; in the rehearsal file, Suggest a stage move here.
- Settings › Script › Character names: plain, in each character’s staging colour, or colour and a soft band beside their lines. Your own view setting, in the rehearsal file too.
- Rehearsal file: the staging shows (pictures beside the page, a Stage Panel button), and moves can be suggested: a change to a move (drag the characters) or a new move on a word. They go with your notes and arrive in Cue Desk under Feedback › Stage, each with ✓ / ✕, and Accept all.
- Stage: moves on words. + Move in the Stage panel, then click the word that starts it. Each move gets a small stage picture beside the page, joined to its word; click it to open the move in the Stage panel, drag the characters to where they go (a dashed ring shows where they were), and keep one history entry per rehearsal (+ New entry copies the latest).
- Stage (first part): a Stage Panel beside the Audio Panel. Set up the stage once per project in its own window: a bird's-eye picture of the set (drop it in and crop it), or no picture at all; zones from a preset or your own, moved and stretched by hand with gentle snapping, each renamed as you like; and the characters (taken from the script's speakers). Moves on the script come next.
- Feedback tab: rehearsal notes are split into Script, Audio and Stage sub-tabs, each with its own count and an Accept all that takes everything in that section in one undo step.
- Audio panel: ↓ Fade… (or right-click a clip) adds two GOs that QLab can play: fade the music down while it keeps playing silently and bring it back up where the music has got to, or fade it out and pause it and resume it later from where it paused. Removing one removes its pair.
- Audio panel: click a clip to pick it, Shift-click to add more, or drag a box across the empty lanes; a plain click on the empty lanes still moves the playhead.
- Audio panel: ⇄ Synced crossfade is always in the toolbar (greyed until two clips are picked, and in the right-click menu). The second clip's audio becomes a version of the first cue: both start together and a new GO cross-fades to it at the same point in the music.
- Rehearsal file: lines you crossed out can now be suggested back (right-click › Suggest bringing it back). They show blue and readable there, travel with the rehearsal notes, and in Cue Desk ✓ brings the lines back while ✕ keeps them crossed out.
- Rehearsal file: a full screen button in the top bar (or press F), like a video on YouTube. Inside a page that doesn't allow it, it says to open the file in its own browser tab.
- Rehearsal file: drag either edge of the script map to make the GO list wider or narrower, as in Cue Desk; the width is remembered on that computer.
- ⌘⇧O (Ctrl+Shift+O on Windows) reopens the project you closed last, like reopening a closed browser tab.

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
