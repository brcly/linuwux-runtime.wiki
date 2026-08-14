# Heroic

Apply LinUwUx **per game**, not by running `linuwux heroic`.

1. Install LinUwUx ([Install](Install)).
2. Open the game → settings / advanced.
3. Set Wine/Proton to **GE-Proton** or **CachyOS Proton**.
4. Either:
   - **Wrapper / command prefix:** `~/.local/bin/linuwux`
   - **Environment:** `LD_PRELOAD` = `~/.local/lib/liblinuwux.so` (full path; append if a value already exists)

<!-- Screenshot: Heroic game advanced → wrapper or env -->

5. Launch from Heroic as usual.

MangoHud: prefer Heroic’s MangoHud option; if you chain manually, `linuwux` before `mangohud` ([Common mistakes](Common-mistakes)).
