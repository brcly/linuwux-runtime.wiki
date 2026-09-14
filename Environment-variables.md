# Environment variables

LinUwUx requires no extra variables for a normal launch. Set options per game so they only affect that game's launch chain.

## Runtime options

| Variable | Default | Effect |
| --- | --- | --- |
| `PROTON_AVX` | Disabled | Exactly `1` enables the modern CPU profile's AVX flags. Other values do not enable them. |
| `LINUWUX_DEBUG` | Disabled | `1` enables diagnostics. Unset, empty, or exactly `0` disables them; other nonempty values also enable them. |
| `LINUWUX_LOG` | No dedicated file | With debugging enabled, appends diagnostics to the specified file. Use an absolute path in a writable directory. |

`PROTON_AVX=1` changes the advertised profile; it is not an AVX instruction emulator. Start with the default unless your game configuration needs the option.

A debug launch in Steam:

```text
LINUWUX_DEBUG=1 LINUWUX_LOG=/tmp/linuwux.log linuwux %command%
```

In another launcher's environment table, use separate names and values:

| Name | Value |
| --- | --- |
| `LINUWUX_DEBUG` | `1` |
| `LINUWUX_LOG` | `/tmp/linuwux.log` |

The log file is opened in append mode and restricted to mode `0600`. The runtime refuses symlinks and non-regular files as log destinations. `LINUWUX_LOG` alone does not enable logging. See [Troubleshooting](Troubleshooting#collect-a-debug-log) for container paths and empty logs.

The precise option handling is defined in the [runtime source](https://github.com/brcly/linuwux-runtime/tree/main/runtime/src) and [configuration helpers](https://github.com/brcly/linuwux-runtime/tree/main/src).

## Environment managed by the runtime

These entries describe automatic behavior; they are not required setup steps.

| Variable | Behavior |
| --- | --- |
| `LD_PRELOAD` | The wrapper appends the installed library while preserving the existing value. |
| `LinUwUx` | Internal inherited startup marker. Leave it unset at the start of the launch chain; even an empty value counts as present and skips environment setup. |
| `PROTON_DISABLE_LSTEAMCLIENT` | Set to `1` when absent during initial environment setup. An existing value, including an empty one, is preserved. |
| `WINEDLLOVERRIDES` | Initial setup preserves the existing string and appends missing native-then-builtin (`n,b`) entries. |

The current DLL override list is:

```text
winmm version reflex d3d9 d3d10 d3d11 d3d12 dinput8 dsound dxgi hid wininet winhttp
```

This is the runtime's [environment configuration](https://github.com/brcly/linuwux-runtime/blob/main/src/environment.rs), not a list of marker files to place beside a game. Existing custom overrides can affect the outcome; include them in bug reports.

## Installer options

These are read by `install.sh`, not by the game runtime:

| Variable | Default | Effect |
| --- | --- | --- |
| `LINUWUX_VERSION` | `latest` | Downloads the latest release, or the exact release tag supplied. |
| `LINUWUX_REPO` | `brcly/linuwux-runtime` | Changes the GitHub repository used for the release download. Normally leave unset. |

See [Updating and migration](Updating-and-migration#install-a-specific-release) for release selection.

## Removed options

The Rust runtime does not read `LINUWUX_REDIRECT_ALL`. The installed wrapper does not read `LINUWUX_PRELOAD`; it uses the library path written by the installer. Remove these old settings when [migrating](Updating-and-migration).
