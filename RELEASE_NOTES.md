# DIALSNOW release notes

> Callers type /SNOW anywhere on The Major BBS v10 and it snows on their screen
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALSNOW\DIALSNOW.RLN.

## v0.3.2 (2026-12-28) Nobody is logged off while away

> The starfield stays up until a key is pressed, unless the sysop sets a limit

Changed
- The screen saver and /AFK no longer end by themselves, so the BBS doesn't
  log those callers off for being idle. Version 0.3.1 ended them after 15
  minutes and an hour.
- Sysops who do want idle callers logged off can set a limit in minutes:
  `/SNOW SET IDLEMAX 15` for the screen saver, `/SNOW SET AFKMAX 60` for /AFK.
  0 is no limit, and that is how it comes now.

Updating from 0.3.1: Setup turns the old limits of 15 and 60 off. Another
number you set yourself is kept.

## v0.3.1 (2026-12-27) Starfield screen saver

> Callers who step away get a starfield until they come back

New
- **/AFK** (away from the keyboard): stars fly past until a key is pressed. A
  sign wanders over the screen with who is away, for how long, and a note if
  the caller typed one: `/AFK back after dinner`. `/SNOW AFK` does the same.
- **Screen saver**: callers who do nothing at a menu for 3 minutes get the
  starfield by themselves. It never starts in an editor, a chat or a game, or
  over a half typed line.
- **/SNOW STARS** shows the starfield for as long as the snow would last. Now
  and then it jumps to light speed.
- A page ends the starfield and stays on the screen. The screen saver doesn't
  come back by itself until the caller has typed something.
- The BBS doesn't count idle time while the starfield is up. So it ends after
  15 minutes, or an hour with /AFK, and then the BBS counts and logs the
  caller off as always. Both times can be changed.
- `/SNOW SET AFK` lists nine new settings: the command, the idle minutes
  (0 turns the screen saver off), how long it and AFK stay up, stars or snow
  while away, number of stars, speed, jumps, and the bottom line.

Changed
- "Can't start here" and "needs ANSI" messages say what to do about it.
- DIALSNOW.MSG has a new layout. Setup merges your edits into it, as always.

## v0.2.3 (2026-12-26) Whole pictures

> Rows no longer break at the right edge of the screen

Fixed
- The BBS wraps words in a line that reaches column 80, also in a full
  screen picture. Rows lost their right end, which landed at the start of
  the next row. DIALSNOW now places the cursor again before a line gets
  that long.

Nothing else has changed. Your settings and data stay as they are.

## v0.2.2 (2026-12-25) Now with music

> Two original winter waltzes

New
- **Music while it snows**: a quiet waltz, and a stormier one when WIND is 7
  or more. DialComm and SyncTERM play it with bass, chords and bells; they
  are asked when the snow starts.
- **N** turns the music off and on, and in other programs turns on ANSI
  music. Any other key still ends the snow. Each caller's choice is kept for
  next time, in DIALSNOW\DIALSNOW.SND.
- The music stops as the picture fades.
- New settings MUSIC and MUSVOL (volume), live like the others.

Changed
- The words on the bottom line now mention the N key. If you changed them,
  yours stay.
- DIALSNOW.MSG has a new layout. Setup merges your edits into it, as always.

Fixed
- `/SNOW SET` answers with the value it just set. It could show another number,
  although the setting itself was right.

## v0.1.1 (2026-12-25) The Dialsoft installer

> The same installer as DIALMENU, with the animated logo

- New installer and uninstaller: animated Dialsoft logo, live checks of the
  folder, a progress bar, and a last page that says what to do next.
- It finds the BBS on other drives, and notices by itself when you shut the
  BBS down.
- Updates keep what you changed in DIALSNOW.MSG. The old file is saved in
  DIALSNOW\BACKUP as well.
- Uninstall from Windows Settings > Apps. Your settings stay unless you
  tick the box to delete them.
- The module itself is the same as v0.1.

## v0.1 (2026-12-25) Let it snow

> First version

New
- /SNOW, a global command: it works at almost any prompt. A cabin, lit-up
  trees and a snowman appear under a night sky, and it snows.
- The snow piles up on the roof, the trees, the snowman and the ground.
- Any key brings the caller back to the prompt he was at. A page from another
  caller does too, so nobody misses one.
- /SNOW SET for sysops: 15 settings with explanations, changed live. Wind,
  number of flakes, speed, the greeting in the sky, the time limit, a key to
  lock it, the name of the command and more.
- No menu page needed.

Not tested yet
- This version passed its tests on a stand-in BBS but has not run on a live
  board.
