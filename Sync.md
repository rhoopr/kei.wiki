# `sync`

Download photos from iCloud. This is the default command - running `kei` without a subcommand does the same thing as `kei sync`.

## Usage

```sh
# These are equivalent
kei sync -u my@email.address -d /photos
kei -u my@email.address -d /photos

# Dry run to preview what would be downloaded
kei sync -u my@email.address -d /photos --dry-run

# Sync specific albums
kei sync -u my@email.address -d /photos -a "Favorites" -a "Travel"

# Watch mode - sync every hour
kei sync -u my@email.address -d /photos --watch-with-interval 3600
```

## How It Works

Assets stream from iCloud's API directly into the download pipeline. Downloads start as soon as the first page of results arrives - no waiting for the full library count. On subsequent runs, a stored CloudKit syncToken detects changes in 1-2 API calls, skipping full enumeration entirely.

Files download concurrently (default: 10 threads), resume from partial `.kei-tmp` files via HTTP Range, and go through a two-phase cleanup pass that re-fetches expired CDN URLs for any failures.

See [Download Pipeline](Download-Pipeline), [Retry & Resilience](Retry), and [State Tracking](State-Tracking) for details.

## Flags

[Global flags](Home#global-flags) (`--username`, `--config`, `--data-dir`, `--domain`, `--log-level`) apply to this command.

### Password

| Flag | Description |
|------|-------------|
| [`-p, --password`](CLI‑password) | iCloud password |
| [`--password-file`](CLI‑password-file) | Read password from a file |
| [`--password-command`](CLI‑password-command) | Run a command to get the password |
| [`--save-password`](CLI‑save-password) | Persist password to credential store after auth |

### Content Selection

| Flag | Description |
|------|-------------|
| [`-a, --album`](CLI‑album) | User album(s) to sync. Repeatable. Sentinels `all` (default) / `none`. Inline `!name` exclusions. |
| [`--smart-folder`](CLI‑smart-folder) | Apple smart folder(s) to sync. Repeatable. Sentinels `all` / `all-with-sensitive` / `none` (default). New in v0.13. |
| [`--unfiled`](CLI‑unfiled) | Toggle the library-wide unfiled pass (default: `true`). New in v0.13. |
| [`--library`](CLI‑library) | Library zone(s) to sync. Repeatable. Sentinels `primary` (default) / `shared` / `all` / `none`. Inline `!name` exclusions. |
| [`--exclude-album`](CLI‑exclude-album) | Deprecated. Use `--album '!NAME'`. |
| [`--recent`](CLI‑recent) | Download only N most recent photos |
| [`--skip-videos`](CLI‑skip-videos) | Don't download videos |
| [`--skip-photos`](CLI‑skip-photos) | Don't download photos |
| [`--live-photo-mode`](CLI‑live-photo-mode) | Live photo handling: `both`, `image-only`, `video-only`, `skip` |
| [`--filename-exclude`](CLI‑filename-exclude) | Exclude files by glob pattern (repeatable) |
| [`--skip-created-before`](CLI‑skip-created-before) | Skip assets older than a date or interval |
| [`--skip-created-after`](CLI‑skip-created-after) | Skip assets newer than a date or interval |

See [Content Filtering](Content-Filtering) for how these interact.

### Download Options

| Flag | Description |
|------|-------------|
| [`-d, --download-dir`](CLI‑download-dir) | Local download directory (required). Renamed from `--directory` in v0.12.0; old name still parses with a deprecation warning. |
| [`--size`](CLI‑size) | Image size: `original`, `medium`, `thumb`, `adjusted`, `alternative` |
| [`--live-photo-size`](CLI‑live-photo-size) | Live photo MOV size variant |
| [`--force-size`](CLI‑force-size) | Skip assets that don't have the exact requested size |
| [`--align-raw`](CLI‑align-raw) | RAW/JPEG alignment: `as-is`, `original`, `alternative` |
| [`--folder-structure`](CLI‑folder-structure) | Unfiled-pass template (default: `%Y/%m/%d`) |
| [`--folder-structure-albums`](CLI‑folder-structure-albums) | Album-pass template (default: `{album}`). New in v0.13. |
| [`--folder-structure-smart-folders`](CLI‑folder-structure-smart-folders) | Smart-folder-pass template (default: `{smart-folder}`). New in v0.13. |
| [`--file-match-policy`](CLI‑file-match-policy) | File deduplication policy |
| [`--live-photo-mov-filename-policy`](CLI‑live-photo-mov-filename-policy) | MOV filename style: `suffix` or `original` |
| [`--keep-unicode-in-filenames`](CLI‑keep-unicode-in-filenames) | Preserve Unicode characters in filenames |
| [`--set-exif-datetime`](CLI‑set-exif-datetime) | Write EXIF date tags if missing |
| [`--set-exif-rating`](CLI‑set-exif-rating) | Write EXIF Rating tag (0x4746) from iCloud favorite / rating |
| [`--set-exif-gps`](CLI‑set-exif-gps) | Write EXIF GPS tags from iCloud location (only if missing) |
| [`--set-exif-description`](CLI‑set-exif-description) | Write EXIF ImageDescription from iCloud title / caption |
| [`--embed-xmp`](CLI‑embed-xmp) | Embed a full XMP packet into the downloaded media bytes |
| [`--xmp-sidecar`](CLI‑xmp-sidecar) | Write a `.xmp` sidecar next to each media file |
| [`--threads`](CLI‑threads) | Concurrent downloads (default: 10). Renamed from `--threads-num` in v0.12.0; old name still parses with a deprecation warning. |
| [`--bandwidth-limit`](CLI‑bandwidth-limit) | Cap total throughput (e.g. `10M`, `500K`, `2Mi`) |
| [`--no-progress-bar`](CLI‑no-progress-bar) | Disable progress bar |
| [`--temp-suffix`](CLI‑temp-suffix) | Temp file suffix (default: `.kei-tmp`) |

### Retry

| Flag | Description |
|------|-------------|
| [`--max-retries`](CLI‑max-retries) | Retry attempts per download (default: 3, max: 100). The initial backoff delay is now derived from this value; the explicit `--retry-delay` flag is deprecated and removed in v0.20.0. |
| [`--max-download-attempts`](CLI‑max-download-attempts) | Max total attempts per asset before skipping (default: 10) |
| [`--retry-failed`](CLI‑retry-failed) | Re-sync only previously failed assets |

See [Retry & Resilience](Retry) for backoff behavior and error classification.

### Operational

| Flag | Description |
|------|-------------|
| [`--watch-with-interval`](CLI‑watch-with-interval) | Re-sync every N seconds (minimum: 60) |
| [`--dry-run`](CLI‑dry-run) | Preview without writing files |
| [`--only-print-filenames`](CLI‑only-print-filenames) | Print download paths for scripting |
| [`--no-incremental`](CLI‑no-incremental) | Force full library enumeration |
| [`--notification-script`](CLI‑notification-script) | Run a script on sync events |
| [`--report-json`](CLI‑report-json) | Write a JSON summary after each sync cycle |
| [`--http-port`](CLI‑http-port) | Port for the built-in `/healthz` + `/metrics` HTTP server (default 9090, watch mode only) |
| [`--notify-systemd`](CLI‑notify-systemd) | systemd sd_notify integration |
| [`--pid-file`](CLI‑pid-file) | Write PID file for service managers |

See [Watch Mode](Watch-Mode) for continuous sync details.

## Related

- [Download Pipeline](Download-Pipeline)
- [Content Filtering](Content-Filtering)
- [State Tracking](State-Tracking)
- [Watch Mode](Watch-Mode)
- [Retry & Resilience](Retry)
- [Folder Structure](Folder-Structure)
- [Live Photos](Live-Photos)
- [EXIF Handling](Exif)
