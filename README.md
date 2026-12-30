# Link Across Ages

Link Across Ages adds a Game Boy quick item to Ocarina of Time Remake. Use it to choose from 24 Zelda entries, play a compatible title and return to OoTR.

**[Download the Windows installer from Releases](https://github.com/Insnzmb/Link-Across-Ages/releases)**

## What's new in 0.9 Beta 3

- Classic OoT and Majora's Mask have a leave menu. The handheld return prompt can retry after a missed frame.
- The Items page skips empty widgets when moving focus.
- The MM scheduler gives ready threads a turn before another overdue video interrupt. The GPU path adds a missing raster shader and changes how it handles pending compute and shared memory.
- The installer uses the supplied N64 headers. It checks the generated files against the release hashes before opening Longshot's native mod approval. The session review has a visible window.

## Install

1. Use Windows x64, an AVX2 CPU, a Vulkan GPU, Python 3.12 x64 with Tcl/Tk, Git for Windows and official Longshot 4.3.0. Choose a drive with at least 30 GiB free.
2. Extract the installer ZIP to a new writable folder. Read `START HERE.txt`, then run `START HERE.cmd`. Keep any older install and saves separate. Beta 3 has no automatic save migration.
3. Choose your own compatible OoTR NUP, Classic OoT NTSC 1.0 and Majora's Mask US revision 1. These inputs are required for the local build. Other games are optional.
4. Select **Install Beta**. Follow the console and review Longshot's native permissions. After installation select **Play Installed Beta**, choose the new `READY.json` and review the cores for that session.

## Controller

Save in the guest game before leaving. Release the triggers first.

- Classic OoT, Majora's Mask, Master Quest and GameCube titles use RT for Z. Hold LT alone for half a second to open the leave menu.
- On handheld cartridges and the other external titles, hold LT and RT together for half a second.
- Release the triggers. On the prompt press A to return or B to cancel. Confirmation does not replace a save.

## Test status

This is an experimental independent Longshot integration. The two N64 modules linked locally and the assembled mod passed file checks. A clean installation through gameplay is still unverified. Title availability depends on compatible local inputs and runtime support. The five Switch entries use original Switch software. Switch 2 editions are outside this guest runtime.

The installer includes corresponding source, licenses and credits. Supply your own game and system files. Report the beta version, GPU, game, region and first failure. Keep personal paths, ROMs, generated binaries, keys, firmware, music and saves out of reports.

This unofficial project is unaffiliated with Nintendo and Longshot's developers.
