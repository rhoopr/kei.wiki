# --report-json

```
--report-json <path>
```

Write a JSON summary to `<path>` after each sync cycle. In watch mode, each cycle overwrites the same file. Also configurable via `KEI_REPORT_JSON` env var.

## Output

```json
{
  "version": "1",
  "kei_version": "0.8.0",
  "timestamp": "2026-04-16T12:00:00Z",
  "status": "success",
  "options": {
    "username": "me@example.com",
    "directory": "/photos",
    "folder_structure": "{:%Y/%m/%d}",
    "size": "original",
    "live_photo_mode": "original",
    "live_photo_size": "original",
    "file_match_policy": "name-size-dedup",
    "albums": [],
    "library": "personal",
    "skip_videos": false,
    "skip_photos": false,
    "set_exif_datetime": true,
    "threads_num": 4,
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
      "by_excluded_album": 0,
      "ampm_variant": 3,
      "duplicates": 0,
      "retry_exhausted": 2,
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

## Fields

- `version` - schema version. Currently `"1"`. Will increment if the structure changes.
- `status` - `"success"`, `"partial_failure"`, or `"session_expired"`.
- `options` - the resolved CLI/config options for this run. No secrets (password is excluded).
- `stats` - accumulated statistics. Same data exposed via `KEI_*` env vars in notification scripts.

## Usage

```sh
kei sync -u me@example.com -d /photos --report-json /config/report.json
```

The file is written atomically (temp file + rename) so readers won't see partial writes.

## Related

- [--notification-script](CLI-notification-script) - event-driven script with the same stats as env vars
- [Watch Mode](Watch-Mode) - running kei as a service
