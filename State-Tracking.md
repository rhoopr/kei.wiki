# State Tracking

kei uses a SQLite database to track the state of every asset across sync runs.

## Database Location

Stable v0.25.3 uses account-bound hashed filenames under the resolved `data_dir`, based on the exact configured username and iCloud realm. Do not construct the filename from a raw username or rename old databases into that namespace. [Account-state adoption](Migrate-State) covers older unowned databases; [the state owner](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/src/state/db/account.rs) validates ownership independently of schema version.

The default data directory is the parent of the resolved config file, normally `~/.config/kei`; Docker sets `KEI_DATA_DIR=/config`. Preserve a matched cold backup before a newer binary opens state, including through inspection commands.

## What's Tracked

For each iCloud asset:

| Field | Description |
|-------|-------------|
| `library` | CloudKit library zone, such as `PrimarySync` or a `SharedSync-*` zone |
| `asset_id` | Unique iCloud asset identifier |
| `version_size` | iCloud resource/version identifier for the downloaded variant |
| `status` | `pending`, `downloaded`, `failed`, or `policy_excluded` |
| `checksum` | Apple's MMCS checksum string from iCloud, kept for provider traceability |
| `download_checksum` | Download hash retained for integrity checks; historical recovery can have populated it from rewritten bytes |
| `local_checksum` | SHA-256 of the final local file, used by `verify --checksums` |
| `filename` | Original filename |
| `local_path` | Where the file was downloaded |
| `download_attempts` | Number of retry attempts |
| `last_error` | Error message from last failure |
| `created_at` | Asset creation date in iCloud |
| `downloaded_at` | When the file was downloaded locally |
| `metadata_hash` | Hash of captured provider metadata for rewrite/backfill checks |
| `imported_size`, `imported_mtime` | Import snapshot used to skip rehashing unchanged adopted files |

For each sync run:

| Field | Description |
|-------|-------------|
| `started_at` | When the sync began |
| `completed_at` | When the sync finished (null if interrupted) |
| `assets_seen` | Total assets enumerated from API |
| `assets_downloaded` | Successfully downloaded count |
| `assets_failed` | Failed download count |
| `enumeration_errors` | Count of hard enumeration errors observed during the run |
| `interrupted` | Whether the run was interrupted (legacy boolean; kept alongside `status` for back-compat) |
| `status` | Lifecycle: `running`, `complete`, or `interrupted`. A SIGKILL'd process leaves the row at `running`, which the next startup promotes to `interrupted`. |

## Benefits

### Near-Instant Subsequent Syncs

The first run enumerates the selected scope. Later runs use provider checkpoints, recorded paths, filesystem checks, and metadata-aware size/checksum evidence to avoid repeated downloads. A downloaded row is not proof that local bytes still exist or are intact.

### Automatic Re-Download

When sync checks a recorded path and finds it missing, normal retry can download it without overwriting another file. An unchanged provider precheck is not a complete local integrity scan. Run `reconcile` to record missing/truncated state; replacement of an existing truncated file needs explicit repair consent.

### Failed Asset Tracking

Assets that fail to download are marked as `failed` with their error message. This includes assets that exhaust retry budgets from `[download.retry]` - they're moved from `pending` to `failed` with a descriptive error rather than being silently skipped.

You can view failed assets with `kei status --failed`. Normal retry preparation resets eligible non-deleted failed rows to pending and clears stale pending attempt counts in the selected library. This gives the per-run cap a fresh budget; it does not guarantee every row can be downloaded or clear unresolved identity/checkpoint obligations. See [retry layers](Retry) and [failed-only selection](CLI‑retry-failed).

### Resume After Interruption

If a sync is interrupted (Ctrl+C, crash, reboot), the next run picks up where it left off. Assets already downloaded are skipped, and only pending/failed assets are attempted.

## Incremental Sync

Apple indexing can make downloads provisional and retain recovery obligations across restarts. A `FINISHED` observation alone does not clear inventory/materialization/replay work. See [Incomplete backups](Incomplete-Backups) before resetting tokens to address a hold.

After the first full sync, kei stores a CloudKit syncToken for each library zone. On the next run, it calls Apple's `changes/database` endpoint to check if anything changed. A clean unchanged cycle can avoid full enumeration. Pending capture, output, reconciliation, or retry work can still require processing.

