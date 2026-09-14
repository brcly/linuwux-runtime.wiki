# Troubleshooting

Start with the simplest per-game setup: `linuwux %command%` in Steam or `linuwux` in another launcher's command-prefix field. Temporarily remove optional wrappers and record whether the failure also occurs without LinUwUx.

## Command not found or wrapper errors

| Message | Action |
| --- | --- |
| `linuwux: command not found` | Use `/home/USERNAME/.local/bin/linuwux` or update the launcher's `PATH`. |
| `usage: linuwux <command> [args...]` | No game command reached the wrapper. Check the launch field; Steam needs `%command%`. |
| An error trying to execute `--version` | The wrapper has no version flag. Use the release tag or library hash. |
| `linuwux: ... not found; reinstall with install.sh` | Check the installed library and sandbox visibility, then reinstall if the file is missing. |

For an installed wrapper, check:

```bash
type -a linuwux
ls -l "$HOME/.local/bin/linuwux" "$HOME/.local/share/linuwux/LinUwUx.so"
```

Replace `USERNAME` with your Linux username in launcher settings. See [Install](Install) and [Flatpak and containers](Flatpak).

## Library cannot be preloaded

Read the complete loader error in the launcher log. Check the case-sensitive filename, absolute path, and access from the environment that starts Wine. The Rust library is `LinUwUx.so`; the old `liblinuwux.so` path belongs to the C runtime.

Paths containing spaces or colons are unsuitable for `LD_PRELOAD`, even with shell quotes. If you recently updated, check for stale direct preload entries using [Updating and migration](Updating-and-migration).

## Wrong ELF class

The library supports 64-bit Linux host processes. A native 32-bit process cannot load it.

Check which process printed the warning. A 32-bit helper warning does not necessarily mean the game's 64-bit Wine host failed. Use a runner with a 64-bit host or an appropriate modern WoW64 configuration; the library is not a native 32-bit Wine preload.

## GLIBC version not found

Check the glibc available inside the environment starting Wine. The host's `ldd --version` may describe a different glibc from the one in Flatpak or a Proton/UMU runtime.

Inspect the installed artifact's requirements with GNU binutils:

```bash
readelf -W --version-info "$HOME/.local/share/linuwux/LinUwUx.so"
```

Use a compatible runtime environment or [build the library](Build-from-source) in an environment compatible with the target. Renaming the library does not change its dependencies.

## The library loads but the game fails

1. Confirm the [CPU and kernel prerequisites](Prerequisites), especially UMIP and CPUID faulting.
2. Check the Wine/Proton build and whether it starts a 64-bit host process.
3. Remove any manually configured `LinUwUx` marker. Its presence skips initial environment setup.
4. Preserve the game's required executable, working directory, and arguments. The Rust runtime does not require the old adjacent-file markers.
5. Try the basic launch without Gamescope or MangoHud, then add each tool separately.
6. Collect the runtime and launcher logs below.

Current runtime messages include:

| Log message | Meaning |
| --- | --- |
| `signal interposition initialized` | Signal interposition was initialized in the logged process. |
| `CPUID faulting enabled for Wine process` | Enabling CPUID faulting succeeded in that process. |
| `ARCH_SET_CPUID faulting enable failed` | Enabling CPUID faulting failed. Check native support, emulation module state, and the runner/container environment. |

These messages come from the [signal setup code](https://github.com/brcly/linuwux-runtime/blob/main/runtime/src/hooks.rs). A successful initialization message is not proof of full game compatibility. Logs include process and thread IDs, so distinguish the actual game from helpers.

## Gamescope or overlay failure

Use the current [Gamescope and MangoHud](Gamescope) order. Preserve existing `LD_PRELOAD` entries and ensure all tools are available in the launcher environment. Record the final command from the launcher log, including enabled built-in toggles.

## Collect a debug log

For Steam launch options:

```text
LINUWUX_DEBUG=1 LINUWUX_LOG=/tmp/linuwux.log linuwux %command%
```

For other launchers, keep the normal `linuwux` command prefix and add:

| Name | Value |
| --- | --- |
| `LINUWUX_DEBUG` | `1` |
| `LINUWUX_LOG` | `/tmp/linuwux.log` |

The log is appended, not truncated. Use a fresh filename for a separate test or move the previous log after closing the game. With containers, choose a writable absolute path you can retrieve from the game environment; its `/tmp` may not be the host's `/tmp`.

If no log appears or it is empty:

- Confirm both variables reach the game. `LINUWUX_LOG` alone does not enable logging.
- Ensure the parent directory exists and is writable. Use a regular file path, not a symlink, FIFO, or directory.
- Check the launcher output for wrapper or loader errors that occur before runtime activation.
- An empty file can mean logging opened before Wine reached the signal setup that emits diagnostics.

Diagnostics are written to the dedicated file and, where supported, standard error. The runtime avoids writing diagnostics to pipe/socket standard-error destinations, so a launcher's captured output can lack LinUwUx lines even with debugging enabled. Prefer the dedicated file. Details are in the [logging implementation](https://github.com/brcly/linuwux-runtime/blob/main/runtime/src/debug.rs).

For an additional Steam Proton log:

```text
PROTON_LOG=1 LINUWUX_DEBUG=1 LINUWUX_LOG=/tmp/linuwux.log linuwux %command%
```

Proton normally writes `steam-APPID.log` in the home directory; see [Proton's runtime options](https://github.com/ValveSoftware/Proton#runtime-config-options). Other launchers provide their own game output or log viewer.

Remove the diagnostic variables after testing.

## Report a problem

Open a [bug report](https://github.com/brcly/linuwux-runtime/issues/new?template=bug_report.yml) and include:

- Game/store, exact failure, reproduction steps, and the result without LinUwUx.
- Release tag or installed library SHA-256, plus installation method.
- Launcher and Wine/Proton versions, native or Flatpak installation, and complete launch settings.
- Distribution, kernel, CPU, GPU/driver, glibc, CPU flags, and any required CPUID module state.
- Full LinUwUx debug log and Proton/launcher log. If no log was created, say where startup stopped.

Useful host information:

```bash
sha256sum "$HOME/.local/share/linuwux/LinUwUx.so"
uname -r
cat /proc/cmdline
ldd --version
grep -m1 '^flags' /proc/cpuinfo | tr ' ' '\n' | grep -E '^(umip|cpuid_fault)$'
```

If emulation is required, also include `dkms status` and `lsmod | grep -w cpuid_fault_emulation`. Review logs for private information before uploading. The issue form lists the complete requested details.
