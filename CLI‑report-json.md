# --report-json

```
--report-json <path>
```

Write a JSON summary to `<path>` after each sync cycle. Designed for machine consumption - monitoring dashboards, Home Assistant, webhooks, or custom scripts that want structured data instead of parsing log output.

Also available as the `KEI_REPORT_JSON` environment variable.

## Output

The file contains a single JSON object with:

| Field | Type | Description |
|-------|------|-------------|
| `version` | string | Schema version (currently `"1"`) |
| `kei_version` | string | kei binary version |
| `timestamp` | string | ISO 8601 time the report was written |
| `status` | string | `"success"`, `"partial_failure"`, or `"session_expired"` |
| `options` | object | Resolved CLI/config options (no secrets) |
| `stats` | object | Download counts, byte totals, skip breakdown, timing |

### Stats fields

| Field | Type | Description |
|-------|------|-------------|
| `assets_seen` | number | Total assets enumerated from the API |
| `downloaded` | number | Successfully downloaded |
| `failed` | number | Failed downloads |
| `skipped` | object | Per-reason skip breakdown (see below) |
| `bytes_downloaded` | number | Bytes received from Apple's CDN |
| `disk_bytes_written` | number | Bytes written to disk (includes EXIF) |
| `exif_failures` | number | EXIF writes that failed |
| `state_write_failures` | number | State DB writes that failed |
| `enumeration_errors` | number | API enumeration errors |
| `elapsed_secs` | number | Wall-clock time for the sync cycle |
| `interrupted` | boolean | Whether the cycle was interrupted by a signal |

### Skip breakdown

The `skipped` object breaks down why assets were skipped:

| Field | Meaning |
|-------|---------|
| `by_state` | Already downloaded (in state DB) |
| `on_disk` | File exists on disk |
| `by_media_type` | Filtered by `--skip-videos`, `--skip-photos`, or `--live-photo-mode` |
| `by_date_range` | Filtered by `--skip-created-before/after` |
| `by_live_photo` | Live photo skipped by `--live-photo-mode skip` |
| `by_filename` | Matched `--filename-exclude` pattern |
| `by_excluded_album` | In an `--exclude-album` |
| `ampm_variant` | AM/PM filename variant of an existing file |
| `duplicates` | Duplicate filename with same size |
| `retry_exhausted` | Hit `--max-download-attempts` limit |
| `retry_only` | Skipped because `--retry-failed` is active |

## Example

```json
{
  "version": "1",
  "kei_version": "0.8.0",
  "timestamp": "2026-04-16T08:30:00Z",
  "status": "success",
  "options": {
    "username": "me@example.com",
    "directory": "/photos",
    "folder_structure": "%Y/%m/%d",
    "size": "original",
    "live_photo_mode": "both",
    "live_photo_size": "original",
    "file_match_policy": "namesizededupwithsuffix",
    "albums": [],
    "library": "primarysync",
    "skip_videos": false,
    "skip_photos": false,
    "set_exif_datetime": true,
    "threads_num": 10,
    "no_incremental": false,
    "dry_run": false
  },
  "stats": {
    "assets_seen": 400,
    "downloaded": 50,
    "failed": 0,
    "skipped": {
      "by_state": 300,
      "on_disk": 30,
      "by_media_type": 10,
      "by_date_range": 5,
      "by_live_photo": 0,
      "by_filename": 0,
      "by_excluded_album": 5,
      "ampm_variant": 0,
      "duplicates": 0,
      "retry_exhausted": 0,
      "retry_only": 0
    },
    "bytes_downloaded": 1200000000,
    "disk_bytes_written": 1300000000,
    "exif_failures": 0,
    "state_write_failures": 0,
    "enumeration_errors": 0,
    "elapsed_secs": 263.5,
    "interrupted": false
  }
}
```

## Behavior

- **Atomic writes** - written to a temp file first, then renamed. No partial or corrupt reports on crash.
- **Watch mode** - the file is overwritten after each cycle, so it always reflects the most recent sync.
- **CLI-only** - this flag isn't available in the TOML config. Use the `KEI_REPORT_JSON` env var in Docker.

## Related

- [Download Pipeline](Download-Pipeline) - what the stats track
- [Watch Mode](Watch-Mode) - continuous sync with per-cycle reports
- [`--notification-script`](CLI‑notification-script) - script-based notifications with the same stats as env vars
- [Docker](Docker) - headless monitoring setup
