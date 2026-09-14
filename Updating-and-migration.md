# Updating and migration

## Update the Rust runtime

Close games using LinUwUx, then run the current installer again:

```bash
curl -fsSL https://raw.githubusercontent.com/brcly/linuwux-runtime/main/install.sh | bash
```

This replaces both `~/.local/bin/linuwux` and `~/.local/share/linuwux/LinUwUx.so`. It does not migrate launcher settings or remove old libraries.

A source build does not refresh the installed copy automatically. If you built your own library, follow [Build from source](Build-from-source#use-your-build).

## Migrate from the C runtime

The Rust rewrite starts with [v26.09.14](https://github.com/brcly/linuwux-runtime/releases/tag/v26.09.14).

| Previous setup | Current setup |
| --- | --- |
| `~/.local/lib/liblinuwux.so` | `~/.local/share/linuwux/LinUwUx.so` |
| Installer piped to `sh` | Installer piped to `bash` |
| `./build.sh --install` | `cargo xtask build`, followed by explicitly using or copying the artifact |
| `linuwux --version` | Release tag or `sha256sum` of the installed library |
| GE-Proton / CachyOS-only guidance | Valve Proton, Proton Experimental, GE-Proton, and UMU-managed builds are expected to work |
| `LINUWUX_PRELOAD` path override | Wrapper uses the path written by the installer |
| `LINUWUX_REDIRECT_ALL` | Removed |
| Adjacent-file marker checks and old `Found game` logs | Use current runtime diagnostics |
| Old MangoHud ordering and Gamescope restrictions | Follow [Gamescope and MangoHud](Gamescope) |

1. Close games using the old runtime.
2. Run the installer above to replace the wrapper and install the new library.
3. Check which wrapper your shell resolves:

```bash
type -a linuwux
```

If it lists an alias or another wrapper before `~/.local/bin/linuwux`, update that configuration or use the new wrapper's absolute path.

4. Review every game's launch settings. Replace old direct preload paths, remove `LINUWUX_PRELOAD` and `LINUWUX_REDIRECT_ALL`, and remove any manually set `LinUwUx` marker. Do not preload both libraries.
5. Update any LinUwUx preload exported in a shell profile, desktop file, or launcher script. Prefer per-game configuration.
6. For Flatpak, allow access to the new library location; see [Flatpak and containers](Flatpak).
7. Test the basic game launch and collect a [debug log](Troubleshooting#collect-a-debug-log) if needed.

Once nothing refers to the old installed library, you can remove that specific file:

```bash
rm "$HOME/.local/lib/liblinuwux.so"
```

Game files and Wine prefixes do not need to be recreated just to change the preload runtime.

## Install a specific release

Download the installer, then pass an exact tag to the Bash process running it. For example, to select the first Rust release:

```bash
curl -fsSL https://raw.githubusercontent.com/brcly/linuwux-runtime/main/install.sh -o install-linuwux.sh
LINUWUX_VERSION=v26.09.14 bash install-linuwux.sh
```

Choose a tag from [Releases](https://github.com/brcly/linuwux-runtime/releases) that contains a `LinUwUx.so` asset. A C-era release with a differently named library is not interchangeable with this installer. Setting a version for one installation does not pin future runs; supply it again to reinstall the same release.

For a regression, record both release tags or hashes, use the same game configuration for comparison, and include logs from the failing release in a [bug report](Troubleshooting#report-a-problem).

To remove the runtime entirely, follow [Uninstall](Install#uninstall).
