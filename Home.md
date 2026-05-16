# kei Documentation

> **Coming from Python icloudpd?** See the [Migration Guide](Migration-from-Python) for flag mapping and how to import existing files.

## Getting Started

```sh
# Homebrew (macOS & Linux)
brew install rhoopr/kei/kei

# Or Docker
docker pull ghcr.io/rhoopr/kei:latest

# Then run
kei sync -u my@email.address -d /photos
```

See [Install](Install) for pre-built binaries, building from source, and the FreeBSD `--no-default-features` build.

Use `--dry-run` to preview what would be downloaded. Use `kei login` to verify credentials without starting a download.

> **Note:** kei requires ADP to be off and "Access iCloud Data on the Web" to be on. See [Authentication](Authentication#advanced-data-protection-adp) for details.

## Commands

kei uses subcommands for different operations. Running without a subcommand defaults to `sync`.

| Command | Description |
|---------|-------------|
| [`sync`](Sync) | Download photos from iCloud (default) |
| [`login`](Login) | Authenticate and complete 2FA (`get-code`, `submit-code`) |
| [`list`](List) | List albums (`albums`) or libraries (`libraries`) |
| [`password`](Password) | Manage stored credentials (`set`, `clear`, `backend`) |
| [`config`](Config) | Show resolved config (`show`) or run the setup wizard (`setup`) |
| [`install`](Install#registering-kei-as-a-service) | Register a background service |
| [`uninstall`](Service#removing-the-service) | Remove the registered background service; `--purge` also removes state and credentials |
| [`service`](Service) | Run the service worker or inspect service registration |
| [`reset`](Reset) | Delete state database (`state`) or clear sync tokens (`sync-token`) |
| [`status`](Status) | Show sync status and database summary |
| [`verify`](Verify) | Verify downloaded files exist and optionally check checksums |
| [`reconcile`](Reconcile) | Mark assets as failed when their local file is missing, so the next sync re-downloads them |
| [`import-existing`](Import-Existing) | Import existing local files into the state database |

> **Backward compatibility:** The old command names (`--auth-only`, `retry-failed`, `reset-state`, `get-code`, `submit-code`, `credential`, `setup`, `--list-albums`, `--list-libraries`) still work but print a deprecation warning.

```sh
# These are equivalent
kei -u my@email.address -d /photos
kei sync -u my@email.address -d /photos

# Check sync status
kei status -u my@email.address

# List failed downloads
kei status -u my@email.address --failed

# Retry failed downloads
kei sync --retry-failed -u my@email.address -d /photos

# Verify files exist and checksums match
kei verify -u my@email.address --checksums
```

See [State Tracking](State-Tracking) for details on how the database works.

## CLI Reference

### Global Flags

These apply to all commands:

| Flag | Description |
|------|-------------|
| [`-u, --username`](CLI‑username) | Apple ID email |
| [`--config`](CLI‑config) | TOML config file path (default: `~/.config/kei/config.toml`) |
| [`--data-dir`](CLI‑data-dir) | Session, state, and credential storage path |
| [`--domain`](CLI‑domain) | iCloud region (`com` or `cn`) |
| [`--log-level`](CLI‑log-level) | Log verbosity (`debug`, `info`, `warn`, `error`) |
| `-v, --verbose` | Alias for `--log-level info` with the full log format |
| [`--friendly`](CLI‑friendly) / [`--no-friendly`](CLI‑no-friendly) | Force the friendly terminal UI on or off |

### [`sync`](Sync)

Download photos from iCloud. The default when no subcommand is given.

Key flags: [`-d, --download-dir`](CLI‑download-dir), [`-a, --album`](CLI‑album), [`--smart-folder`](CLI‑smart-folder), [`--unfiled`](CLI‑unfiled), [`--library`](CLI‑library), [`--folder-structure-albums`](CLI‑folder-structure-albums), [`--size`](CLI‑size), [`--threads`](CLI‑threads), [`--bandwidth-limit`](CLI‑bandwidth-limit), [`--watch-with-interval`](CLI‑watch-with-interval), [`--dry-run`](CLI‑dry-run), [`--report-json`](CLI‑report-json), [`--http-port`](CLI‑http-port), [`--retry-failed`](CLI‑retry-failed), [`--max-download-attempts`](CLI‑max-download-attempts)

See the [full sync flag reference](Sync#flags).

### [`login`](Login)

Authenticate with iCloud. Subcommands: `get-code`, `submit-code <code>`.

### [`list`](List)

List albums or libraries. Subcommands: `albums`, `libraries`. Accepts [`--library`](CLI‑library) to scope the listing.

### [`password`](Password)

Manage stored credentials. Subcommands: `set`, `clear`, `backend`.

### [`reset`](Reset)

Reset state data. Subcommands: `state` (delete DB), `sync-token` (clear sync tokens).

### [`config`](Config)

Configuration management. Subcommands: `show` (dump resolved config), `setup` (interactive wizard).

### [`status`](Status)

Show sync summary and database stats. Use `--failed` to list failed assets with errors.

### [`verify`](Verify)

Verify downloaded files exist. Use `--checksums` for SHA256 content verification.

### [`reconcile`](Reconcile)

Flip `downloaded` rows in the state DB to `failed` when their local file is missing, so the next sync re-downloads them. Use `--dry-run` to preview without writing.

### [`import-existing`](Import-Existing)

Import existing local files into the state database. Key flags: [`-d, --download-dir`](CLI‑download-dir), [`--folder-structure`](CLI‑folder-structure), [`--library`](CLI‑library).

## Features

| Topic | Description |
|-------|-------------|
| [State Tracking](State-Tracking) | SQLite database for sync state and resume |
| [Authentication & 2FA](Authentication) | SRP-6a, trusted device codes, session persistence |
| [Credentials](Credentials) | Password sources, OS keyring, encrypted file store |
| [Download Pipeline](Download-Pipeline) | Streaming, resumable, concurrent downloads |
| [Content Validation](Content-Validation) | Magic byte, Content-Length, and HTML rejection checks |
| [Live Photos](Live-Photos) | MOV companion file handling |
| [Content Filtering](Content-Filtering) | Media type, date range, album filters |
| [Retry & Resilience](Retry) | Exponential backoff, checksum verification |
| [Watch Mode](Watch-Mode) | Continuous sync with interval |
| [Service](Service) | Background service behavior, logs, status, and restarts |
| [EXIF Handling](Exif) | Date tag reading and writing |
| [Folder Structure](Folder-Structure) | Date-based directory organization |
| [Configuration](Configuration) | TOML config file guide |
| [Docker](Docker) | Container setup and docker-compose |
