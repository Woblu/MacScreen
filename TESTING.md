# Testing MacScreen

This is for people testing the macOS port. You can do all of it on your own.

MacScreen is not approved by speedrun.com or MCSR Ranked, so don't use it for runs you submit or in ranked matches.

## Setting up

1. Install the latest release as described in [Installing](README.md#installing). If you don't want MacScreen on your main instance, test on a copy (in Prism Launcher, right-click the instance → **Copy**).
2. Launch Minecraft. The MacScreen popup shows in the top-left corner.
3. Press <kbd>Ctrl</kbd> + <kbd>I</kbd> in fullscreen to open the settings. The window title shows the version you're on.

When a new version is released, a window offers it the next time you launch the game. Click **Update** and the game starts on the new version. If you click **Not now**, it asks again on the next launch. If you installed 1.5.2-macos.3 or older, run the newest `.jar` once by hand to get the updater.

## What to test

MacScreen should work the same as Toolscreen on Windows, apart from the [differences listed in the README](README.md#differences-from-windows). Anything else that works differently is a bug. Try what you would use in a run:

- Switching modes (Thin, Wide, EyeZoom, Fullscreen and your own) with hotkeys
- EyeZoom
- Mirrors
- Image overlays and window overlays (for example Ninjabrain Bot)
- Key rebinds and the sensitivity hotkeys
- The settings window: opening, closing, clicking and typing in it
- The startup indicator set to **None**
- Your usual mods, other Minecraft versions, a second monitor
- Updating, and **Uninstall** (your old custom commands should come back)

## Known problems

As of 1.5.2-macos.5:

- RetiNO doesn't lower the resolution while MacScreen is installed. If you use RetiNO, send `~/.config/toolscreen/logs/latest.log` from 1.5.2-macos.4 or newer.
- Sometimes the cursor can't move to the left side of the screen. A video and `latest.log` from when it happens would help.

## Reporting a problem

Check the [issues](https://github.com/Woblu/MacScreen/issues) first. If your problem is already there, add your logs to it. If not, open a new issue with what's listed in [Reporting problems](README.md#reporting-problems).

A short video often shows the problem better than a description. Press <kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>5</kbd> to record your screen.

## If the game won't start

Double-click the MacScreen `.jar` in the instance folder and click **Uninstall**. This puts back the custom commands the instance had before.

If that doesn't work, remove MacScreen from the instance by hand. In Prism Launcher, right-click the instance → **Edit** → **Settings** → **Custom commands**:

- Clear the **Wrapper command**.
- In the **Pre-launch command**, delete the part that starts with `"$INST_JAVA" -jar` and ends with `MacScreen.jar" --prelaunch`. Keep anything after it, which is your own command.

Then report it with the game log.
