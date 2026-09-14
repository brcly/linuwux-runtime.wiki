# Faugus / UMU

## Faugus Launcher

1. Complete [Prerequisites](Prerequisites) and [Install](Install).
2. Edit the game in Faugus.
3. Open **Tools > Launch Settings**.
4. Set **Launch Argument** to:

```text
linuwux
```

Save and launch the game normally with its configured Proton/UMU runner.

Use **Launch Arguments**, not **Game Arguments**. Faugus supplies the game command, so `%command%` is unnecessary. If the wrapper cannot be found, use `/home/USERNAME/.local/bin/linuwux`.

The built-in GameMode and MangoHud switches can stay enabled. These field names and the recommended setup are also listed in the [project README](https://github.com/brcly/linuwux-runtime#other-launchers).

## UMU from a terminal

Keep the `WINEPREFIX`, `PROTONPATH`, `GAMEID`, and other settings from your existing UMU configuration. Add `linuwux` before the `umu-run` command. For an already configured shell:

```bash
linuwux umu-run /absolute/path/to/Game.exe
```

Replace the example executable with your game's path. Follow [UMU's documentation](https://github.com/Open-Wine-Components/umu-launcher#how-do-i-use-it) for setting up UMU itself. LinUwUx does not select a prefix or install a Proton runner.

## Gamescope and Flatpak

The Rust runtime includes Gamescope preload persistence. See [Gamescope and MangoHud](Gamescope) for the command order and how to diagnose launch failures.

For Flatpak Faugus, use [Flatpak and containers](Flatpak). The installed wrapper and library must also be visible to the environment in which UMU starts Wine.

## Debug logging

Add these variables through the game's environment settings:

| Name | Value |
| --- | --- |
| `LINUWUX_DEBUG` | `1` |
| `LINUWUX_LOG` | `/tmp/linuwux.log` |

For an already configured terminal launch:

```bash
LINUWUX_DEBUG=1 LINUWUX_LOG=/tmp/linuwux.log linuwux umu-run /absolute/path/to/Game.exe
```

Collect the LinUwUx file and Faugus/UMU output. See [Troubleshooting](Troubleshooting), then remove the debug variables after testing.
