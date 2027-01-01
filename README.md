# mp-transmission

## Original project

- Original repository: https://github.com/bushbrother/mp-transmission
- Original author(s): bushbrother
- Licence: No licence file was found in the original repository; all rights remain with the author.
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

mp-transmission plugin for MediaPortal 1.39 (x86 and x64).

Ported to **MediaPortal 1.39** and built for **x86 and x64**. The plugin assembly is
AnyCPU, so the same DLL runs in both clients.

## Installation

Ready-made package: `dist/mptransmission-0.5.0.1-MP139.mpe1` - install it from MediaPortal
Configuration via *Extensions -> File -> Install package*. The package ships the plugin
DLLs only; the window layouts are maintained by the MediaPortal 1.39 skin projects.

## Building

Requirements: Visual Studio Build Tools (MSBuild) and a MediaPortal 1.39
installation (`C:\Program Files\Team MediaPortal\MediaPortal` for the 64-bit
client, the x86 installation path for the 32-bit client).

```
msbuild mptransmission/mptransmission.csproj /t:Rebuild /p:Configuration=Release /p:Platform=AnyCPU ^
  /p:MediaPortalInstallPath="C:\Program Files\Team MediaPortal\MediaPortal\"
```

## Status

* builds against MediaPortal 1.39 (Release) with 0 errors
* window 56345 opens and renders Current Torrents / Torrent Stats in the MediaPortal 1.39 Titan test client (no daemon configured)
* package passes release preflight and portable client smoke test

Origin and licence: see `NOTICE.md`.

<!-- final-verification-screenshots -->
## Screenshots

Curated fullscreen screenshots from the MediaPortal 1.39 end-to-end verification (mp-transmission, x64, 1920x1080, seeded test data):

| Skin | View | Screenshot |
| --- | --- | --- |
| Apollo | Interaction state | ![mp-transmission - Apollo - Interaction state](docs/screenshots/x64-Apollo-interact-02.png) |
| Apollo | Main window | ![mp-transmission - Apollo - Main window](docs/screenshots/x64-Apollo-main-01.png) |
| Ares | Interaction state | ![mp-transmission - Ares - Interaction state](docs/screenshots/x64-Ares-interact-02.png) |
| Ares | Main window | ![mp-transmission - Ares - Main window](docs/screenshots/x64-Ares-main-01.png) |
