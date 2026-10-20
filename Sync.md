# `sync`

Download photos from iCloud. Use `kei sync` explicitly; running `kei` without a subcommand prints top-level help.

## Usage

```sh
kei config setup
kei sync

# Use a specific config file
kei sync --config /path/to/config.toml

# Preview one run
kei sync --dry-run

# One-run scope
kei sync --recent 100
kei sync --skip-created-before 30d
```

A minimal config:

```toml
[auth]
username = "you@example.com"

[download]
directory = "/photos"
```

## How it works

Assets stream from iCloud's API into the download pipeline. Downloads start as soon as the first page of results arrives. On later runs, stored CloudKit tokens can avoid a full enumeration. Pending capture, output, reconciliation, and retry work can still run without provider changes.

Files download concurrently, resume from partial `.kei-tmp` files via HTTP Range, and go through a cleanup pass that re-fetches expired CDN URLs for failures.

See [Download Pipeline](Download-Pipeline), [Retry & Resilience](Retry), and [State Tracking](State-Tracking).

## Config model

Persistent sync settings live in TOML. Common examples:

| Setting | TOML |
|---|---|
| Download directory | `[download].directory` |
| Albums | `[filters].albums` |
| Libraries | `[filters].libraries` |
| Media types | `[filters].media` |
| Size/resolution | `[photos].resolution` |
| Live photo handling | `[photos].live_photo_mode` |
| RAW policy | `[photos].raw_policy` |
| Watch interval | `[watch].interval` |
| Report JSON | `[report].json` |
| HTTP metrics server | `[server].bind`, `[server].port` |
| Notification script | `[notifications].script` |

For a new installation, follow [Home](Home#getting-started) before these command examples. For a held or partial cycle, use [Incomplete backups](Incomplete-Backups).

Use [Configuration](Configuration) for the TOML reference and [v0.20 Migration](v0.20-Migration) for old flag mappings.

Full enumerations are reported with a bounded `full_enumeration_reason` when kei can explain why it did not use incremental sync. Common reasons include no stored token, retry or pending rows, metadata backfill, album relation hydration, explicit `--retry-failed`, and config drift that affects enumeration or paths.

## Runtime flags

These flags still belong on the command line because they describe this run:

| Flag | Description |
|------|-------------|
| `--config` | TOML config file path |
| `-p, --password` | iCloud password for this process. Prefer a safer source when possible |
| `--password-file` | Read password from a file |
| `--password-command` | Run a command to get the password |
| `--save-password` | Persist password to credential store after auth |
| `--dry-run` | Preview without writing files or state |
| `--only-print-filenames` | Print planned paths for scripting |
| `--retry-failed` | Re-sync only previously failed assets |
| `--no-progress-bar` | Disable progress bar for this run |
| `--recent` | Limit to N recent assets or a days window like `30d` |
| `--recent-scope` | Choose global or per-filter scope for count-form `--recent N` |
| `--skip-created-before` | Skip assets older than a date or interval |
| `--skip-created-after` | Skip assets newer than a date or interval |
| `--friendly`, `--no-friendly` | Force terminal UI mode on or off |
| `--log-level`, `-v` | Logging controls |

## Metadata and media recovery

Provider metadata capture is automatic and bounded. Local output is opt-in.
Use `kei sync --refresh-metadata` for a complete selected-library refresh without
media downloads. It requires unfiled selection and all media categories. Remove
`albums` and `smart_folders` keys entirely, even explicit `all`/`none`, and remove
date/recent filters. It ignores a configured watch interval and rejects service
mode.

`--repair-capture-timestamps` requires that refresh and enabled datetime output;
it can replace camera values when evidence permits. `--repair-truncated` instead
requires a reconcile-marked truncated file and explicitly authorizes verified
replacement. It cannot be combined with refresh or dry-run/print-only mode.
Follow the full configuration and consent steps in [Backup maintenance](Backup-Maintenance).

## Related

- Runtime reference: [`--config`](CLI‑config), [`--dry-run`](CLI‑dry-run), [`--retry-failed`](CLI‑retry-failed), [`--only-print-filenames`](CLI‑only-print-filenames), [`--save-password`](CLI‑save-password).
- Selection overrides: [`--recent`](CLI‑recent), [`--recent-scope`](CLI‑recent-scope), [`--skip-created-before`](CLI‑skip-created-before), [`--skip-created-after`](CLI‑skip-created-after).
- Output and secrets: [`--friendly`](CLI‑friendly), [`--no-friendly`](CLI‑no-friendly), [`--no-progress-bar`](CLI‑no-progress-bar), [`--log-level`](CLI‑log-level), [`--password`](CLI‑password), [`--password-file`](CLI‑password-file), [`--password-command`](CLI‑password-command).

- [Configuration](Configuration)
- [Content Filtering](Content-Filtering)
- [Download Pipeline](Download-Pipeline)
- [Retry & Resilience](Retry)
- [Watch Mode](Watch-Mode)
- [Folder Structure](Folder-Structure)
- [Live Photos](Live-Photos)
- [EXIF Handling](Exif)
