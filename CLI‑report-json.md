# `--report-json`

```
--report-json <path>
```

Write a JSON summary to `<path>` after each sync cycle. Use it for monitoring dashboards, Home Assistant, webhooks, or scripts that need structured data instead of log parsing.

Also available as `KEI_REPORT_JSON` and TOML `[report] json`.

## Output

The file contains one JSON object:

| Field | Type | Description |
|-------|------|-------------|
| `version` | string | Schema version, currently `"1"` |
| `kei_version` | string | kei binary version |
| `timestamp` | string | ISO 8601 time the report was written |
| `status` | string | `"success"`, `"interrupted"`, `"partial_failure"`, or `"session_expired"` |
| `options` | object | Resolved sync options, with no secrets |
| `stats` | object | Download counts, byte totals, skip breakdown, timing, and rate-limit counters |
| `failed_assets` | array | Up to 200 failed asset entries, omitted when empty |
| `failed_assets_truncated` | number | Count of omitted failed assets beyond the 200-entry cap |

### Stats fields

| Field | Type | Description |
|-------|------|-------------|
| `assets_seen` | number | Total assets enumerated from the API |
| `downloaded` | number | Successfully downloaded files |
| `failed` | number | Failed downloads |
| `skipped` | object | Per-reason skip breakdown |
| `bytes_downloaded` | number | Bytes received from Apple's CDN |
| `disk_bytes_written` | number | Bytes written to disk, including metadata rewrites |
| `exif_failures` | number | Metadata writes that failed |
| `state_write_failures` | number | State DB writes that failed |
| `enumeration_errors` | number | API enumeration errors |
| `elapsed_secs` | number | Wall-clock time for the sync cycle |
| `interrupted` | boolean | Whether the cycle was interrupted by a signal |
| `rate_limited` | number | Download tasks that saw HTTP 429 or 503 during retry |
| `photos_downloaded` | number | Photo files downloaded this cycle |
| `videos_downloaded` | number | Video files downloaded this cycle |

### Skip breakdown

The `skipped` object uses these keys:

| Field | Meaning |
|-------|---------|
| `by_state` | Already downloaded in the state DB |
| `on_disk` | File already exists on disk |
| `by_media_type` | Filtered by `--skip-videos`, `--skip-photos`, or `--live-photo-mode` |
| `by_date_range` | Filtered by `--skip-created-before` / `--skip-created-after` |
| `by_live_photo` | Live photo skipped by `--live-photo-mode skip` |
| `by_filename` | Matched `--filename-exclude` |
| `by_excluded_album` | In an excluded album |
| `ampm_variant` | AM/PM filename variant of an existing file |
| `duplicates` | Duplicate asset ID from the API |
| `retry_exhausted` | Hit `--max-download-attempts` |
| `retry_only` | Skipped because `--retry-failed` is active |

## Example

```json
{
  "version": "1",
  "kei_version": "0.14.2",
  "timestamp": "2026-05-16T08:30:00Z",
  "status": "success",
  "options": {
    "username": "me@example.com",
    "directory": "/photos",
    "folder_structure": "%Y/%m/%d",
    "size": "original",
    "live_photo_mode": "both",
    "live_photo_size": "original",
    "file_match_policy": "namesizededupwithsuffix",
    "albums": ["all"],
    "library": "primary",
    "skip_videos": false,
    "skip_photos": false,
    "set_exif_datetime": true,
    "set_exif_rating": false,
    "set_exif_gps": false,
    "set_exif_description": false,
    "embed_xmp": false,
    "xmp_sidecar": false,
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
    "interrupted": false,
    "rate_limited": 0,
    "photos_downloaded": 45,
    "videos_downloaded": 5
  }
}
```

`options.directory`, `options.threads_num`, and `options.no_incremental` keep their v0.13-era names until the planned schema v2 break in v0.20.0.

## Behavior

- Atomic writes: written to a temp file first, then renamed.
- Watch mode: overwritten after each cycle, so it reflects the latest cycle.
- One-shot sync: written once before the process exits.

## TOML config

```toml
[report]
json = "/config/sync_report.json"
```

## Related

- [Download Pipeline](Download-Pipeline)
- [Watch Mode](Watch-Mode)
- [`--notification-script`](CLI‑notification-script)
- [Docker](Docker)
