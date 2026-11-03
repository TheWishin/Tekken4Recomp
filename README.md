# Tekken 4 Online

Tekken 4 (PS2, USA SLUS-20328) running natively on Windows, playable online with rollback netcode.

This repository holds the **releases**. The source code lives in the team repository
[PS2recomp-swiss-team/tekken4-recomp](https://github.com/PS2recomp-swiss-team/tekken4-recomp) (branch `us-iso`).

## Status: public beta

- Native Windows build of the USA version (SLUS-20328 v1.00). Other versions (PAL SCES-50878) are a separate project.
- Online: rollback netcode, lobby with chat, quick match and challenges, or direct IP / VPN.
- Log in with your **T5DR Online** account. Ratings and history are separate per game.
- Not yet: ranked matches, widescreen 16:9.

## How to play

The easiest way is the **OpenRecomp-FGC** launcher, which installs, builds and updates Tekken 4 for you:
[TheWishin/OpenRecomp-FGC releases](https://github.com/TheWishin/OpenRecomp-FGC/releases).

1. Install OpenRecomp-FGC (Setup.exe or zip).
2. Choose Tekken 4 and let the launcher install it.
3. Select **your own** Tekken 4 USA disc image (ISO). No game data is included or downloaded.
4. Build (about 5 minutes the first time), then play offline or online.

Building needs Visual Studio 2022 Build Tools, Git, CMake and Ninja; the launcher checks them and tells you what is missing.

## Releases

Each release has `OpenRecomp-Tekken4-<version>.zip`, `SHA256SUMS` and `SHA256SUMS.sig`. The launcher only installs
releases whose signature matches the project's release key.

## Problems

Open an issue with the launcher's problem report (it removes names and paths).

Tekken is a trademark of Bandai Namco Entertainment. This is a fan project; you need your own copy of the game.
