# Tekken 4 Online

Tekken 4 (PS2, USA SLUS-20328) running natively on Windows, playable online with rollback netcode.

This page holds the **downloads**. The source code is in the team repository
[PS2recomp-swiss-team/tekken4-recomp](https://github.com/PS2recomp-swiss-team/tekken4-recomp/tree/us-slus20328)
(branch `us-slus20328`).

## Status: public beta

- It has its own launcher: build the game, play offline or online, set up controllers and get updates.
- Online: quick match, rooms, challenges, ranked with an account, or Play by IP.
- Log in with your **T5DR Online** account or play as a guest. Ratings and history are separate per game.
- Widescreen fights (16:9, turn it on in **Settings**; menus and movies stay 4:3), higher resolutions, keyboard and
  controllers.
- USA version (SLUS-20328 v1.00) only. The European (PAL) and other versions do not work.
- **Play by IP** is new and has only been tested with two games on one PC. The host opens UDP port 7400 in the router,
  or both players use the same VPN. Tell us how it goes.

More limits: [known issues](https://github.com/PS2recomp-swiss-team/tekken4-recomp/blob/us-slus20328/docs/KNOWN_ISSUES.md).

## How to play

1. Download `Tekken4-Online-v0.1.8-Windows-x64.zip` from the
   [latest release](https://github.com/TheWishin/Tekken4Recomp/releases/latest)
   and extract the whole zip into a new, empty folder.
2. Open **Tekken 4 Online.exe**. This file is Python's own signed program (so it has Python's icon) and only opens the
   launcher.
3. On **Build**, choose **your own** Tekken 4 USA disc image (ISO) and press **BUILD GAME**. It takes a few minutes.
   Keep the ISO where it is: the game reads it while you play.
4. Play offline, or open **Play online**. 0.1.7 and 0.1.8 play together; with any other version both players need the
   same one. If an update changes the game, the launcher asks you to build it once more.

Everything the build needs is in the zip. No BIOS or game files are included or downloaded.

You need Windows 10 or 11 (64-bit), 4 GB RAM, about 4 GB of free space besides your ISO and a graphics card with
OpenGL 4.3. OpenGL 3.3 cards can try it, but we have not tested a real old card yet.
Older 4-core processors (about 2012-2014) can drop below 60 fps on heavy stages.

**Updating from 0.1.7:** press **Check for updates** in the launcher. The game did not change, so you can play at once;
only OpenRecomp-FGC asks for one more build. If Windows already removed your old start file, open **Tekken4.cmd** and
update from there.

**Updating from 0.1.6:** update [OpenRecomp-FGC](https://github.com/TheWishin/OpenRecomp-FGC/releases) to 0.1.10 first,
then update Tekken 4 in it and build the game once more. Your settings and saves stay.
0.1.6 cannot play online with newer versions.

**Other launchers:** [OpenRecomp-FGC](https://github.com/TheWishin/OpenRecomp-FGC/releases) can install, build and update
Tekken 4 for you. RecompLauncher, a separate program by another team, can use the Windows x64 zip.

## Releases

From 0.1.7 on, each release has two zips:

- `Tekken4-Online-v0.1.8-Windows-x64.zip`: Tekken 4 with its own launcher. Take this one if you are new.
- `OpenRecomp-Tekken4-v0.1.8.zip`: the same game together with OpenRecomp-FGC.

`SHA256SUMS` and `SHA256SUMS.sig` are for checking the download. You do not need them to play.
Tekken 4 Online and OpenRecomp-FGC only install updates signed with the project's release key.

## Problems

Press **Report a problem...** in the launcher. It can send the report to the developer or save it as a zip.
You can also open an [issue](https://github.com/TheWishin/Tekken4Recomp/issues) here: say what you were doing and attach the zip.
Never send your disc image, game files, saves or login files.

Tekken is a trademark of Bandai Namco Entertainment. This is a fan project; you need your own copy of the game.
