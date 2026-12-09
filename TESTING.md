# Testing MacScreen

Thanks for testing! MacScreen is not approved by speedrun.com or MCSR Ranked, so don't use it for runs you submit or in ranked matches.

## Setup

1. Install the latest release (see [Installing](README.md#installing)). If you don't want it on your main instance, right-click the instance in Prism and click **Copy**, then install it on the copy.
2. Launch the game. The MacScreen popup should show up in the top left.
3. Press <kbd>Ctrl</kbd> + <kbd>I</kbd> in fullscreen to open the settings. The version is in the window title.

New versions are offered when you launch the game. If you're on 1.5.2-macos.3 or older, download the latest .jar and run it once by hand.

## What to test

Everything should work the same as Toolscreen on Windows, except for the [differences listed in the README](README.md#differences-from-windows). If something works differently, report it.

- Switching modes with hotkeys (Thin, Wide, EyeZoom, Fullscreen and custom modes)
- EyeZoom
- Mirrors
- Image overlays and window overlays (e.g. Ninjabrain Bot)
- Key rebinds and sensitivity hotkeys
- The settings window
- Startup indicator set to None
- Your usual mods, other Minecraft versions, a second monitor
- Updating and uninstalling

## Known issues

- RetiNO doesn't lower the resolution. If you use RetiNO, please send your MacScreen log (`~/.config/toolscreen/logs/latest.log`).
- The cursor sometimes can't move to the left side of the screen. A video of it would help.

## Reporting bugs

Check the [issues](https://github.com/Woblu/MacScreen/issues) first in case it's already been reported. If it hasn't, open a new issue and fill in the form.

You can record your screen with <kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>5</kbd>.

## If the game won't launch

Double click the MacScreen .jar in the instance folder and click **Uninstall**. This puts your old custom commands back.

If that doesn't work, right-click the instance in Prism and go to **Edit** → **Settings** → **Custom commands**:

- Clear the **Wrapper command**
- In the **Pre-launch command**, delete everything from `"$INST_JAVA" -jar` up to `--prelaunch`. Keep anything after it, that's your own command.

Then open an issue with your game log.
