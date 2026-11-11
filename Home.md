# kei Documentation

kei syncs iCloud Photos media to local storage.

> Coming from Python icloudpd? See [Migration from Python](Migration-from-Python).
>
> Upgrading an existing Kei install? Read [Upgrade](Upgrade) before opening state. The historical [v0.22 mapping](v0.22-Migration) covers its named release.
>
> Older flags and environment settings are mapped in [v0.20 Migration](v0.20-Migration); continue through the current upgrade procedure afterward.
>
> See [Releases](https://github.com/rhoopr/kei/releases) for the current version.

## Getting Started

Choose the route that matches your data. These lessons and operator guides describe stable v0.25.3; links pin their documentation revision. Check `kei --version` before following them.

| Your situation | Start here |
|---|---|
| New native installation | [Make a small first backup](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/README.md#make-a-small-first-backup) after reviewing [compatibility and storage](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/README.md#before-you-install) |
| New Docker or NAS installation | [First backup with Docker](https://github.com/rhoopr/kei/blob/2c59e9962ea926b810abc814ab34aeea3658d08a/docs/docker-first-backup.md); [Synology](Synology) adds DSM-specific paths and permissions |
| Existing Python or other photo archive | [Migration from Python](Migration-from-Python) and an [import preview](Import-Existing) before syncing |
| Existing Kei installation | [Upgrade](Upgrade) before opening state; v0.24.x and older may need [account-state adoption](Migrate-State) |

For native installation, see [Install](Install), then check:

```sh
kei --version
kei --help
```

Use a fresh writable destination for a trial. In `kei config setup`, choose manual operation and answer **no** when asked to start the first sync: that prompt defaults to **yes** and can start the whole saved selection. The native lesson then uses `kei sync --recent 10`, inspects selected media and recorded progress, and expands the selection deliberately. A recent-assets limit counts candidates, not exact output files or a complete backup.

Have your Apple Account password and trusted device ready. SMS-only 2FA, app-specific passwords, and accounts with registered hardware security keys are unsupported. Kei requires iCloud Photos web access and ADP disabled. Disabling ADP changes the protection of the data categories it covers; [read the consequence](Authentication#advanced-data-protection-adp) before deciding. If you want ADP to remain enabled, Kei cannot back up that library.

A minimal `~/.config/kei/config.toml` for a new native trial is:

```toml
[auth]
username = "you@example.com"

[download]
directory = "~/Photos/kei-first-backup"
```

Docker uses container paths instead: mount the configuration at `/config/config.toml` and set the container download directory to `/photos`. Follow the Docker lesson for both persistent mounts, credential setup and a one-shot trial before starting a worker.

Use `kei login` to sign in without downloading media. [Preview modes](CLI‑dry-run) still authenticate and can create runtime artifacts; they are not a cold-backup step.

## Source model

kei uses a small CLI surface:

- TOML is for settings you want to keep.
- CLI flags are for one run or one action.
- Env vars are for secrets, config path/bootstrap, process-manager glue, and tests.

`kei config show` prints the resolved TOML. `kei config setup` writes a starter file.

## Commands

This table describes the v0.30.0-beta.1 candidate. Qualification is still in progress; see the [beta upgrade guide](https://github.com/rhoopr/kei/blob/43c900b8b3e065aa86d79856b4f97965b60ee2d9/docs/v0.30.0-beta.1-upgrade.md) before testing existing state. The stable lessons above remain version-specific. Run `kei sync` to start a sync; running `kei` by itself prints top-level help. Run `kei <command> --help` for command-specific options.

| Command | Description |
|---------|-------------|
| [`sync`](Sync) | Download photos from iCloud |
| [`login`](Login) | Authenticate and complete 2FA (`get-code`, `submit-code`) |
| [`list`](List) | List albums (`albums`) or libraries (`libraries`) |
| [`password`](Password) | Manage stored credentials (`set`, `clear`, `backend`) |
| [`reset`](Reset) | Clear session (`session`), state database (`state`), or sync tokens (`sync-token`) |
| [`migrate-state`](Migrate-State) | Adopt explicitly confirmed legacy account state after fresh login (stable since v0.25.0) |
| [`config`](Config) | Show resolved config (`show`) or run the setup wizard (`setup`) |
| [`status`](Status) | Show sync status and database summary |
| [`doctor`](Doctor) | Run redacted local diagnostics for support |
| [`support-export`](Support) | Collect an offline support file for local review (available in v0.25.3; older releases may lack it) |
| [`manifest`](Manifest) | Export the local state catalog without contacting iCloud |
| [`import-existing`](Import-Existing) | Import existing local files into the state database |
| [`verify`](Verify) | Verify downloaded files exist and optionally check checksums |
| [`reconcile`](Reconcile) | Mark missing/truncated files in state; existing-file replacement needs explicit repair |
| [`service`](Service) | Run the service worker or inspect service registration |

## Earlier service registration commands

Stable v0.25.3 also provides [`install`](Install#registering-kei-as-a-service) to register a background service and [`uninstall`](Service#removing-the-service) to remove it. Those commands were removed in v0.30.0-beta.1. The beta retains `service run` and `service status`; use the service manager to manage an existing registration. Do not follow older installer or purge examples with the beta binary.

## Stable v0.25.3 commands

Use this table with the stable v0.25.3 lessons and guides above.

| Command | Description |
|---------|-------------|
| [`sync`](Sync) | Download photos from iCloud |
| [`login`](Login) | Authenticate and complete 2FA |
| [`list`](List) | List albums or libraries |
| [`password`](Password) | Manage stored credentials |
| [`reset`](Reset) | Clear session, state, or sync tokens |
| [`migrate-state`](Migrate-State) | Adopt explicitly confirmed legacy account state |
| [`config`](Config) | Show configuration or run setup |
| [`status`](Status) | Show sync status |
| [`doctor`](Doctor) | Run local diagnostics |
| [`support-export`](Support) | Collect an offline support file |
| [`manifest`](Manifest) | Export the local state catalog |
| [`import-existing`](Import-Existing) | Import existing local files |
| [`verify`](Verify) | Verify local files |
| [`reconcile`](Reconcile) | Mark missing or truncated files in state |
| [`install`](Install#registering-kei-as-a-service) | Register a background service |
| [`uninstall`](Service#removing-the-service) | Remove a service registration |
| [`service`](Service) | Run the worker or inspect registration |

## Common runtime flags

These remain CLI flags; availability depends on the command. Friendly-mode toggles belong to `sync`, and password sources belong to commands that authenticate. Use command-specific help and the linked reference.

| Flag | Description |
|------|-------------|
| `--config` | TOML config file path, default `~/.config/kei/config.toml` |
| `--log-level` | `debug`, `info`, `warn`, or `error` |
| `-v, --verbose` | Alias for `--log-level info` with full log formatting |
| `--friendly`, `--no-friendly` | Force the friendly terminal UI on or off |
| `-p, --password` | One-run password input. Prefer safer sources when possible |
| `--password-file` | Read the password from a file or Docker secret |
| `--password-command` | Read the password from an external command |
| `--dry-run` | Preview selected work; authentication and runtime effects remain |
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

Use the procedure for your installed release. Stable v0.25.3 uses account-bound state and schema 35. Take a matched cold backup before a newer binary opens state; even `status` can migrate an owned database.

- [Upgrade and compatibility](Upgrade): origin-version choices, account adoption and rollback.
- [Backup maintenance and recovery](Backup-Maintenance): choose an inspection or explicit repair.
- [Metadata output and safe refusals](Metadata-Output): capabilities, opt-in writes and preservation limits.
- [Incomplete backups](Incomplete-Backups): indexing, held checkpoints and pending work.
- [Get help](Support): collect existing evidence offline and review it before sharing.

Historical migration pages apply only to their named versions. [Development features](Development) are pinned separately and are not v0.25.3 instructions.

## Older flags and migration

Use the [legacy flag index](Legacy-Flags) for all 53 removed surfaces. Current runtime flags remain linked from [Sync](Sync). Binary installation is [Install](Install); registration and background control belong to [Service](Service#register-the-worker).
