# Faugus / umu

Same rule: **per game**, not `linuwux faugus-launcher`.

1. Install LinUwUx ([Install](Install)).
2. Open the game’s launch options / environment in Faugus.
3. Prefer:

```text
~/.local/bin/linuwux
```

as a prefix around the existing umu/Proton command, **or** set `LD_PRELOAD` to `~/.local/lib/liblinuwux.so` on that game only.

4. Proton: **GE-Proton** or **CachyOS**.

<!-- Screenshot: Faugus per-game launch options -->

## Gamescope

Faugus + gamescope + LinUwUx is **not** a smooth supported path yet. See [Gamescope](Gamescope). Prefer without gamescope, or run the title through Steam for gamescope.
