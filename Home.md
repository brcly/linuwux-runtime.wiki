# LinUwUx documentation

Host `LD_PRELOAD` library for the LinUwUx / DenuvOwO path under **GE-Proton** and **CachyOS Proton**.

## Start here

1. [Prerequisites](Prerequisites) — UMIP / CPUID faulting / hypervisor (host side)
2. [Install](Install)
3. [Common mistakes](Common-mistakes) — read this if you tried `linuwux lutris`
4. [Launching](Launching) — overview, then your launcher:
   - [Steam](Steam)
   - [Lutris](Lutris)
   - [Heroic](Heroic)
   - [Faugus / umu](Faugus)
5. [Gamescope](Gamescope) — current limitations
6. [Environment variables](Environment-variables)
7. [Troubleshooting](Troubleshooting)

## Scene packs (short)

One `liblinuwux.so` covers **modern** and **legacy** Reflex / DenuvOwO layouts (auto-detected). Game markers beside the exe include `reflex.dll`, `reflex64.dll`, and `DenuvOwO.ini`.

Older packs that ship `launcher.exe`: **do not use the launcher on Linux** — launch the **game `.exe`** directly, same as modern titles. See [Launching](Launching) and [Common mistakes](Common-mistakes).

Host CPU / hypervisor setup is summarized under [Prerequisites](Prerequisites); full instructions stay on **[cs.rin.ru](https://csrin.org)**.

**Repo:** [brcly/linuwux-runtime](https://github.com/brcly/linuwux-runtime)
