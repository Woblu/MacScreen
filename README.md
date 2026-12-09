# Toolscreen for macOS

A macOS port of [Toolscreen](https://github.com/jojoe77777/Toolscreen), the screen mirroring and overlay tool for Minecraft Java Edition speedrunning. Resize your game, add overlays, and use EyeZoom — all without OBS projectors or leaving fullscreen.

The settings, config files and in-game interface are the same as Toolscreen on Windows. This is an unofficial port; it is not made or supported by the Toolscreen developers.

> **Not approved by [speedrun.com](https://www.speedrun.com/mc) or [MCSR Ranked](https://mcsrranked.com/).** Don't use it for runs you submit or in ranked matches unless it has been approved. Libraries injected into the game have to be on the [legal DLL list](https://github.com/Minecraft-Java-Edition-Speedrunning/legal-builds/blob/main/legal-dlls.csv) (rule A.8.16), and this macOS build is not on it.

<p align="center">
  <img src="docs/images/screenshot.png" alt="Toolscreen screenshot" width="800">
</p>

## Features

- **Screen Mirroring** — Mirror parts of your screen to other monitors or positions with configurable capture zones
- **EyeZoom** — Magnify the area around your crosshair for precise ender eye readings
- **Mode System** — Create presets (Fullscreen, Thin, Wide, EyeZoom, custom) and switch between them with hotkeys
- **Image Overlays** — Display images on top of your game (e.g. Ninjabrain Bot)
- **Window Overlays** — Capture and display any window directly in-game (e.g. a timer, Ninjabrain Bot)
- **Key Rebinding** — Remap keys and configure custom input behavior
- **Hotkey System** — Bind mode switching, overlay toggling, and sensitivity adjustments to any key

### Differences from Windows

- Minecraft 26.2 and newer are not supported.
- The Windows mouse speed setting has no effect.
- Window overlays need the Screen Recording permission (macOS asks the first time).
- The virtual camera sends to OBS's virtual camera. Start OBS's virtual camera once first so macOS installs it.

## Requirements

- **macOS 13.3 or newer** (Apple Silicon or Intel)
- **Java 17+** (needed to run the installer)
- **Minecraft Java Edition** 1.13 to 26.1
- **Supported launchers:** Prism Launcher, MultiMC

## Installing

1. Download the `.jar` from the latest release
2. Locate your instance folder:
   - **Prism Launcher**: right-click instance → "Folder"
   - **MultiMC**: right-click instance → "Instance Folder"
3. Copy the `.jar` into the instance folder and double-click it (or run `java -jar` on it in Terminal)
4. Follow the on-screen instructions. If the launcher is running, the installer asks to restart it.
5. Launch Minecraft and look for the MacScreen popup in the top-left corner

The installer copies Toolscreen and [LibLogger](https://github.com/jojoe77777/Toolscreen/tree/main/liblogger) to `~/.config/toolscreen/dlls` and sets the instance's wrapper command (Settings → Custom commands) to `/usr/bin/env DYLD_INSERT_LIBRARIES=<liblogger.dylib>:<Toolscreen.dylib>`, so the game starts with both injected, LibLogger first. This is the macOS counterpart of the DLL injection the Windows installer sets up. The instance's previous custom commands are saved so **Uninstall** can put them back.

It also copies the `.jar` to `~/.config/toolscreen/MacScreen.jar` and makes it the instance's pre-launch command. Before each launch it runs the pre-launch command you already had, then checks this repository's latest release and offers to update, like Toolscreen's updater on Windows. An update is installed before the game starts, so that launch already uses it.

## Configuration

Press <kbd>Ctrl</kbd> + <kbd>I</kbd> in fullscreen to open settings.

- **Basic Mode** — The most common settings, simplified for quick setup
- **Advanced Mode** — Full access to all features and fine-grained control

Hover over the `(?)` icons for tooltips explaining each setting.

## Uninstalling

Double-click the installer `.jar` in the instance folder and select **Uninstall**. The instance's previous custom commands are restored.

## Reporting problems

Report problems with the macOS port in this repository's [issues](https://github.com/Woblu/MacScreen/issues), not in the Toolscreen Discord. If you're testing MacScreen, [TESTING.md](TESTING.md) lists what to test and the known problems. Include:

- The MacScreen version (the title of the settings window)
- Your Mac (Apple Silicon or Intel) and macOS version
- What you did right before the problem, and whether it happens every time
- `~/.config/toolscreen/logs/latest.log` (in Finder, press <kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>G</kbd> and paste the path)
- The game log: in Prism Launcher, open the instance's **Minecraft Log** and click **Upload**
- If the game crashed: the newest `hs_err_pid*.log` in the instance's `minecraft` folder

## Building

Requires Xcode Command Line Tools, CMake and a JDK 17+.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release "-DCMAKE_OSX_ARCHITECTURES=arm64;x86_64"
cmake --build build
cmake --build build --target macos_package
```

The installer is written to `build/package/`. The macOS code is in `src/platform/macos`; the shared sources only have small `__APPLE__` changes, listed by `git diff upstream/main -- . ':!src/platform/macos'` with upstream Toolscreen added as the `upstream` remote.

## Credits

Toolscreen is made by [jojoe77777](https://github.com/jojoe77777). The macOS port is by [Woblu](https://github.com/Woblu), written with Claude.

MIT License — see [LICENSE](LICENSE).
