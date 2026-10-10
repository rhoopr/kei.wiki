# kei Documentation

kei syncs iCloud Photos media to local storage.

> Coming from Python icloudpd? See [Migration from Python](Migration-from-Python).
>
> Upgrading from v0.21 or older? See [v0.22 Migration](v0.22-Migration).
>
> Upgrading from v0.19 or older? See [v0.20 Migration](v0.20-Migration).
>
> See [Releases](https://github.com/rhoopr/kei/releases) for the current version.

## Getting Started

```sh
# Homebrew (macOS and Linux)
brew install rhoopr/kei/kei

# Generate a TOML config
kei config setup

# Run one sync
kei sync
```

A minimal `~/.config/kei/config.toml`:

```toml
[auth]
username = "you@example.com"

[download]
directory = "/photos"
```

Docker users mount the same file at `/config/config.toml`. See [Docker](Docker).

See [Install](Install) for pre-built binaries, source builds, Docker, and the FreeBSD `--no-default-features` build.

Use `--dry-run` to preview one run. Use `kei login` to verify credentials without starting a download.

> kei requires ADP to be off and "Access iCloud Data on the Web" to be on. See [Authentication](Authentication#advanced-data-protection-adp).

## Source model

kei uses a small CLI surface:

- TOML is for settings you want to keep.
- CLI flags are for one run or one action.
- Env vars are for secrets, config path/bootstrap, process-manager glue, and tests.

`kei config show` prints the resolved TOML. `kei config setup` writes a starter file.

## Commands

kei uses subcommands for different operations. Run `kei sync` to start a sync; running `kei` by itself prints top-level help. Run `kei <command> --help` for command-specific options and a link to the full guide.

| Command | Description |
|---------|-------------|
| [`sync`](Sync) | Download photos from iCloud |
| [`login`](Login) | Authenticate and complete 2FA (`get-code`, `submit-code`) |
| [`list`](List) | List albums (`albums`) or libraries (`libraries`) |
| [`password`](Password) | Manage stored credentials (`set`, `clear`, `backend`) |
| [`reset`](Reset) | Clear session (`session`), state database (`state`), or sync tokens (`sync-token`) |
| [`migrate-state`](https://github.com/rhoopr/kei/blob/3878cb4bb6d52026ffcf672258c48e8efd5abd4b/docs/account-state-migration.md) | Adopt verified legacy account state after fresh login (development) |
| [`config`](Config) | Show resolved config (`show`) or run the setup wizard (`setup`) |
| [`status`](Status) | Show sync status and database summary |
| [`doctor`](Doctor) | Run redacted local diagnostics for support |
| [`support-export`](https://github.com/rhoopr/kei/blob/5de18a07119dd26a71ac7bc3c1f1d16a06e63d58/docs/support-export.md) | Collect a privacy-safe offline support file (available in main; older releases may lack this command) |
| [`manifest`](Manifest) | Export the local state catalog without contacting iCloud |
| [`import-existing`](Import-Existing) | Import existing local files into the state database |
| [`verify`](Verify) | Verify downloaded files exist and optionally check checksums |
| [`reconcile`](Reconcile) | Mark missing/truncated files in state; existing-file replacement needs explicit repair |
| [`install`](Install#registering-kei-as-a-service) | Register a background service |
| [`uninstall`](Service#removing-the-service) | Remove the registered background service; `--purge` also removes state and credentials |
| [`service`](Service) | Run the service worker or inspect service registration |

## Common runtime flags

These apply broadly and are still CLI flags:

| Flag | Description |
|------|-------------|
| `--config` | TOML config file path, default `~/.config/kei/config.toml` |
| `--log-level` | `debug`, `info`, `warn`, or `error` |
| `-v, --verbose` | Alias for `--log-level info` with full log formatting |
| `--friendly`, `--no-friendly` | Force the friendly terminal UI on or off |
| `-p, --password` | One-run password input. Prefer safer sources when possible |
| `--password-file` | Read the password from a file or Docker secret |
| `--password-command` | Read the password from an external command |
| `--dry-run` | Preview without writing files or state |
| `--only-print-filenames` | Print planned paths for scripting |
| `--retry-failed` | Re-sync only previously failed assets |
| `--recent`, `--recent-scope`, `--skip-created-before`, `--skip-created-after` | One-run date or recency scope |

Persistent sync settings live in [Configuration](Configuration).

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
| [Reports and Metrics](Reports-and-Metrics) | JSON reports, health checks, metrics, and notification scripts |
| [Watch Mode](Watch-Mode) | Continuous sync with interval |
| [Service](Service) | Background service behavior, logs, status, and restarts |
| [EXIF Handling](Exif) | Date tag reading and writing |
| [Folder Structure](Folder-Structure) | Date-based directory organization |
| [Configuration](Configuration) | TOML config file guide |
| [Docker](Docker) | Container setup and docker-compose |

## Current operator guides

These guides describe the v0.24 source candidate, not a published release.
They link to the reviewed documentation in [PR #820](https://github.com/rhoopr/kei/pull/820)
while its merge is pending. Check [Upgrade](Upgrade) against your installed version.

- [Upgrade and compatibility](Upgrade)
- [Backup maintenance and recovery](Backup-Maintenance)
- [Metadata output and safe refusals](Metadata-Output)

Historical migration pages apply only to their named versions.
