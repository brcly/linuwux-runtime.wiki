# Build from source

## Requirements

Build on x86-64 Linux with glibc. Install:

- Git, to obtain the source.
- Rust 1.98 or newer, including Cargo.
- A native C linker driver such as `cc`.
- GNU binutils, including `nm`, `readelf`, and `strip`.

The repository's `rust-toolchain.toml` selects stable Rust. Its manifests specify Rust 1.98 as the minimum version. These requirements are defined in the [source repository](https://github.com/brcly/linuwux-runtime).

## Build the library

```bash
git clone https://github.com/brcly/linuwux-runtime.git
cd linuwux-runtime
cargo xtask build
```

The finished release library is:

```text
target/runtime/LinUwUx.so
```

Other build options:

```bash
cargo xtask build --debug
cargo xtask build --output /absolute/path/LinUwUx.so
```

The debug build defaults to `target/runtime-debug/LinUwUx.so`. Replace the example output path with your intended destination. `CARGO_TARGET_DIR` changes the default target directory; `CC` can name an alternative linker-driver executable.

`cargo xtask build` links the preload artifact and checks public exports, constructor order, ELF architecture, and linker hardening. Plain `cargo build --release` does not produce the finished preload artifact through that workflow. The release runtime uses `no_std`; debug builds retain `std` and symbols.

## Use your build

For a direct preload, use the absolute path to your finished artifact in the game's environment settings. Keep that path free of spaces and colons, and preserve any existing preload entries. See [Launching](Launching#direct-ld_preload).

If you already have the wrapper from [Install](Install), close games using LinUwUx and replace its installed library with your build:

```bash
install -m 0644 target/runtime/LinUwUx.so "$HOME/.local/share/linuwux/LinUwUx.so"
```

Adjust the input path if you used a debug build or custom output directory. Continue using the same `linuwux` game prefix.

Rebuilds do not automatically refresh this installed copy; repeat the copy after building. Running the release installer later replaces it with the downloaded release library.

## Check glibc requirements

```bash
readelf -W --version-info target/runtime/LinUwUx.so
```

The actual artifact determines the required `GLIBC_*` versions. If the launcher environment has an older glibc, use a compatible build environment or update the runner/container. See [Flatpak and containers](Flatpak).

## Contributor checks

The current [check workflow](https://github.com/brcly/linuwux-runtime/blob/main/.github/workflows/check.yml) includes:

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace --locked
cargo doc --workspace --no-deps --locked
```

Build and source checks do not establish that a particular game or launcher configuration works. Validate your actual game setup separately and retain its logs when reporting a regression.
