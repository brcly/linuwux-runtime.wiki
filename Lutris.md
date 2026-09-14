# Lutris

## Configure a game

1. Complete [Prerequisites](Prerequisites) and [Install](Install).
2. Right-click the game and select **Configure**.
3. Keep the Wine/Proton runner setup appropriate for the game. The runtime needs a 64-bit Wine host or compatible modern WoW64 runner.
4. Enable **Advanced options** if necessary, open **System options**, and set **Command prefix** to:

```text
linuwux
```

Save and start the game from Lutris.

If Lutris cannot find the command, enter `/home/USERNAME/.local/bin/linuwux` instead. No `%command%` is needed; Lutris supplies the game's command.

Apply this to the individual game, rather than starting the Lutris application with `linuwux lutris`.

## Environment-only alternative

If you cannot use a command prefix, add this under the game's **System options > Environment variables**:

| Key | Value |
| --- | --- |
| `LD_PRELOAD` | `/home/USERNAME/.local/share/linuwux/LinUwUx.so` |

Replace `USERNAME`. Preserve any existing preload paths as described in [Launching](Launching#direct-ld_preload). Use this alternative without also adding the wrapper.

## Diagnostics and optional tools

For a debug run, add these environment entries:

| Key | Value |
| --- | --- |
| `LINUWUX_DEBUG` | `1` |
| `LINUWUX_LOG` | `/tmp/linuwux.log` |

Collect both that file and Lutris's game output. Remove the debug variables when finished.

See [Gamescope and MangoHud](Gamescope) when adding overlays or Gamescope, and [Flatpak and containers](Flatpak) if Lutris runs in a sandbox. The old wiki's blanket restriction on Gamescope outside Steam does not apply to the Rust rewrite.
