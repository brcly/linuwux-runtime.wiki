# Gamescope and MangoHud

The Rust runtime includes Gamescope preload persistence. The old wiki's blanket restriction on Gamescope outside Steam no longer applies. Start with a working basic launch, then add one tool at a time.

## Gamescope

For Steam launch options:

```text
gamescope -f -- linuwux %command%
```

Put Gamescope options before `--` and `linuwux` immediately before the game command. For another launcher's command-prefix field that accepts arguments, the corresponding prefix is:

```text
gamescope -f -- linuwux
```

That launcher must append its normal game command after the prefix. If it uses separate executable and argument fields, enter `gamescope` as the executable and `-f -- linuwux` as its arguments. Launcher integrations can construct their own command order; check the generated command in the game log.

On a Gamescope-based desktop or gaming session, start with the normal `linuwux` launch option. Add a nested Gamescope command only if you intend to start another compositor.

## MangoHud

For Steam, choose one of:

```text
mangohud linuwux %command%
MANGOHUD=1 linuwux %command%
```

These are the current project's recommended examples. The old wiki's warning against `mangohud linuwux` is obsolete. You can also use your launcher's per-game MangoHud toggle.

`MANGOHUD=1` enables the Vulkan overlay when MangoHud is installed and available to the game's graphics environment. Use the `mangohud` wrapper for OpenGL. See [MangoHud's usage documentation](https://github.com/flightlessmango/MangoHud#normal-usage) for details.

## Gamescope with MangoApp

Install MangoApp in the environment running Gamescope, then use:

```text
gamescope --mangoapp -f -- linuwux %command%
```

To add the optional modern-profile AVX setting:

```text
PROTON_AVX=1 gamescope --mangoapp -f -- linuwux %command%
```

These command combinations follow the [project launch examples](https://github.com/brcly/linuwux-runtime#gamescope-and-mangohud).

## What persistence covers

When the runtime can detect Gamescope in its process ancestry, it preserves its own library path when intercepted `setenv` calls replace `LD_PRELOAD`. This behavior is enabled automatically; there is no Gamescope environment switch to add.

Persistence does not grant access to files hidden by a sandbox, and it cannot recover a preload removed before the library loads. The implementation is in [gamescope.rs](https://github.com/brcly/linuwux-runtime/blob/main/runtime/src/gamescope.rs).

## If a combination fails

1. Test the game with only `linuwux` in its launch configuration.
2. Add Gamescope or MangoHud separately and record which addition changes the result.
3. Check the game log for the final command order and loader errors.
4. Confirm all required tools and the library are available inside the launcher environment. See [Flatpak and containers](Flatpak).
5. Collect both a [LinUwUx debug log](Troubleshooting#collect-a-debug-log) and launcher output with the failing configuration.
