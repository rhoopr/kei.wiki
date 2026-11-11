# Install

kei ships as a single binary. Choose an install path and check its version and build features. Main and published packages can differ.

For v0.30.0-beta.1, follow the [beta upgrade guide](https://github.com/rhoopr/kei/blob/43c900b8b3e065aa86d79856b4f97965b60ee2d9/docs/v0.30.0-beta.1-upgrade.md). This candidate is opt-in and is still being qualified. The `kei install` and `kei uninstall` service-registration commands described below belong to older releases and are absent from the beta; `service run` and `service status` remain available.

## Homebrew (macOS and Linux)

```sh
brew install rhoopr/kei/kei
```

Tap: [rhoopr/homebrew-kei](https://github.com/rhoopr/homebrew-kei). Upgrades come through `brew upgrade`.

## Docker

```sh
docker pull ghcr.io/rhoopr/kei:0.25.3
```

Multi-arch (amd64 + arm64). See [Docker](Docker) for Compose files, headless 2FA, health checks, and Prometheus metrics.

## Pre-built binaries

Grab a release from [GitHub Releases](https://github.com/rhoopr/kei/releases). Each release publishes:

- macOS (Apple Silicon + Intel)
- Linux (x86_64 + aarch64)
- Windows (x86_64)

Choose the archive matching your operating system and CPU from the same release as `SHA256SUMS`. Download both, calculate the archive hash using `shasum -a 256 ARCHIVE` on macOS, `sha256sum ARCHIVE` on Linux, or `Get-FileHash ARCHIVE -Algorithm SHA256` in PowerShell, and compare the exact filename's entry before unpacking. Add the unpacked executable directory to your user PATH, open a new terminal, then run `kei --version` and `kei --help`. These steps acquire the CLI; do not run `kei install` until you choose background operation. Continue with the [bounded native lesson](Home#getting-started). Native lifecycle and archive extraction were not exercised by this documentation pass.

## From source

```sh
git clone https://github.com/rhoopr/kei.git kei && cd kei
git checkout --detach v0.25.3
cargo build --locked --release
```

These source examples select the stable v0.25.3 tag. Building an unpinned main checkout can expose unreleased behavior even when its package version matches the release. Platform/build instructions here were source-reviewed; this documentation pass did not execute native or physical NAS installs.

Requirements:

- Rust 1.91 or newer (2024 edition).
- A C++ compiler. The default `xmp` feature vendors Adobe's XMP Toolkit and compiles it from source. On Debian / Ubuntu this is `build-essential`, on macOS it's the Xcode Command Line Tools, on Windows it's the Visual Studio Build Tools. HEIC metadata writes go through a pure-Rust ISO-BMFF writer, so `libheif` is not needed.

The default output is `target/release/kei` (or `kei.exe` on Windows); `CARGO_TARGET_DIR` can change the root.

## FreeBSD

```sh
pkg install dbus
git clone https://github.com/rhoopr/kei.git kei && cd kei
git checkout --detach v0.25.3
cargo build --locked --release --no-default-features
```

The default `xmp` Cargo feature pulls in Adobe's vendored XMP Toolkit, which doesn't build on FreeBSD ([#256](https://github.com/rhoopr/kei/issues/256)). Passing `--no-default-features` disables it.

What you give up with `--no-default-features`:

- `[metadata].embed_xmp` and `[metadata].xmp_sidecar` (no XMP writer)
- HEIC metadata writes

Everything else still works as usual: download pipeline, authentication, state tracking, incremental sync, watch mode, sidecar reads from other tools, EXIF date reads, and supported native JPEG/TIFF EXIF writes. See [Metadata output](Metadata-Output) for capability boundaries.

## Building for other targets

`cargo build --locked --release --target <triple>` works for any target in Rust's stable set that also has pre-built `aws-lc-rs` and `libsqlite3-sys` support. The [CI release workflow](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/.github/workflows/release.yml) shows the exact target triples used for official releases.

## Verifying the binary

```sh
kei --version
kei --help
```

Then head to [Home](Home) or the [README quick start](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/README.md#make-a-small-first-backup).

## Registering kei as a service

Binary installation and background registration are separate tasks. Finish a [small trial](Home#getting-started), choose the credential source under the worker identity, then use [Service: register the worker](Service#register-the-worker). That page owns registration, supervision, update and removal procedures.

### macOS

Use the [LaunchAgent registration procedure](Service#macos). It runs in your login session, not before login.

If the binary won't launch with a "cannot be opened because the developer cannot be verified" dialog, strip the gatekeeper quarantine bit:

```sh
xattr -dr com.apple.quarantine "$(which kei)"
```

`brew install` clears the bit on its own outputs, so this only matters if you grabbed a release tarball directly.

### Linux

Use [Linux registration](Service#linux) for user versus system scope and permissions.

#### Per-user (recommended)

See [user registration and linger](Service#per-user-recommended).

#### System-wide

See [system registration](Service#system-wide); the service runs as the selected operator, not root.

#### Distro packaging

See [distribution packaging](Service#distro-packaging).

#### Uninstall

See [remove the service](Service#removing-the-service). Purge is a separate destructive choice.

### Windows

See [Windows registration](Service#windows) for elevated PowerShell, SCM identity and credential requirements.

### Docker

Containers already supervise the worker. See [Docker](Docker); `kei install` is a no-op there.

### What `kei install` writes

See [service artifacts](Service#per-platform-artifacts) and the [registration artifact table](Service#what-kei-install-writes).

### Checking the service

See [checking status](Service#checking-status).

### Dry runs

See [registration dry runs](Service#dry-runs); this guarantee is specific to service artifacts.

## Version and upgrade checks

Stable guidance here targets v0.25.3. Read [Upgrade](Upgrade) before opening existing state with a newer binary/image. Main and package versions can differ; [Development](Development) is revision-scoped. [Backup maintenance](Backup-Maintenance) distinguishes inspection from explicit repair.
