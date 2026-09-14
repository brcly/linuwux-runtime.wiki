# Common mistakes

## Using the old library path

The Rust installer writes `~/.local/share/linuwux/LinUwUx.so`. The C runtime used `~/.local/lib/liblinuwux.so`.

An old direct preload entry can keep loading the old library even after running the new installer. Follow [Updating and migration](Updating-and-migration) and keep only one runtime in the game's preload list.

## Using the wrong launch field

`linuwux` is a command prefix. Use `linuwux %command%` in Steam, or `linuwux` in another launcher's wrapper/prefix field. In Faugus, use **Launch Arguments**, not **Game Arguments**.

Variables go before the command in Steam launch options:

```text
PROTON_AVX=1 linuwux %command%
```

Do not write `linuwux PROTON_AVX=1 %command%`: the wrapper will try to execute `PROTON_AVX=1` as a program.

## Wrapping the whole launcher

Commands such as `linuwux lutris`, `linuwux heroic`, and `linuwux faugus-launcher` apply the runtime to the frontend's process tree. Configure the individual game instead, as described in [Launching](Launching).

Helpers in a correctly configured game's launch chain may still load the library. Multiple process IDs in a debug log are not by themselves proof of a configuration error.

## Replacing existing preloads

A raw `LD_PRELOAD=/path/to/LinUwUx.so` assignment replaces the existing list. That can remove overlay or other library entries. Prefer the installed wrapper, which appends the library, or preserve the existing entries explicitly.

## Using shell shortcuts in an environment table

GUI fields may treat `~`, `$HOME`, or `${LD_PRELOAD}` as literal text. Enter the real absolute path, for example `/home/USERNAME/.local/share/linuwux/LinUwUx.so`, with your username substituted.

The library path cannot contain spaces or colons: the dynamic loader treats them as preload separators. Shell quotes do not change that rule.

## Following obsolete runtime instructions

These instructions belong to the previous implementation:

- Running the installer with `sh`. The current installer requires `bash`.
- Building with `./build.sh --install`. The current build command is `cargo xtask build`.
- Checking `linuwux --version`. The wrapper has no version flag; record a release tag or library hash.
- Restricting the runtime to GE-Proton or CachyOS Proton. The rewrite also expects Valve Proton and Proton Experimental to work.
- Requiring adjacent marker files before the runtime can activate. The Rust runtime does not use that check.
- Rejecting `mangohud linuwux` or all Gamescope configurations outside Steam. See the current [Gamescope and MangoHud](Gamescope) guide.

## Expecting installation to configure the host

The installer does not disable UMIP or install CPUID emulation. A readable library can still fail at runtime if [Prerequisites](Prerequisites) are missing.

## Looking for a log on the wrong side of a sandbox

`/tmp/linuwux.log` inside Flatpak may differ from the host's `/tmp/linuwux.log`. Choose a writable path you can retrieve from the launcher environment. A log also requires `LINUWUX_DEBUG=1`; see [Troubleshooting](Troubleshooting#collect-a-debug-log).
