# Flatpak and containers

A sandboxed launcher must be able to execute the wrapper and read the library at the paths used in the game command. The Wine process also needs a compatible glibc and a 64-bit Linux host environment.

## Install on the host

Run the [installer](Install) from a normal host terminal. It creates:

```text
/home/USERNAME/.local/bin/linuwux
/home/USERNAME/.local/share/linuwux/LinUwUx.so
```

Use the full wrapper path in the game's prefix field. For Steam:

```text
/home/USERNAME/.local/bin/linuwux %command%
```

Replace `USERNAME`. Installing on the host does not automatically add that directory to the sandbox's `PATH`.

## Check access

Find the installed launcher's application ID:

```bash
flatpak list --app --columns=application,name
```

In the following commands, replace `APP_ID` with that ID. Inspect the permissions and user overrides:

```bash
flatpak info --show-permissions APP_ID
flatpak override --user --show APP_ID
```

Check the actual files from a shell inside the launcher sandbox:

```bash
flatpak run --command=sh APP_ID -c 'ls -l "$HOME/.local/bin/linuwux" "$HOME/.local/share/linuwux/LinUwUx.so"'
```

This only checks visibility in the outer Flatpak environment. A nested Proton/UMU container can impose further constraints.

## Allow access if needed

If the directories are inaccessible, grant read access to the installed wrapper directory and library directory:

```bash
flatpak override --user \
  --filesystem="$HOME/.local/bin:ro" \
  --filesystem="$HOME/.local/share/linuwux:ro" \
  APP_ID
```

Fully close and reopen the launcher, then repeat the file check. You can also configure these paths with a Flatpak permissions editor. Flatpak documents [filesystem permissions](https://docs.flatpak.org/en/latest/sandbox-permissions.html) and the [`override` command](https://docs.flatpak.org/en/latest/flatpak-command-reference.html#flatpak-override).

Use explicit paths for this installation: the wrapper contains the host library path, while Flatpak can map XDG data directories to per-application locations.

## Runtime compatibility

A library visible in the sandbox can still fail to load. Look in the game log for:

| Error | What to check |
| --- | --- |
| `cannot be preloaded` / file not found | The library's exact path in the environment starting Wine. |
| `wrong ELF class` | Whether the rejecting process is a native 32-bit helper or the actual Wine game host. |
| `GLIBC_2.xx not found` | The glibc available to that process, rather than only the host's version. |
| `linuwux: ... not found; reinstall with install.sh` | Whether the library at the wrapper's recorded path is accessible. |

See [Troubleshooting](Troubleshooting) for the next steps. Preload persistence cannot make a hidden file visible or satisfy a missing glibc version.

## Retrieve logs

A sandbox's `/tmp` can differ from the host's `/tmp`. For `LINUWUX_LOG`, choose an absolute path in a directory writable from the game environment and accessible to you afterwards. Create the parent directory first; the runtime only creates the log file.

Set both `LINUWUX_DEBUG=1` and `LINUWUX_LOG` for the game. Remove the debug variables after collecting the log. See [Troubleshooting](Troubleshooting#collect-a-debug-log).
