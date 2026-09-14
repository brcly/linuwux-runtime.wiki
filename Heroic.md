# Heroic

## Configure a game

1. Complete [Prerequisites](Prerequisites) and [Install](Install).
2. Open the individual game's settings and select its Wine/Proton runner. Use a runner that provides a 64-bit Wine host or compatible modern WoW64 setup.
3. Open **Advanced** settings and find **Wrapper** / **Wrapper command**.
4. Add `linuwux` as the wrapper executable. If Heroic cannot find it, use `/home/USERNAME/.local/bin/linuwux`.
5. Leave the wrapper's arguments empty and launch the game normally.

Heroic supplies the game command. Do not put `%command%` in the wrapper arguments or put `linuwux` in the game's own arguments. Setting names can differ between Heroic versions.

## Environment-only alternative

If your setup has no usable wrapper field, add this in the game's environment-variable settings:

| Name | Value |
| --- | --- |
| `LD_PRELOAD` | `/home/USERNAME/.local/share/linuwux/LinUwUx.so` |

Replace `USERNAME` and preserve any existing preload paths. Do not also configure the wrapper. See [Launching](Launching#direct-ld_preload) for details.

## Flatpak, overlays, and logs

Flatpak Heroic needs access to both installed files; see [Flatpak and containers](Flatpak). Use Heroic's per-game MangoHud option when available. For explicit wrapper combinations, see [Gamescope and MangoHud](Gamescope).

To collect diagnostics, add `LINUWUX_DEBUG` with value `1` and `LINUWUX_LOG` with value `/tmp/linuwux.log` to the game's environment settings. Attach the resulting file and Heroic's game log to a [bug report](Troubleshooting#report-a-problem). Remove the debug variables afterwards.
