# The-Incredible-Hulk-2008-Coop-Splitscreen
split screen campaign 
# The Incredible Hulk (2008) - Split-Screen Co-op (PC)

Two-player split-screen co-op for **The Incredible Hulk** (Xbox 360, 2008), running natively on PC. Built on
TekRantGaming's [Incredible Hulk Recompiled](https://github.com/TekRantGaming/incredible-hulk-recompiled) and the
[ReXGlue SDK](https://github.com/rexglue/rexglue-sdk).

**You need your own copy of the game.** Nothing from the game is in this download: no disc image, no game files and
no code made from them. The build script makes everything from your own disc image, on your own PC.

## Features
- Two players in split screen on one PC, each with his own controller. With one controller it plays as normal
  single player.
- Player 2 plays as Red Hulk (the game's own multiplayer model).
- Each player has his own radar showing both players.
- Respawn: a downed player comes back beside his partner after a short countdown.
- Mod menu (**LB + RB together**): health and jump height per player, boss hit strength, keep players together,
  spawn bosses / vehicles / soldiers, camera options and more.
- Frame-rate and streaming fixes so both players' areas load, together or apart.

## What you need
1. Windows 10 or 11 and two Xbox-style controllers.
2. Your own disc image of **The Incredible Hulk (USA) (En,Fr)** (title ID 534507F1) as an `.iso` file.
3. These free tools (install each with its default options):
   - [Visual Studio 2022 Build Tools](https://visualstudio.microsoft.com/downloads/) - in the installer tick
     **Desktop development with C++**, and under it **C++ Clang tools for Windows**.
   - [CMake](https://cmake.org/download/) - tick "Add CMake to the PATH".
   - [Git](https://git-scm.com/download/win)
   - [Python 3](https://www.python.org/downloads/) - tick "Add python.exe to PATH".

## Install
1. Unzip this download into a folder with no special characters in its path, for example `C:\Games\HulkCoop`.
2. Put your disc image (`.iso`) in that same folder, next to `BUILD_AND_PLAY.bat`.
3. Double-click `BUILD_AND_PLAY.bat`. It copies the game files out of your disc image, downloads and builds the
   open-source SDK, builds the game with the co-op mod, and starts it. The first time takes 30-60 minutes.
4. From then on, start the game with `PLAY.bat`.

You can delete the `.iso` after the first build; the game files are kept in the `game` folder.

## Settings
Screen size and resolution are in `play\incredible_hulk.toml`. Everything else is in the in-game mod menu
(LB + RB).

## Known issues
- The game can crash when quitting or loading while Player 2 is in the game.
- Work in progress: expect bugs.

## Credits
- TekRantGaming - Incredible Hulk Recompiled (MIT licence, see `LICENSE`).
- ReXGlue SDK by Tom Clay and contributors, partly derived from the Xenia project (see
  `sdk_overlay\LICENSE_ReXGlue.txt`).
- Co-op mod: DanDinosaur.

The Incredible Hulk is a trademark of Marvel. This project is not affiliated with Marvel, Sega or Edge of Reality.
