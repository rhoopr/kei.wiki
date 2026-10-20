# Install

kei ships as a single binary. Choose an install path and check its version and build features. Main and published packages can differ.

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

Verify against `SHA256SUMS` published on the same release.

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

`cargo build --locked --release --target <triple>` works for any target in Rust's stable set that also has pre-built `aws-lc-rs` and `libsqlite3-sys` support. The [CI release workflow](https://github.com/rhoopr/kei/blob/main/.github/workflows/release.yml) shows the exact target triples used for official releases.

## Verifying the binary

```sh
kei --version
kei --help
```

Then head to [Home](Home) or the [README quick start](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/README.md#make-a-small-first-backup).

## Registering kei as a service

After the binary is installed, run `kei install` to register a long-running sync service. The service runs `kei service run`, which is `kei sync` with a watch interval default of once per day, 86400 seconds. Override it with `[watch].interval` in `config.toml`. See [Service](Service) for runtime behavior, logs, status, and restart commands.

### macOS

```sh
brew install rhoopr/kei/kei
kei install
```

`kei install` writes a per-user LaunchAgent to `~/Library/LaunchAgents/com.rhoopr.kei.plist` and bootstraps it via `launchctl`. The agent runs in your login session and writes logs to `~/Library/Logs/kei/`. There's no system-wide install on macOS: `--system` returns an error pointing at the per-user form.

If the binary won't launch with a "cannot be opened because the developer cannot be verified" dialog, strip the gatekeeper quarantine bit:

```sh
xattr -dr com.apple.quarantine "$(which kei)"
```

`brew install` clears the bit on its own outputs, so this only matters if you grabbed a release tarball directly.

To uninstall:

```sh
kei uninstall            # remove the LaunchAgent
kei uninstall --purge    # also remove ~/.config/kei (state DB, config, credentials)
```

### Linux

Linux supports both per-user (default) and system-wide installs.

#### Per-user (recommended)

```sh
kei install --user
```

Writes `~/.config/systemd/user/kei.service`, runs `systemctl --user daemon-reload`, and enables the unit so it starts immediately and on every login.

kei also attempts `loginctl enable-linger $USER` so the service keeps running after you log out. That call goes through polkit and may be denied; if it fails, the unit still works while you're logged in but stops when your session ends. Re-run `sudo loginctl enable-linger $USER` manually to enable lingering, or accept the per-session lifetime.

Verify with:

```sh
systemctl --user status kei.service
```

#### System-wide

```sh
sudo kei install --system
```

Writes `/etc/systemd/system/kei.service`, sets `User=` to the user named in `$SUDO_USER`, and enables the unit. The service runs as that user (not root) but is supervised by the system manager, so it survives logout without linger.

Status check:

```sh
systemctl status kei.service
```

#### Distro packaging

There's no apt/dnf repo yet. Use the static binary tarball from [Releases](https://github.com/rhoopr/kei/releases) and drop it into `/usr/local/bin/`, then run `kei install --user`.

#### Uninstall

```sh
kei uninstall            # tries per-user first, then system (root needed for the latter)
kei uninstall --purge    # also wipes ~/.config/kei
```

### Windows

```powershell
kei install
```

Run this from an **elevated** PowerShell prompt (right-click PowerShell -> Run as administrator). Service Control Manager `CreateService` requires admin rights, and a non-elevated install fails with `Access is denied`.

`kei install` registers `com.rhoopr.kei` with SCM, set to run as your Windows user account. You'll be prompted for your account password during install: SCM stores it in the Local Security Authority (LSA) so the service can start under your identity at boot, and so it can read your iCloud password from Credential Manager. See [Credentials](Credentials#credential-store) for how kei stores the iCloud password itself.

Per-user services are not a Windows concept. `--user` is ignored, and `--system` is rejected because kei does not install as `LocalSystem`. There is one install per machine.

Verify with:

```powershell
Get-Service com.rhoopr.kei
```

To uninstall:

```powershell
kei uninstall            # also from an elevated prompt
kei uninstall --purge    # also wipes %USERPROFILE%\.config\kei
```

### Docker

`kei install` is a no-op inside containers. Docker, Kubernetes, Podman, and similar runtimes already supervise the process; writing a launchd plist or systemd unit on the container's rootfs would never be invoked.

Docker supervises kei directly. The image sets `KEI_DATA_DIR=/config` and its `CMD` runs `kei service run --config /config/config.toml`, so the container stays alive and polls once per day when `[watch].interval` is unset. Put `[download].directory = "/photos"` and any other durable settings in `/config/config.toml`. See [Docker](Docker) for Compose examples and [Synology](Synology) for NAS setups.

### What `kei install` writes

| Platform | Artifact | Manager |
|---|---|---|
| Linux (user) | `~/.config/systemd/user/kei.service` | `systemctl --user` |
| Linux (system) | `/etc/systemd/system/kei.service` | `systemctl` |
| macOS | `~/Library/LaunchAgents/com.rhoopr.kei.plist` | `launchctl` |
| Windows | SCM entry `com.rhoopr.kei` | Service Control Manager |

### Checking the service

After `kei install` succeeds:

```sh
kei status
```

The first line is the `Service:` summary. On a bare host with the service running you'll see something like:

```text
Service: running (systemd user, pid 12345, since 2026-05-08 14:32 UTC)
```

The exact backend label varies: `systemd user`, `systemd system`, `launchd user`, `windows scm`, or `running in container (process supervisor: docker)`. `not installed` means `kei install` hasn't run yet.

### Dry runs

`kei install --dry-run` renders the unit or plist and reports what would happen, without writing files or invoking the platform service manager. It skips `systemctl daemon-reload`, `launchctl bootstrap`, and SCM `CreateService`. Windows `--dry-run` prints the SCM call it would make and skips the password prompt.

## Version and upgrade checks

Stable guidance here targets v0.25.3. Read [Upgrade](Upgrade) before opening existing state with a newer binary/image. Main and package versions can differ; [Development](Development) is revision-scoped. [Backup maintenance](Backup-Maintenance) distinguishes inspection from explicit repair.
