# VI-Engine

![VI-Engine](docs/images/banner.png)

**The engine that runs Story Mode on your Windows PC.**

> Unofficial fan project. Not affiliated with, endorsed by or connected to Rockstar Games or Take-Two Interactive. No game files are included or linked here: you need your own, legally obtained copy of the game.

## What is VI-Engine?

The game was made for consoles. VI-Engine lets your own copy of the console version run on a Windows PC. It loads the game's program, stands in for the console's system, and translates its graphics to DirectX 12 for your graphics card.

On top of that, it adds what a PC player expects: upscaling, frame generation, HDR, keyboard and controller support, full graphics settings, a benchmark and mods. VI Launcher gives you all of it in simple menus.

VI-Engine was called VI-AIO (and VI-SP) up to version 1.3.1.

## Version 1.4: Performance Test

This version is a public test of the new engine in Story Mode. We want to know how it runs on your PC.

1. Download it from Releases and install it.
2. Run **Settings > Benchmark**.
3. Share the result with your graphics card, RAM and resolution on Discord or in an issue.

## Features

### Engine

- **Shaders decoded from your own game files.** 94,999 pipelines are rebuilt with no cache to download, and the menu and the world are prepared before you press Play.
- **Less stutter.** Textures are prepared and loaded in the background, and graphics memory grows ahead of time.
- **Automatic profile for smaller PCs.** The heaviest options you left at default are lowered to suit your graphics memory:

| Graphics memory | What happens |
| --- | --- |
| 8 GB or less | Light profile: ray-traced shadows, tessellation, hair, water and soft shadows lowered |
| 10 to 12 GB | Medium profile: a few heavy options one step down |
| 16 GB or more | Nothing changes |

With 16 GB of RAM or less, textures are also limited to high. Your own settings always win.

### Graphics

- **Upscaling:** DLSS (NVIDIA RTX) or FSR, with the usual quality modes or a fixed render height from 540p to 1800p. The launcher shows the real sizes, for example `1440p (2560x1440 -> 3840x2160)`. It is off by default.
- **Frame generation:** DLSS (GeForce RTX 40 and RTX 50 only), FSR, or the launcher's own.
- **Low latency:** NVIDIA Reflex, and AMD Anti-Lag 2.
- **HDR**, field of view, shadows, lighting, textures and every other option of the game.

### VI Launcher

- **Story Mode in one click:** continue your game or start a new one.
- **Real values:** every option shows what the game really uses, with a plain explanation beside it.
- **Two modes:** Quality, or Performance for most PCs.
- **Controllers:** Xbox, DualShock 4 and DualSense work over USB and Bluetooth, without Steam or DS4Windows.
- **Keyboard:** change any key or mouse button.
- **Discord:** shows "VI-Single Player" with your play time. No account to link, and you can turn it off.
- **6 languages:** English, French, Russian, Italian, Spanish and German.

### Benchmark

Start it from the settings and play normally. The game closes by itself, then you get your average, minimum and maximum FPS, 1 % and 0.1 % lows, stutters, and GPU, VRAM, CPU and RAM use. **Copy for Discord** puts the report in your clipboard.

### Mods

The `Content\mods` folder comes with ScriptHookVI, a readme and an example mod that is switched off.

| Kind of mod | Where it goes |
| --- | --- |
| Script mod | `Content\mods\<ModName>\<ModName>.asi` |
| Native mod | `Content\mods\<file>.dll` or `.asi` |

Turn mods on or off in **Settings > Advanced**. To write your own, start from mods-example/.

## Requirements

- Windows 10 or 11, 64-bit
- An AMD, Intel or NVIDIA graphics card with DirectX 12 and up-to-date drivers
- Your own, legally obtained copy of the game

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [VI-Engine-x64.7z](../../releases) | Run installer → launch VI Launcher |

- If SmartScreen appears, choose **More info**, then **Run anyway**: the setup is not code-signed.
- Choose where to install VI-Engine. It has its own folder, away from your game.
- Select your game.
- Start **VI Launcher**. The first start prepares the shaders and takes longer.

**Coming from VI-AIO?** The setup finds the old version in your game's folder, removes it, and moves your saves if you say yes. Your game files are not touched.

**Check your download:** run `Get-FileHash` on the setup in PowerShell and compare it with the SHA-256 file of the release.

### Folders

```text
VIEngine\
  VI Launcher.exe
  Content\App\       the engine (VIEngine.exe) and its runtimes
  Content\Config\    launcher settings
  Content\Data\      saves, game settings, benchmark results
  Content\cache\     shaders and pipelines
  Content\mods\      your mods
  Content\logs\      logs
```

### Uninstall

Go to **Windows Settings > Apps > VI Launcher > Uninstall**. It removes the whole `VIEngine` folder and asks what to do with your saves: leave them there, or move them where you want. Your game is never deleted.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| The game does not start | Turn on **Settings > Advanced > Logs**, try again, then send the `Content\logs` folder |
| Low FPS | Choose Performance mode, turn on DLSS or FSR, or turn on **Extra performance** |
| Textures missing or popping | Turn on **Video memory saving** |
| A mod does not work | Send `Content\mods\ScriptHookVI\ScriptHookVI.log` |

Ask for help on Discord or open an issue.

## Multiplayer

Multiplayer is a separate project, **VIMP**. It is still in development and is not part of this version. Follow it on vimp.fr and in its repository.

## License

This repository is distributed under the GNU GPL v3.