When changes exist, the `changes/zone` endpoint returns only new, modified, or deleted records since the last token. Created assets are downloaded normally. Deletions and hidden assets are written to state and skipped. kei only advances the stored token after the relevant pass and cycle finish safely.

Tokens are stored per-zone in the `metadata` table as `sync_token:{zone_name}`.

Watch mode also tracks Apple's database-level changes token separately as `db_sync_token`. It is advanced only after the selected-zone cycle completes safely. If Apple returns an empty complete precheck page, kei skips that wakeup but keeps the prior database token so the next wakeup rechecks from a known checkpoint.

### Token withholding on partial failure

Zone progress requires complete enumeration proof and durable exact recovery
work. A transfer failure can permit zone progress when those conditions hold.
Malformed identity, failed grouping/state writes, incomplete enumeration, or
unsafe reconciliation preserve the affected checkpoint. Count differences alone
are diagnostics, not authoritative enumeration proof. Bounded runs can advance
only when the bound did not truncate the stream.

The aggregate database precheck token has stricter clean-cycle and scope gates.
Report checkpoint reasons separately from failed-download counts; see
[Reports and Metrics](Reports-and-Metrics).

### Fallback behavior

If Apple rejects a stored token (expired or invalid), kei logs a warning and automatically falls back to a full enumeration. The new token from the full sync is stored for next time. No manual intervention needed.

Pending/failed work normally uses targeted provider revalidation and exact retry tasks, with full-enumeration fallback where required. Unknown or transient provider identity remains durable retry evidence. Policy-excluded rows are not deleted merely because filters omit them.

Path changes preserve provider checkpoints while local catalogue paths reconcile. Eligibility changes preserve active checkpoints while replacement inventory proof is built. Date-only filter changes do not automatically relocate files. See [Backup maintenance](Backup-Maintenance).

Album-filtered runs can avoid a full library enumeration once trusted album membership snapshots exist. If a selected album lacks a trusted snapshot, kei can run a targeted album backfill to build one, then use incremental routing later.

Transient zone-level errors (THROTTLED, RETRY_LATER, etc.) don't trigger a full re-enumeration. Only `InvalidToken` and `ZoneNotFound` cause a fallback. Other errors propagate and the sync retries with the existing token on the next cycle.

### Full enumeration reasons

When a run uses full enumeration instead of incremental sync, kei records a bounded `full_enumeration_reason` in the JSON report, structured logs, and Prometheus metrics. Current reasons include:

| Reason | Meaning |
|--------|---------|
| `no_stored_token` | First run, reset tokens, or no usable token for the zone |
| `retry_failed_rows` | Failed-row fallback requires a full view |
| `pending_rows` | Pending-row fallback requires a full view |
| `metadata_backfill` | Metadata rewrite/backfill work needs a full asset view |
| `album_relation_hydration_incomplete` | Album relation data is not trusted enough for incremental routing yet |
| `enum_config_hash_drift` | Enumeration-affecting config changed |
| `download_config_hash_drift` | Path-affecting download config changed |
| `explicit_retry_failed` | The run was started with `--retry-failed` |
| `other_static_reason` | A less specific safe fallback path was used |

### Forcing a full scan

Clear stored sync tokens, then run sync again:

```sh
kei reset sync-token
kei sync
```

See [`kei reset sync-token`](CLI‑reset-sync-token).

## Subcommands

The state database enables several management commands:

| Command | Description |
|---------|-------------|
| `status` | Show sync status and database summary |
| `status --failed` | List failed assets with error messages |
| `sync --retry-failed` | Reset failed assets to pending and re-sync |
| `reset state` | Delete the database and start fresh |
| `reset sync-token` | Clear stored sync tokens |
| `import-existing` | Scan local files and mark matching assets as downloaded |
| `verify` | Check that downloaded files still exist |
| `verify --checksums` | Also verify SHA256 checksums |

## Import Existing Files

If you have files from a previous tool (Python icloudpd, manual download, etc.), use `import-existing` to populate the database:

```sh
kei import-existing --config ~/.config/kei/config.toml
```

This scans the download directory, matches files to iCloud assets by filename and size, and marks them as downloaded. The next sync will skip these files.

## Reset State

State reset is destructive. Preserve a backup before using it:

```sh
kei reset state --yes
```

This discards ownership and recovery evidence. Back up first; existing files still follow normal adoption/publication rules. Do not use state reset for auth recovery or downgrade.

