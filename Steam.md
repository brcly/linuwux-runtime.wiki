# Steam

## Configure a game

1. Complete [Prerequisites](Prerequisites) and [Install](Install).
2. Right-click the game in your library and open **Properties**.
3. Under **Compatibility**, select the Proton build you want to use if an override is needed. Valve Proton, Proton Experimental, and GE-Proton should work with the current runtime.
4. Set **Launch Options** to:

```text
linuwux %command%
```

If Steam cannot find `linuwux`, use its absolute path:

```text
/home/USERNAME/.local/bin/linuwux %command%
```

Replace `USERNAME` with your Linux username. If you recently changed `PATH`, sign out and back in so Steam inherits the updated environment.

## Non-Steam games

Add the game's Windows executable as a non-Steam game, set its working directory and required arguments, and enable a Proton compatibility tool. Use the same launch options above.

## Optional variables

Put variables before `linuwux`:

```text
PROTON_AVX=1 linuwux %command%
```

AVX is optional; see [Environment variables](Environment-variables) for its effect.

## Gamescope and MangoHud

Choose the example for the tool you want to use:

```text
gamescope -f -- linuwux %command%
mangohud linuwux %command%
MANGOHUD=1 linuwux %command%
gamescope --mangoapp -f -- linuwux %command%
```

Each line is a separate launch option. See [Gamescope and MangoHud](Gamescope) for ordering and troubleshooting.

## Flatpak Steam

Both the wrapper and library must be accessible inside Steam's sandbox. Use the absolute wrapper path and follow [Flatpak and containers](Flatpak) if either file is inaccessible.

## Collect logs

```text
LINUWUX_DEBUG=1 LINUWUX_LOG=/tmp/linuwux.log PROTON_LOG=1 linuwux %command%
```

This requests a LinUwUx log plus Proton's `steam-APPID.log`, normally in your home directory. Container paths can differ from host paths. See [Troubleshooting](Troubleshooting#collect-a-debug-log) for locating logs and reporting problems.
