# Launching

Configure LinUwUx on the individual game's launch command. Keep your launcher's normal runner, prefix, working directory, and game arguments.

The installed `linuwux` wrapper appends `LinUwUx.so` to any existing `LD_PRELOAD` value, then executes the command passed to it. The library must reach the Wine/Proton game process. It may also load in helpers along that game's launch chain.

## Choose the right field

| Launcher | Per-game setting | Value |
| --- | --- | --- |
| [Steam](Steam) | Properties > Launch Options | `linuwux %command%` |
| [Lutris](Lutris) | Configure > System options > Command prefix | `linuwux` |
| [Heroic](Heroic) | Game settings > Advanced > Wrapper | `linuwux` |
| [Faugus](Faugus) | Tools > Launch Settings > Launch Argument | `linuwux` |
| Other frontends | Per-game Wrapper or Command prefix | `linuwux` |

Labels can vary with launcher version. `%command%` is Steam's placeholder; leave it out of other launchers' wrapper fields. A game's own **Game Arguments** field is for arguments passed to the Windows executable.

Use `/home/USERNAME/.local/bin/linuwux` if the launcher cannot find the command. Replace `USERNAME`; environment and wrapper fields may not expand `~` or `$HOME`.

## Environment variables

No extra variables are required by default. In Steam launch options or a shell command, put variables before the wrapper:

```text
PROTON_AVX=1 linuwux %command%
```

In another launcher's environment table, enter the name and value in separate fields, and leave `linuwux` in the wrapper field. See [Environment variables](Environment-variables).

## Direct LD_PRELOAD

Use this if a launcher provides environment settings but no command prefix:

| Name | Value |
| --- | --- |
| `LD_PRELOAD` | `/home/USERNAME/.local/share/linuwux/LinUwUx.so` |

If an existing value is present, append `:/home/USERNAME/.local/share/linuwux/LinUwUx.so` to that value. Do not assume an environment table expands `${LD_PRELOAD}`; preserve the actual existing paths. The wrapper handles appending automatically.

For Steam's shell-style launch options, an explicit append can be written as:

```text
LD_PRELOAD="${LD_PRELOAD:+${LD_PRELOAD}:}/home/USERNAME/.local/share/linuwux/LinUwUx.so" %command%
```

Use an absolute library path without spaces or colons. Those characters separate entries in `LD_PRELOAD`, even when shell quoting is used.

Choose either the wrapper or direct preload for a game. Do not leave an old `liblinuwux.so` entry alongside the new runtime.

## Game executable

Keep the executable and working directory required by your game. The Rust runtime does not use the old wiki's adjacent-file marker checks, so creating marker files is not a setup step. A filename such as `launcher.exe` alone does not tell you which executable a particular game requires.

## Add other tools

Start with the basic command, then add [Gamescope and MangoHud](Gamescope). Use [Flatpak and containers](Flatpak) for sandboxed launchers and [Troubleshooting](Troubleshooting) if the game fails to start.
