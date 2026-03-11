# State Tracking

icloudpd-rs uses a SQLite database to track the state of every asset across sync runs.

## Database Location

The state database is stored at `{cookie_directory}/{username}.db` (default: `~/.icloudpd-rs/{username}.db`).

## What's Tracked

For each iCloud asset:

| Field | Description |
|-------|-------------|
| `asset_id` | Unique iCloud asset identifier |
| `status` | `pending`, `downloaded`, or `failed` |
| `checksum` | SHA256 checksum from iCloud |
| `filename` | Original filename |
| `local_path` | Where the file was downloaded |
| `download_attempts` | Number of retry attempts |
| `last_error` | Error message from last failure |
| `created_at` | Asset creation date in iCloud |
| `downloaded_at` | When the file was downloaded locally |

For each sync run:

| Field | Description |
|-------|-------------|
| `started_at` | When the sync began |
| `completed_at` | When the sync finished (null if interrupted) |
| `assets_seen` | Total assets enumerated from API |
| `assets_downloaded` | Successfully downloaded count |
| `assets_failed` | Failed download count |
| `interrupted` | Whether the run was interrupted |

## Benefits

### Near-Instant Subsequent Syncs

On the first run, every asset is enumerated and downloaded. On subsequent runs, assets already marked as `downloaded` are skipped without any filesystem checks. This makes re-running icloudpd-rs nearly instant for unchanged libraries.

### Automatic Re-Download

If the database says a file is downloaded but the file is missing from disk, it's automatically re-downloaded. This handles cases where files were accidentally deleted or moved.

### Failed Asset Tracking

Assets that fail to download are marked as `failed` with their error message. You can:

- View failed assets with `icloudpd-rs status --failed`
- Retry them with `icloudpd-rs retry-failed`

### Resume After Interruption

If a sync is interrupted (Ctrl+C, crash, reboot), the next run picks up where it left off. Assets already downloaded are skipped, and only pending/failed assets are attempted.

## Incremental Sync

After the first full sync, icloudpd-rs stores a CloudKit syncToken for each library zone. On the next run, it calls Apple's `changes/database` endpoint to check if anything changed. If nothing did, the sync completes in 1-2 API calls instead of the ~75 needed for full library enumeration.

When changes exist, the `changes/zone` endpoint returns only new, modified, or deleted records since the last token. Created assets are downloaded normally. Deletions and hidden assets are logged and skipped. The token is updated after each page of results and persisted to the state DB, so interrupted incremental syncs resume from the last completed page.

Tokens are stored per-zone in the `metadata` table as `sync_token:{zone_name}`.

### Token withholding on partial failure

The sync token is only advanced when all downloads succeed. If downloads partially fail or the session expires mid-sync, the token stays at its previous value. On the next run, the same change events replay from the last good token, so nothing is silently lost.

### Fallback behavior

If Apple rejects a stored token (expired or invalid), icloudpd-rs logs a warning and automatically falls back to a full enumeration. The new token from the full sync is stored for next time. No manual intervention needed.

Transient zone-level errors (THROTTLED, RETRY_LATER, etc.) don't trigger a full re-enumeration. Only `InvalidToken` and `ZoneNotFound` cause a fallback. Other errors propagate and the sync retries with the existing token on the next cycle.

### Forcing a full scan

```sh
# Skip incremental, do a full enumeration this run
icloudpd-rs sync -u you@example.com -d ~/Photos --no-incremental

# Clear all stored tokens, then sync
icloudpd-rs sync -u you@example.com -d ~/Photos --reset-sync-token
```

Both flags are available on `sync` and `retry-failed`. See [`--no-incremental`](CLI‑no-incremental) and [`--reset-sync-token`](CLI‑reset-sync-token).

## Subcommands

The state database enables several management commands:

| Command | Description |
|---------|-------------|
| `status` | Show sync status and database summary |
| `status --failed` | List failed assets with error messages |
| `retry-failed` | Reset failed assets to pending and re-sync |
| `reset-state` | Delete the database and start fresh |
| `import-existing` | Scan local files and mark matching assets as downloaded |
| `verify` | Check that downloaded files still exist |
| `verify --checksums` | Also verify SHA256 checksums |

## Import Existing Files

If you have files from a previous tool (Python icloudpd, manual download, etc.), use `import-existing` to populate the database:

```sh
icloudpd-rs import-existing -u my@email.address -d /photos
```

This scans the download directory, matches files to iCloud assets by filename and size, and marks them as downloaded. The next sync will skip these files.

## Reset State

To start fresh and re-download everything:

```sh
icloudpd-rs reset-state -u my@email.address --yes
```

This deletes the database file. The next sync will treat all assets as new.

## Database Schema

The database uses SQLite with three tables:

- `assets` - One row per iCloud asset
- `sync_runs` - One row per sync execution
- `metadata` - Key-value store for sync tokens and config hashes

Schema migrations are handled automatically when upgrading icloudpd-rs versions.

## Related

- [Download Pipeline](Download-Pipeline)
- [Retry & Resilience](Retry)
