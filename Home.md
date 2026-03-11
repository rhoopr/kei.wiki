# icloudpd-rs Documentation

> **Coming from Python icloudpd?** See the [Migration Guide](Migration-from-Python) for flag mapping and how to import existing files.

## Getting Started

```sh
# Homebrew (macOS & Linux)
brew tap rhoopr/icloudpd-rs
brew install icloudpd-rs

# Or Docker
docker pull ghcr.io/rhoopr/icloudpd-rs:latest

# Then run
icloudpd-rs --username my@email.address --directory /photos
```

Use `--dry-run` to preview what would be downloaded. Use `--auth-only` to verify credentials without starting a download.

## Commands

icloudpd-rs uses subcommands for different operations. Running without a subcommand defaults to `sync`.

| Command | Description |
|---------|-------------|
| `sync` | Download photos from iCloud (default) |
| `status` | Show sync status and database summary |
| `retry-failed` | Reset failed downloads to pending and re-sync |
| `reset-state` | Delete the state database and start fresh |
| `import-existing` | Import existing local files into the state database |
| `verify` | Verify downloaded files exist and optionally check checksums |
| `submit-code` | Submit a 2FA code non-interactively (Docker / headless) |

```sh
# These are equivalent
icloudpd-rs --username my@email.address --directory /photos
icloudpd-rs sync --username my@email.address --directory /photos

# Check sync status
icloudpd-rs status --username my@email.address

# List failed downloads
icloudpd-rs status --username my@email.address --failed

# Retry failed downloads
icloudpd-rs retry-failed --username my@email.address --directory /photos

# Verify files exist and checksums match
icloudpd-rs verify --username my@email.address --checksums
```

See [State Tracking](State-Tracking) for details on how the database works.

## CLI Reference

### Authentication

| Flag | Description |
|------|-------------|
| [`-u, --username`](CLI‑username) | Apple ID email |
| [`-p, --password`](CLI‑password) | iCloud password |
| [`--auth-only`](CLI‑auth-only) | Authenticate without downloading |
| [`--domain`](CLI‑domain) | iCloud region (com or cn) |
| [`--cookie-directory`](CLI‑cookie-directory) | Session storage path |
| [`--config`](CLI‑config) | TOML config file path |

### Content Selection

| Flag | Description |
|------|-------------|
| [`-a, --album`](CLI‑album) | Album(s) to download |
| [`--library`](CLI‑library) | Library to download from (`all` for every library) |
| [`-l, --list-albums`](CLI‑list-albums) | List available albums |
| [`--list-libraries`](CLI‑list-libraries) | List available libraries |
| [`--recent`](CLI‑recent) | Download only N most recent photos |
| [`--skip-videos`](CLI‑skip-videos) | Don't download videos |
| [`--skip-photos`](CLI‑skip-photos) | Don't download photos |
| [`--skip-live-photos`](CLI‑skip-live-photos) | Don't download live photos |
| [`--skip-created-before`](CLI‑skip-created-before) | Skip assets before a date |
| [`--skip-created-after`](CLI‑skip-created-after) | Skip assets after a date |

### Download Options

| Flag | Description |
|------|-------------|
| [`-d, --directory`](CLI‑directory) | Local download directory |
| [`--size`](CLI‑size) | Image size variant |
| [`--force-size`](CLI‑force-size) | Skip assets without exact size |
| [`--align-raw`](CLI‑align-raw) | RAW/JPEG alignment policy |
| [`--live-photo-size`](CLI‑live-photo-size) | Live photo MOV size variant |
| [`--live-photo-mov-filename-policy`](CLI‑live-photo-mov-filename-policy) | MOV filename style |
| [`--folder-structure`](CLI‑folder-structure) | Date-based folder template |
| [`--file-match-policy`](CLI‑file-match-policy) | File deduplication policy |
| [`--keep-unicode-in-filenames`](CLI‑keep-unicode-in-filenames) | Preserve Unicode in filenames |
| [`--set-exif-datetime`](CLI‑set-exif-datetime) | Write EXIF tags |
| [`--threads-num`](CLI‑threads-num) | Concurrent downloads |
| [`--max-retries`](CLI‑max-retries) | Retry limit per download |
| [`--retry-delay`](CLI‑retry-delay) | Initial retry delay |
| [`--no-progress-bar`](CLI‑no-progress-bar) | Disable progress bar |
| [`--dry-run`](CLI‑dry-run) | Preview without writing files |

### Operational

| Flag | Description |
|------|-------------|
| [`--watch-with-interval`](CLI‑watch-with-interval) | Continuous sync mode |
| [`--notify-systemd`](CLI‑notify-systemd) | systemd sd_notify integration |
| [`--pid-file`](CLI‑pid-file) | Write PID file for service managers |
| [`--temp-suffix`](CLI‑temp-suffix) | Temp file suffix for partial downloads |
| [`--notification-script`](CLI‑notification-script) | Run a script on sync events |
| [`--no-incremental`](CLI‑no-incremental) | Force full library scan |
| [`--reset-sync-token`](CLI‑reset-sync-token) | Clear sync tokens before syncing |
| [`--log-level`](CLI‑log-level) | Log verbosity |

## Features

| Topic | Description |
|-------|-------------|
| [State Tracking](State-Tracking) | SQLite database for sync state and resume |
| [Authentication & 2FA](Authentication) | SRP-6a, trusted device codes, session persistence |
| [Download Pipeline](Download-Pipeline) | Streaming, resumable, concurrent downloads |
| [Live Photos](Live-Photos) | MOV companion file handling |
| [Content Filtering](Content-Filtering) | Media type, date range, album filters |
| [Retry & Resilience](Retry) | Exponential backoff, checksum verification |
| [Watch Mode](Watch-Mode) | Continuous sync with interval |
| [EXIF Handling](Exif) | Date tag reading and writing |
| [Folder Structure](Folder-Structure) | Date-based directory organization |
| [Configuration](Configuration) | TOML config file guide |
| [Docker](Docker) | Container setup and docker-compose |
