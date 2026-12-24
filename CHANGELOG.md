# Changelog

All notable changes to Transcoder are documented here. Version numbers match GitHub releases (`v*` tags).

## [Unreleased]

**Developer**
- `release.sh` no longer waits for CI. It stops only when the commit's CI run has failed, or a job in an unfinished run has, and warns when CI has no result yet, or when GitHub had no runner for a job and marked the run as failed for it. It still runs the test suite itself before it builds.
- CI's Mac tests run only when they are started by hand, with `gh workflow run ci.yml`. `release.sh` still runs the full suite before it builds.
- `release.sh`'s syntax is checked on every push and pull request, with the other scripts.
- The shared-files check compares against Downlord too, the tenth app that carries them.

## [0.2.3] — 2026-12-24

Transcoder's errors say why a file failed, whatever its tags are written in.

**Fixed**
- **An error keeps FFmpeg's reason when the file's tags are not UTF-8**, such as an accented title written in Latin-1 by older software. One such byte in FFmpeg's log discarded the whole log. `FFmpegProcess.swift` is shared with WaxOn/WaxOff and ClipHack, where the same bug failed the file.
- **An app kept on another drive can update itself.** The updater read its free space as 0 there and said there wasn't enough disk space to install the new version. It goes by the plain free-space figure when macOS gives 0 for the other one.

**Developer**
- CI tests with Xcode 27.3, the version releases are built with, in place of 27.0.
- `release.sh` re-checks that nothing else has moved the clone's `HEAD` before each commit and the push, and commits only the release's own files.

## [0.2.2] — 2026-12-10

MP3 conversions use LAME 4.1.

**Changed**
- **LAME 4.1.** MP3 conversions use LAME 4.1, up from 4.0. At a constant bitrate it no longer strengthens its noise shaping, so an MP3 can differ slightly from one 0.2.1 made: over five test files at the default settings, loudness is the same and true peak moves by 0.1 dB at most. Every other format comes out as before: AAC, Apple Lossless, FLAC, WAV and AIFF files are byte-identical, and Opus files decode identically. The build is otherwise the same FFmpeg 9.0.3, now recipe revision r6 (`ffmpeg-deps-9.0.3-audio-opus-arm64-r6`).

**Developer**
- **The self-updater's disk image tests skip when hdiutil cannot mount the image**, as they already did when it could not build one. On macOS 27, hdiutil sometimes stalls while it mounts an image (once for ten minutes on a local run). On GitHub's macOS 27 runner, a mount that stalled reached its two-minute deadline and failed `testACopyPastItsDeadlineFailsStagingAndCleansUp` in DoublEnder and WaxOnWaxOff, because the mount's timeout looked like the copy's timeout that the test expects.
- `release.sh` refuses to release a commit unless GitHub's CI run for it finished green; `--allow-red-ci` overrides it.
- `check-shared.sh`, shared verbatim with the sibling apps, no longer compares Barkeep, which Dipstick 0.17 took in as its Homebrew window.

## [0.2.1] — 2026-11-30

Transcoder now bundles FFmpeg 9.0.3, and updating works while a sheet is open.

**Changed**
- **FFmpeg 9.0.3.** The bundled FFmpeg moves up from 9.0.2 to the newest bug-fix release on its branch. Converted files sound the same in every format: they decode bit-identically to 9.0.2's, and differ only in details such as the FFmpeg version written into them.

**Fixed**
- **An update finishes even with a sheet open.** If a sheet, alert or save panel was open when an update was ready to restart Transcoder, macOS refused to quit the old copy: the new version was already in place, but the old one kept running and never restarted. The update now quits and restarts Transcoder whatever is open. This takes effect from the update after this one, since the version you have now installs this one.

**Developer**
- `SelfUpdater.swift`, shared verbatim with the sibling apps, asks AppKit to quit for the relaunch and, when an open sheet is what refused, finishes the quit itself. A refusal from the app's own delegate still stands.

## [0.2.0] — 2026-11-19

Transcoder now looks like its sibling apps, and a few rough edges from an audit are gone.

**Changed**
- **The window follows the house style of FilmStrip, ClipHack and WaxOnWaxOff.** The settings pane is a narrow column with small capital labels, a line on what each format is for, and buttons for the bit depth and the channels. The queue rows show a percentage beside the progress bar and a **Reveal** button when a file is done. The empty queue shows what Transcoder does, with a drop area and an **Add Files…** button. Help is set out in sections, with a link to the manual.
- **The settings pane can be hidden.** Click the **Settings** button in the toolbar, or choose **View › Hide Settings** (⌥⌘S). Transcoder remembers the choice.
- **Save To is now Output Folder**, with **Choose…** and **Reset**, and you can drop a folder on it to choose it.
- **Cancel has a key:** ⌘. stops a batch.

**Added**
- **A failed row shows its whole message.** Hold the pointer on it, or right-click the row and choose **Copy Error Message**. The row shows only two lines of FFmpeg's reason.

**Fixed**
- **Quitting during a batch stops FFmpeg and deletes the half-written file.** FFmpeg could carry on after Transcoder quit and leave a file behind on its own.
- **Files dropped together are added in the order you dropped them.** Each file was added on its own, in whatever order macOS delivered them.
- **A dropped folder no longer pulls in the media inside packages**, such as a Photos library, a GarageBand or Logic project, or an app. A package dropped by itself is still looked into.
- **A read-only output folder is named in plain words**, before FFmpeg runs, rather than as "FFmpeg failed (exit 254) … Permission denied".

