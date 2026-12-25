# DIALSNOW release notes

> Callers type /SNOW anywhere on The Major BBS v10 and it snows on their screen
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALSNOW\DIALSNOW.RLN.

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
