# Install

## Prebuilt (recommended)

```bash
curl -fsSL https://raw.githubusercontent.com/brcly/linuwux-runtime/main/install.sh | sh
```

- Library: `~/.local/lib/liblinuwux.so`
- Wrapper: `~/.local/bin/linuwux`

Re-run the same command to update to the latest release (checksum-verified).

## From source

```bash
git clone https://github.com/brcly/linuwux-runtime.git
cd linuwux-runtime
./build.sh --install
```

`./build.sh` alone builds `dist/liblinuwux.so`. With `--install`, it also installs into `~/.local` and keeps that copy updated on later rebuilds.

## Check

```bash
linuwux --version
# or
strings ~/.local/lib/liblinuwux.so | grep linuwux
```

## Next

Configure **per game** — see [Launching](Launching) and [Common mistakes](Common-mistakes).