## Database Schema

The database uses SQLite. Stable v0.25.3 uses schema **v35**. The v1-v25 list below records historical highlights, not the complete current schema. Migrations apply automatically when upgrading kei versions; each step runs inside a `SAVEPOINT` so a failure rolls back only that step.

The historical core tables below remain useful reference; the [v0.25.3 schema owner](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/src/state/schema.rs) defines the additional current tables. Migrations require owned state; unowned legacy databases use explicit account adoption.

Tables:

- `assets` - one row per iCloud asset version, keyed by `(library, id, version_size)`
- `sync_runs` - one row per sync execution, including lifecycle status and enumeration error counts
- `metadata` - key-value store for sync tokens, schema markers, and the shared-library notice latch
- `asset_albums` - many-to-many between assets and album names, scoped by library
- `asset_people` - face-recognition labels per asset, scoped by library
- `album_containers`, `album_membership_snapshots`, `asset_album_memberships` - trusted album membership cache for album-aware incremental routing

Schema-version highlights:

| Version | Change |
|---------|--------|
| v1 | `assets` (with `(id, version_size)` PK) and `sync_runs` |
| v2 | `metadata` key-value table |
| v3 | `assets.local_checksum` column (locally-computed SHA-256) |
| v4 | `assets.download_checksum` column (pre-EXIF download hash) |
| v5 | Provider-agnostic metadata columns (`source`, `is_favorite`, `rating`, GPS, `media_subtype`, `keywords`, `description`, `provider_data`, `metadata_hash`, etc.) plus the `asset_albums` and `asset_people` tables. Sync tokens are invalidated on the first crossing so the metadata backfill repopulates without re-downloading files. |
| v6 | `assets.metadata_write_failed_at` so the metadata-only rewrite path can re-drive failed EXIF/XMP embeds on subsequent syncs. |
| v7 | `sync_runs.status` lifecycle column (`running` / `complete` / `interrupted`); existing rows are backfilled from the `(completed_at, interrupted)` pair. |
| v8 | Adds `library` to the `assets` primary key so shared-library assets cannot collide with primary-library assets. |
| v9 | Adds `library` to `asset_albums` and `asset_people` primary keys. |
| v10 | Adds `sync_runs.enumeration_errors` for hard enumeration failure reporting. |
| v11 | Adds `assets.imported_size` and `assets.imported_mtime` so repeated `import-existing` runs can skip SHA-256 reads when size and mtime are unchanged. |
| v12 | Adds album container and membership snapshot tables used by album-aware incremental routing. |
| v13 | Adds inventory-drop columns to `sync_runs` so local drift detection can be reported from run history. |
| v14 | Adds scoped database pre-check token provenance for selected-library and selected-zone incremental checks. |
| v15 | Adds per-library `CPLAsset.recordName` to `CPLMaster` mappings so hard-delete tombstones can be resolved safely. |
| v16 | Durable unknown/transient provider-verification evidence |
| v17 | Durable legacy master-row owner |
| v18 | Metadata-capture revisions and per-library repair state |
| v19 | Owned temporary-file claims |
| v20 | Capture-repair intent and prepared-output receipts |
| v21 | Per-path metadata evidence/retries for known catalogue paths |
| v22 | Reverse lookup index for legacy owners |
| v23 | Verified source checksum; historical provenance stays unknown |
| v24 | Persistent reconciliation destination reservations |
| v25 | Provider-content-specific reservations; unknown legacy choices remain occupied |

## Upgrade and evidence limits

See [Upgrade](Upgrade) and [account adoption](Migrate-State) for current stable backup/restore and ownership requirements, plus fractional timestamp compatibility,
and migrations v16 through v25. The later migrations add provider verification,
legacy owners, capture revisions, owned temporary files, capture-repair receipts,
per-path evidence, reverse lookup, verified source checksums, and content-specific
reconciliation reservations. Older binaries reject newer schemas.

`asset_metadata_paths.source_checksum` proves verified original-source bytes;
it is distinct from provider MMCS identity and local/download hashes. Historical
provenance stays unknown. Per-path migration does not discover all old copies.
Resetting state discards recovery/ownership evidence and is not a downgrade.

## Related

- [Download Pipeline](Download-Pipeline)
- [Retry & Resilience](Retry)
