# KWin: adaptive sync only for games and Moonlight

Window rule that stops the monitor going black when switching to a fullscreen terminal or opening the app launcher. Made on Plasma 6.8 with an NVIDIA RTX 3080 Ti (driver 620.85.02).

## Why

With adaptive sync on `Automatic`, KWin turns it on whenever the focused window is fullscreen. That includes fullscreen Konsole and Application Dashboard, and on this setup the main monitor (Odyssey G60SD, HDMI, 1440p 360 Hz, HDR) goes black each time it switches on or off.

The rule forces adaptive sync off for every window except games and Moonlight. Those can still cause a short black screen when they gain or lose focus.

### Likely cause

Probably [NVIDIA/open-gpu-kernel-modules#1673](https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1673), open as of December 2026 (not confirmed on this setup). When a mode is too fast for one of the GPU's display heads, the driver splits the monitor across two, and switching adaptive sync can then blank it for 1-3 seconds.

Check for it with:

```sh
cat /proc/driver/nvidia-modeset/heads
```

At 1440p 360 Hz the 3080 Ti lists the monitor twice, as two 1280 x 1440 halves. The same model at 240 Hz uses one head, so lowering the refresh rate may also avoid the problem (not tested).

The same monitor wasn't seen going black on an RTX 5090 with the same KWin and driver versions.

## Apply

1. Set the monitors to `Automatic` (get the output names from `kscreen-doctor -o`):

   ```sh
   kscreen-doctor output.DP-2.vrrpolicy.automatic output.HDMI-A-2.vrrpolicy.automatic
   ```

2. In System Settings → Window Management → Window Rules, import `games-only.kwinrule` and apply.

## Allow another game

The rule matches window classes with a regular expression that lists the exceptions: Proton games (`steam_app_*`), gamescope, Moonlight, Wine windows ending in `.exe`, Dolphin emulator, Azahar, RetroArch and Minecraft.

Native Linux games use their own window class, so they are blocked until added. Get the class by running this and clicking the game window:

```sh
qdbus6 org.kde.KWin /KWin org.kde.KWin.queryWindowInfo | grep resourceClass
```

Then add it to the list in the rule's window class, separated by `|`.

## Undo

Delete the rule in Window Rules.
