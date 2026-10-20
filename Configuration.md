# Configuration

> Guide links labeled "Draft" point to unmerged [PR #1018](https://github.com/rhoopr/kei/pull/1018), pinned to its documentation revision. Their procedures target released v0.25.3 behavior; they are not released documentation. Other release links remain pinned to v0.25.3.

TOML is the primary place for durable settings.

Use CLI flags for one run. Use env vars for secrets, config path/bootstrap, process-manager glue, and tests.

## Resolution order

Most settings resolve in this order:

1. CLI runtime flags, where a runtime flag still exists
2. Environment bootstrap or secret values
3. TOML config file
4. Built-in defaults

Persistent sync settings no longer have broad `KEI_*` env mirrors. Put those values in `config.toml`.

## Config file location

By default, kei reads:

```text
~/.config/kei/config.toml
```

Pass `--config <path>` to use a different file. If you pass `--config` and the file is missing, kei errors.

In Docker, the image runs with `--config /config/config.toml` and sets `KEI_DATA_DIR=/config` so session state and the database stay on the mounted config volume.

## Minimal config

```toml
[auth]
username = "me@example.com"

[download]
directory = "/photos"
```

## Full option index

This index targets stable v0.25.3. [Development features](Development) have separate revision-scoped guidance.

The copy/paste reference is [`example.config.toml`](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/example.config.toml). It lists every TOML option with the option name, default value, valid values, and description inline.

Every field is optional unless a command needs it. `sync` and `import-existing` need `[download].directory`; authenticating commands need an account from `[auth].username` or `ICLOUD_USERNAME`.

| Option | Default value | Valid values | Description |
|---|---|---|---|
| `data_dir` | Parent directory of the resolved config file; Docker sets `KEI_DATA_DIR=/config` | Path | Stores sessions, state DBs, credentials, health data, and cookies. |
| `log_level` | `info` | `debug`, `info`, `warn`, `error` | Sets the tracing log level when `--log-level` is not provided. |
| `auth.username` | unset; `ICLOUD_USERNAME` also works | Non-empty Apple account email or identifier | iCloud account username. |
| `auth.password_file` | unset | Path; conflicts with `password_command` | Reads the iCloud password from a file on each auth attempt. |
| `auth.password_command` | unset | Unix shell command string; conflicts with `password_file` | Runs a command on each auth attempt and uses stdout as the iCloud password. |
| `auth.domain` | `com` | `com`, `cn` | Apple iCloud domain. Use `cn` only for China-region iCloud accounts. |
| `download.directory` | unset | Path that is not a protected system directory | Destination root for synced and imported media. |
| `download.folder_structure` | `%Y/%m/%d` | strftime template plus optional leading `{library}`; `none` | Directory template for unfiled and library-wide files. |
| `download.folder_structure_albums` | `{album}` | strftime template plus optional leading `{library}` and leading `{album}` | Directory template for album passes. |
| `download.folder_structure_smart_folders` | `{smart-folder}` | strftime template plus optional leading `{library}` and leading `{smart-folder}` | Directory template for smart-folder passes. |
| `download.threads` | `10`; `1` when `bandwidth_limit` is set and `threads` is unset | Integer `1..64` | Total worker maximum across active passes; full enumeration divides the budget across concurrent passes, rounding down. |
| `download.bandwidth_limit` | unset | Positive byte rate with optional `K`, `M`, `G`, `Ki`, `Mi`, `Gi` suffix | Caps total download throughput. |
| `download.legacy_preservation_allow_hardlinks` | `false` | `true`, `false`; TOML only | Waives a legacy-preservation link-count check; shared inodes still need external-writer coordination and can receive timestamp changes. Read [Draft: the trust limits](https://github.com/rhoopr/kei/blob/17954394a826c33604b34c78147778ab4657c5c4/docs/backup-maintenance.md#legacy-preservation-and-hardlinks). |
| `download.temp_suffix` | `.kei-tmp` | Filename suffix string | Suffix for partial media downloads; metadata writers use separate unique names. Cleanup requires ownership evidence. |
| `download.retry.per_transfer` | `3` | Integer `0..100` | Retries inside a single transfer. |
| `download.retry.per_asset` | `10` | Integer `0` or greater; `0` disables the cap | Lifetime cap on download attempts per asset across sync runs. |
| `filters.libraries` | `["primary"]` | `primary`, `shared`, `all`, `none`, zone name, `!name`, `=literal` | Selects libraries for default library and unfiled passes. |
| `filters.albums` | `["all"]` | `all`, `none`, album name, `!name`, `=literal` | Selects user album passes. |
| `filters.smart_folders` | `["none"]` | `none`, `all`, `all-with-sensitive`, folder name, `!name`, `=literal` | Selects Apple smart-folder passes. |
| `filters.unfiled` | `true` | `true`, `false` | Also syncs photos that are not in a user album. |
| `filters.media` | `["photos", "videos", "live-photos"]` | Non-empty array of `photos`, `videos`, `live-photos` | Selects media categories before download planning. |
| `filters.filename_exclude` | `[]` | Array of glob patterns | Skips candidate files whose derived filename matches any pattern. |
| `filters.recent` | unset | Positive integer count, or day window such as `"30d"` | Permanently limits sync to recent assets. |
| `filters.recent_scope` | `global` | `global`, `per-filter` | Controls where count-form `recent` applies. Only valid with count-form `recent`. |
| `filters.skip_created_before` | unset | `YYYY-MM-DD`, `YYYY-MM-DDTHH:MM:SS`, or day interval such as `30d` | Skips assets created before the resolved local timestamp. |
| `filters.skip_created_after` | unset | `YYYY-MM-DD`, `YYYY-MM-DDTHH:MM:SS`, or day interval such as `7d` | Skips assets created after the resolved local timestamp. |
| `photos.resolution` | `original` | `original`, `medium`, `thumb`, `none` | Primary still/video rendition to download. `none` requires `edited` or `alternative`. |
| `photos.live_resolution` | `original` | `original`, `medium`, `thumb` | Live Photo MOV rendition to download when live-photo video is included. |
| `photos.live_photo_mode` | `both` | `both`, `image-only`, `video-only`, `skip` | Downloads the Live Photo still image, MOV, both, or neither. |
| `photos.live_photo_mov_filename_policy` | `suffix` | `suffix`, `original` | Names Live Photo MOV files with kei's paired suffix or Apple's original MOV name. |
| `photos.edited` | `false` | `true`, `false` | Also downloads adjusted or edited stills and videos. |
| `photos.edited_naming` | `suffix` | `suffix`, `primary`; primary requires edited=true | Opt-in management of owned ordinary filenames with preserved originals/history; read [the layout guide](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/docs/edited-primary.md). |
| `photos.alternative` | `false` | `true`, `false` | Also downloads alternative or RAW sibling resources. |
| `photos.raw_policy` | `as-is` | `as-is`, `prefer-raw`, `prefer-jpeg` | Chooses how RAW+JPEG pairs are aligned. |
| `photos.file_match_policy` | `name-size-dedup-with-suffix` | `name-size-dedup-with-suffix`, `name-id7` | Controls path matching for import-existing and skip-existing decisions. |
| `photos.force_resolution` | `false` | `true`, `false` | Skips assets missing the selected primary resolution instead of falling back. |
| `photos.keep_unicode_in_filenames` | `false` | `true`, `false` | Keeps Unicode in filenames instead of ASCII-safe icloudpd-style names. |
| `metadata.set_exif_datetime` | `false` | `true`, `false` | Writes missing capture dates, including supported HEIF XMP with the xmp feature; ordinary writes preserve native timestamps. |
| `metadata.set_exif_rating` | `false` | `true`, `false` | Writes favorite/rating metadata where supported. |
| `metadata.set_exif_gps` | `false` | `true`, `false` | Writes GPS metadata where supported. |
| `metadata.set_exif_description` | `false` | `true`, `false` | Writes description/caption metadata where supported. |
| `metadata.embed_xmp` | `false` | `true`, `false`; default builds with `xmp` feature | Embeds XMP metadata in supported media files. |
| `metadata.xmp_sidecar` | `false` | `true`, `false`; default builds with `xmp` feature | Writes XMP sidecar files next to downloaded media. |
| `watch.interval` | unset for `kei sync`; `kei service run` falls back to `86400` seconds | Integer seconds `60..86400` | Runs sync repeatedly with this delay between cycles. |
| `watch.notify_systemd` | auto-detect from `NOTIFY_SOCKET` | `true`, `false` | Sends systemd readiness and watchdog notifications. |
| `watch.pid_file` | unset | Path | Writes a PID file while sync/watch/service is running. |
| `watch.reconcile_every_n_cycles` | `0` | Integer `0` or greater; `0` disables it | Full diagnostic scan every Nth watch cycle; warns without changing rows. A separate bounded automatic drift probe can mark rows failed. |
| `notifications.script` | unset | Executable script path | Runs after sync events with `KEI_EVENT`, `KEI_MESSAGE`, `KEI_ICLOUD_USERNAME`, `KEI_REPORT_JSON`, and `KEI_*` stats. |
| `report.json` | unset | Path | Atomically writes the latest sync report JSON after each cycle. |
| `server.bind` | `0.0.0.0` | IP address such as `0.0.0.0` or `127.0.0.1` | Bind address for `/healthz` and `/metrics` in watch/service mode. |
| `server.port` | `9090` | TCP port `0..65535` | Port for `/healthz` and `/metrics` in watch/service mode. |
| `ui.friendly` | auto; on for plain interactive terminals, off for service/container/machine-output contexts | `true`, `false` | Requests friendly terminal progress and summaries when the environment allows it. |
| `ui.progress_bar` | `true` | `true`, `false` | Durable progress-bar preference. `--no-progress-bar` can still disable it for one run. |
| `import.strict` | `false` | `true`, `false` | During import-existing, verifies a cloud prefix before adopting same-name, same-size files. |

Plaintext `[auth].password` is not supported. Use `kei password set`, `[auth].password_file`, `[auth].password_command`, or `ICLOUD_PASSWORD` for automation.

## One-run flags

These are intentionally still CLI flags:

- `--dry-run`
- `--retry-failed`
- `--only-print-filenames`
- `--save-password`
- `--no-progress-bar`
- `--recent`
- `--recent-scope`
- `--skip-created-before`
- `--skip-created-after`

`recent`, `skip_created_before`, and `skip_created_after` also have TOML keys for users who intentionally run a permanently scoped mirror.

## Docker example

`./config/config.toml`:

```toml
[auth]
username = "me@example.com"

[download]
directory = "/photos"

[watch]
interval = 3600
```

Compose mounts that file at `/config/config.toml`. See [Docker](Docker).

## Inspecting config

```sh
kei config show
kei config show --config /path/to/config.toml
```

`config show` prints the resolved TOML. It is the migration aid for old flag/env setups.

Use `kei config setup` to run the interactive wizard.

## Version and upgrade checks

Stable guidance here targets v0.25.3. Read [Upgrade](Upgrade) before opening existing state with a newer binary/image. Main and package versions can differ; [Development](Development) is revision-scoped. [Backup maintenance](Backup-Maintenance) distinguishes inspection from explicit repair.

## Related

- [v0.20 Migration](v0.20-Migration)
- [Credentials](Credentials)
- [Docker](Docker)
