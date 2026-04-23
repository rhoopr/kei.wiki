# Install

kei ships as a single binary. Pick whichever install path fits - all of them produce the same binary.

## Homebrew (macOS and Linux)

```sh
brew install rhoopr/kei/kei
```

Tap: [rhoopr/homebrew-kei](https://github.com/rhoopr/homebrew-kei). Upgrades come through `brew upgrade`.

## Docker

```sh
docker pull ghcr.io/rhoopr/kei:latest
```

Multi-arch (amd64 + arm64). See [Docker](Docker) for Compose files, headless 2FA, health checks, and Prometheus metrics.

## Pre-built binaries

Grab a release from [GitHub Releases](https://github.com/rhoopr/kei/releases). Each release publishes:

- macOS (Apple Silicon + Intel)
- Linux (x86_64 + aarch64)
- Windows (x86_64)

Verify against `SHA256SUMS` published on the same release.

## From source

```sh
git clone https://github.com/rhoopr/kei.git kei && cd kei
cargo build --release
```

Requirements:

- Rust stable (2021 edition).
- A C++ compiler. The default `xmp` feature vendors Adobe's XMP Toolkit and compiles it from source. On Debian / Ubuntu this is `build-essential`, on macOS it's the Xcode Command Line Tools, on Windows it's the Visual Studio Build Tools. HEIC metadata writes go through a pure-Rust ISO-BMFF writer, so `libheif` is not needed.

The resulting binary lands at `./target/release/kei`.

## FreeBSD

```sh
pkg install dbus
git clone https://github.com/rhoopr/kei.git kei && cd kei
cargo build --release --no-default-features
```

The default `xmp` Cargo feature pulls in Adobe's vendored XMP Toolkit, which doesn't build on FreeBSD ([#256](https://github.com/rhoopr/kei/issues/256)). Passing `--no-default-features` disables it.

What you give up with `--no-default-features`:

- `--embed-xmp` and `--xmp-sidecar` (no XMP writer)
- `--set-exif-rating`, `--set-exif-gps`, `--set-exif-description` (these rely on the same write path)
- HEIC metadata writes

Everything else still works as usual: download pipeline, authentication, state tracking, incremental sync, watch mode, sidecar reads from other tools, EXIF date reads, and `--set-exif-datetime` on JPEG.

## Building for other targets

`cargo build --release --target <triple>` works for any target in Rust's stable set that also has pre-built `aws-lc-rs` and `libsqlite3-sys` support. The [CI release workflow](https://github.com/rhoopr/kei/blob/main/.github/workflows/release.yml) shows the exact target triples used for official releases.

## Verifying the install

```sh
kei --version
kei --help
```

Then head to [Home](Home) or the [README quick start](https://github.com/rhoopr/kei#quick-start).