**Developer**
- **`Transcoder --snapshot <folder>`** draws the window in each state the manual pictures, from made-up rows, and saves the PNGs. The manual's screenshots are made this way now; README says how.
- **`release.sh` cleans up when a step inside a function fails.** It sets `POSIX_TRAPS` before its trap, so a failure there no longer leaves the version bump behind.

## [0.1.2] — 2026-11-13

Updating is sturdier. Most of this takes effect from the update after this one, because the version you have now installs this one.

**Changed**
- **Cancel stops an update at once.** While Transcoder was checking a download, Cancel waited for the check to finish.
- **A download that stalls is given up.** An update stops waiting when the download makes no progress for 30 seconds, or runs past 15 minutes, and offers the download instead. A slow connection could leave it waiting indefinitely.
- **An update stops early when the disk can't hold it.** It checks the free space as the download starts and again before the new version is unpacked, rather than failing partway.
- **A copy that can't update itself where it is says so up front.** On a drive that can't swap an app in one step, such as an exFAT or network drive, the prompt explains and offers **Download**. It used to download everything first and then fail.
- **The update prompt at launch no longer lands on work you've just started.** If you start a conversion while the check at launch is still getting ready, it says nothing, and the next launch offers the update again.

**Developer**
- `SelfUpdater.swift`, shared verbatim with the sibling apps, runs hdiutil and ditto with a deadline and real cancellation, and limits downloads by stall time, size and free space. All ten copies changed together.

## [0.1.1] — 2026-11-11

Fixes from a review of 0.1.0, and a way to convert a file again without adding it a second time.

**Added**
- **Convert Again.** Right-click a completed, failed or cancelled row and choose **Convert Again**, or click the new **Convert Again** toolbar button for every such row. The rows go back to Waiting, ready for the next Convert, with whatever format and settings you choose. The new output gets the next free name, so nothing is overwritten. Until now, the only way was to remove the row and add the file again.
- **More files are accepted:** `.dsf` and `.dff` (DSD), `.weba`, `.tak`, `.shn` and `.rf64`, which macOS has no audio type for, and `.wv`, `.ape`, `.tta`, `.mpc`, `.mka` and `.mkv`, which it recognises only when another app (such as VLC) is installed. Transcoder ignored all of these without a word, although its FFmpeg reads every one.

**Fixed**
- **A WAV file larger than 4 GB is no longer written broken.** FFmpeg wrote it with a header that cannot describe its size and reported success, so the row showed done for a file that players read as shorter than it is (699 s of a 720 s recording). Past 4 GB, Transcoder now writes RF64, the extension of WAV for large files. Smaller WAV files are as before.
- **An AIFF file larger than 4 GB now fails with a clear message instead of showing done.** AIFF cannot hold more than 4 GB, and FFmpeg wrote such a file with a broken header and reported success (a 960 s file read as 28 s). Transcoder now refuses it before it starts, with *Too large for AIFF*. If the source does not give its length, it checks the file afterwards and deletes it.
- **Remove no longer lets a batch convert a file you removed.** The row's context menu offered Remove during a batch, and the batch then converted the removed file out of sight. No row can be removed while a batch runs now, as the row's own button already said.
- **Settings saved by another version of Transcoder now load.** A setting added by a later version, or one this version does not know, made every setting go back to its default. Now each setting is read on its own, and settings saved by 0.1.0 load unchanged.
- **Cancel no longer marks files that you added during the batch as cancelled.** They wait for the next batch, as the manual says.
- **A file added twice in one drop, or through a symbolic link, is now queued once.**
- **A file that cannot be read now says why**, with ffprobe's own reason (for example *Invalid data found when processing input*), not only "ffprobe exit 1".
- **A missing output folder now fails with a plain message that names it.** When the chosen folder is on a drive that is disconnected, each row said only what FFmpeg could not write.
- **A long source whose container gives no length is no longer stopped after 10 minutes.** The limit for such a file is now 24 hours.

**Documentation**
- The manual says that MP3, like Opus, folds a surround source to stereo at *Same as source*. It describes Convert Again, the files Transcoder accepts, and what Transcoder does during a batch, and its Troubleshooting lists the new messages. The Theory of Operation describes the WAV and AIFF size limits, the probe, the time limit, the queue rules and how settings are read.

## [0.1.0] — 2026-11-10

The first release of Transcoder, an audio-only converter for macOS.

**New**
- Converts to MP3, AAC (M4A), Apple Lossless (M4A), FLAC, WAV, AIFF and Opus (OGG).
- Takes audio files, folders, and the first audio track of video files.
- Each format remembers its own bitrate, bit depth, sample rate and channels.
- A batch queue with progress for each file, Cancel, and Reveal in Finder.
- Tags and cover art come across. WAV and Opus keep the tags; neither has a place for a cover.
- Never overwrites: a name already taken gets a number.

**Documentation**
- A manual and a Theory of Operation at [sevmorris.github.io/Transcoder](https://sevmorris.github.io/Transcoder/).
