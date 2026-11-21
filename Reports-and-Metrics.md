# Reports and Metrics

kei can write machine-readable sync status for service, Docker, and watch-mode deployments.

## JSON sync report

Raw cycle reports include account details, paths and asset/error information even when passwords are absent. Keep them private; [Support](Support) describes the allowlisted offline export. The field tables below cover the earlier core schema; optional managed-layout and unresolved-work fields also exist in v0.25.3.

Set a report path in TOML:

```toml
[report]
json = "/config/sync_report.json"
```

kei atomically rewrites the file after each completed sync cycle. Skipped watch wakeups do not overwrite the previous report.

Top-level fields:

| Field | Description |
|---|---|
| `version` | Report schema version. Current value is the string `"3"`. |
| `kei_version` | kei binary version that wrote the report. |
| `timestamp` | ISO 8601 timestamp when the report was generated. |
| `status` | Cycle outcome: `success`, `partial_failure`, `interrupted`, or `session_expired`. |
| `options` | Resolved run options with no secrets. |
| `stats` | Sync counters and safety telemetry. |
| `failed_assets` | Up to 200 failed asset entries from the state DB. Omitted when empty. |
| `failed_assets_truncated` | Number of additional failed rows omitted from `failed_assets`. Omitted when zero. |

`options` includes `username`, `download_dir`, `folder_structure`, `resolution`, `live_photo_mode`, `live_resolution`, `edited`, `alternative`, `raw_policy`, `file_match_policy`, `force_resolution`, `albums`, `library`, `media`, `skip_videos`, `skip_photos`, EXIF/XMP toggles, `threads`, and `dry_run`.

`stats` includes:

| Field | Description |
|---|---|
| `assets_seen` | Assets enumerated from iCloud in the cycle. |
| `api_total_at_start` | iCloud count observed before enumeration, when available. |
| `api_total_at_start_partial` | The starting count is only a partial multi-library total. |
| `downloaded` | Total media files downloaded. |
| `failed` | Download failures. |
| `skipped` | Per-reason skip breakdown. See [Skip reasons](#skip-reasons). |
| `bytes_downloaded` | Bytes received over the network. |
| `disk_bytes_written` | Bytes written to disk. |
| `exif_failures` | Metadata write failures. |
| `state_write_failures` | SQLite state write failures. |
| `metadata_capture_revision` | Optional integer revision; omitted when unavailable. |
| `metadata_capture_refreshed` | Integer count refreshed this cycle. |
| `metadata_capture_failures` | Integer count of capture repair failures. |
| `metadata_capture_remaining` | Integer count still requiring capture repair. |
| `enumeration_errors` | iCloud enumeration errors. |
| `count_probe_failures` | Best-effort pre-enumeration count probe failures. |
| `stale_pending_pruned` | Legacy counter, not populated by current targeted retry paths. Do not infer provider deletions from it; omission or unknown identity is not deletion proof. |
| `pagination_shortfall_warnings` | Count-only pagination shortfall warnings. |
| `pagination_shortfall_assets` | Missing asset count reported by pagination shortfall warnings. |
| `enumeration_incomplete` | Producer stopped before naturally exhausting iCloud enumeration. |
| `inventory_drop_warnings` | Cross-cycle inventory drop warnings. |
| `inventory_drop_assets` | Largest cross-cycle API inventory drop observed. |
| `inventory_drop_percent` | Percent drop for the largest inventory warning, when available. |
| `inventory_drop_previous_total` | Previous API total for the largest inventory warning, when available. |
| `inventory_drop_current_total` | Current API total for the largest inventory warning, when available. |
| `inventory_drop_library` | Library for the largest inventory warning, when available. |
| `sync_token_blocked` | `true` when token advancement was blocked for safety. |
| `sync_token_blocked_reason` | Bounded machine reason for a token block, when present. |
| `sync_token_blocked_source` | High-level owner of the token block: `kei`, `icloud`, or `unknown`. |
| `sync_token_blocked_explanation` | Human-readable explanation for the token block. |
| `full_enumeration_reason` | Bounded reason this cycle used full enumeration. |
| `sync_token_blocked_zone` | Library or zone affected by the token block, when known. |
| `sync_token_expected_receivers` | Expected full-enumeration token receiver count. |
| `sync_token_receivers_with_token` | Receivers that produced a non-blank token. |
| `sync_token_receivers_missing` | Receivers that completed without a token. |
| `sync_token_receivers_blank` | Receivers that produced a blank token. |
| `sync_token_receivers_dropped` | Token channels that dropped before reporting. |
| `sync_token_unique_values` | Unique non-blank token values observed. |
| `elapsed_secs` | Wall-clock cycle duration in seconds. |
| `interrupted` | `true` when shutdown interrupted the cycle. |
| `rate_limited` | Tasks that observed HTTP 429 or 503 during retry. |
| `photos_downloaded` | Photo and Live Photo still files downloaded. |
| `videos_downloaded` | Video and Live Photo MOV files downloaded. |

## Skip reasons

`stats.skipped` uses these fields:

| Field | Description |
|---|---|
| `by_state` | Already known from state. |
| `on_disk` | Existing local file was trusted and skipped. |
| `by_media_type` | Filtered by selected media types. |
| `by_date_range` | Filtered by date or recency bounds. |
| `by_live_photo` | Filtered by Live Photo mode. |
| `by_filename` | Filtered by derived filename or malformed filename data. |
| `by_excluded_album` | Filtered by excluded album selection. |
| `ampm_variant` | Existing AM/PM filename variant was skipped. |
| `duplicates` | Duplicate candidate skipped. |
| `retry_exhausted` | Per-asset retry budget exhausted. |
| `retry_only` | Skipped because `--retry-failed` only processes failed rows. |

## Full enumeration reasons

`full_enumeration_reason` uses a bounded vocabulary so dashboards can group it safely:

| Reason | Meaning |
|--------|---------|
| `no_stored_token` | First run, reset token, or no usable zone token |
| `retry_failed_rows` | Failed rows need another full look before retry |
| `pending_rows` | Pending rows from an earlier run still need work |
| `metadata_backfill` | Metadata rewrite/backfill work needs a full asset view |
| `album_relation_hydration_incomplete` | Album membership data is not trusted enough for incremental routing yet |
| `enum_config_hash_drift` | Enumeration-affecting config changed |
| `download_config_hash_drift` | Path-affecting download config changed |
| `explicit_retry_failed` | The run was started with `--retry-failed` |
| `other_static_reason` | A less specific safe fallback path was used |

See [State Tracking](State-Tracking#full-enumeration-reasons) for the sync-token side of the same behavior.

## Prometheus metrics

See [Monitor kei with Prometheus and Grafana](Prometheus-and-Grafana) for a scrape configuration and three dashboard panels.

The HTTP server exposes `/metrics` when watch or service mode is running:

```toml
[server]
bind = "0.0.0.0"
port = 9090
```

Counters are cumulative while the process runs. Prometheus/OpenMetrics exposes counter names with a `_total` suffix.

| Metric | Type | Description |
|---|---|---|
| `kei_sync_assets_seen_total` | Counter | Assets enumerated from iCloud. |
| `kei_sync_downloaded_total` | Counter | Assets successfully downloaded. |
| `kei_sync_failed_total` | Counter | Asset download failures. |
| `kei_sync_skipped_total{reason="..."}` | Counter | Assets skipped by reason. Reasons: `by_state`, `on_disk`, `by_media_type`, `by_date_range`, `by_live_photo`, `by_filename`, `by_excluded_album`, `ampm_variant`, `duplicates`, `retry_exhausted`, `retry_only`. |
| `kei_sync_bytes_downloaded_total` | Counter | Bytes received over the network. |
| `kei_sync_disk_bytes_written_total` | Counter | Bytes written to disk. |
| `kei_sync_exif_failures_total` | Counter | EXIF/XMP stamping failures. |
| `kei_sync_state_write_failures_total` | Counter | SQLite state write failures. |
| `kei_sync_enumeration_errors_total` | Counter | iCloud API enumeration errors. |
| `kei_sync_pagination_shortfall_warnings_total` | Counter | Count-only pagination shortfall warnings. |
| `kei_sync_pagination_shortfall_assets_total` | Counter | Missing assets reported by pagination shortfall warnings. |
| `kei_sync_token_blocked_cycles_total` | Counter | Cycles that blocked sync-token advancement for safety. |
| `kei_sync_full_enumeration_reason_total{reason="..."}` | Counter | Full-enumeration cycles by bounded reason. |
| `kei_sync_session_expirations_total` | Counter | Cycles aborted because the iCloud session expired. |
| `kei_sync_interrupted_cycles_total` | Counter | Cycles interrupted by shutdown. |
| `kei_sync_cycle_duration_seconds` | Gauge | Most recent cycle duration in seconds. |
| `kei_health_consecutive_failures` | Gauge | Consecutive sync cycle failures. |
| `kei_health_last_success_timestamp_seconds` | Gauge | Unix timestamp of the last successful cycle, or 0 before the first success. |
| `kei_db_assets_total{status="downloaded"}` | Gauge | Downloaded rows in the state DB. |
| `kei_db_assets_total{status="pending"}` | Gauge | Pending rows in the state DB. |
| `kei_db_assets_total{status="failed"}` | Gauge | Failed rows in the state DB. |
| `kei_db_assets_size_bytes{status="downloaded"}` | Gauge | Total bytes for downloaded rows in the state DB. |
| `kei_db_last_sync_assets_seen` | Gauge | Assets enumerated in the most recent sync cycle. |
| `kei_db_summary_read_failures_total` | Counter | Failed attempts to read DB summary data for metrics. |
| `kei_state_mark_downloaded_zero_rows_total` | Counter | `mark_downloaded` calls that matched no asset row. Non-zero means a producer/state invariant needs investigation. |
| `kei_state_mark_failed_zero_rows_total` | Counter | `mark_failed` calls that matched no asset row. Non-zero means a failure was not persisted and needs investigation. |

Docker exposes the same endpoint inside the container. Publish the port if your Prometheus server runs outside the container.

## Health

The HTTP server also exposes `/healthz`. Docker's packaged healthcheck uses `KEI_HEALTHCHECK_PORT`, defaulting to 9090 inside the container; match it to `[server].port`.

`/healthz` returns the latest health snapshot as JSON: `last_sync_at`, `last_success_at`, `consecutive_failures`, and `last_error`. Before the first cycle it returns HTTP 503 with `{"status":"no sync cycle completed yet"}`. After cycles start, it returns HTTP 503 when there are at least 5 consecutive failures or the last success is stale.

kei writes `health.json` under the data directory after sync cycles. In Docker, that is `/config/health.json`.

## Notification scripts

Set a script path in TOML:

```toml
[notifications]
script = "/config/notify.sh"
```

Notification events:

| `KEI_EVENT` | When it fires |
|---|---|
| `2fa_required` | A headless run needs a 2FA code. |
| `sync_started` | A sync cycle is about to run. |
| `sync_complete` | A sync cycle completed successfully. |
| `sync_failed` | A sync cycle completed with failures. |
| `session_expired` | Session expired and re-authentication failed. |

Every script receives `KEI_EVENT`, `KEI_MESSAGE`, and `KEI_ICLOUD_USERNAME`. When available, it also receives `KEI_REPORT_JSON`.

Sync events receive these stats variables:

| Variable | Description |
|---|---|
| `KEI_ASSETS_SEEN` | Assets enumerated from iCloud. |
| `KEI_DOWNLOADED` | Download count. |
| `KEI_FAILED` | Failed download count. |
| `KEI_SKIPPED` | Total skipped assets. |
| `KEI_INTERRUPTED` | `true` when shutdown interrupted the cycle. |
| `KEI_BYTES_DOWNLOADED` | Bytes received over the network. |
| `KEI_DISK_BYTES` | Bytes written to disk. |
| `KEI_ELAPSED_SECS` | Cycle duration in seconds with one decimal place. |
| `KEI_EXIF_FAILURES` | EXIF/XMP stamping failures. |
| `KEI_STATE_WRITE_FAILURES` | SQLite state write failures. |
| `KEI_ENUMERATION_ERRORS` | iCloud enumeration errors. |
| `KEI_PAGINATION_SHORTFALL_WARNINGS` | Pagination shortfall warning count. |
| `KEI_PAGINATION_SHORTFALL_ASSETS` | Missing asset count from pagination shortfall warnings. |
| `KEI_SYNC_TOKEN_BLOCKED` | `true` when token advancement was blocked. |
| `KEI_SYNC_TOKEN_BLOCK_REASON` | Bounded token-block reason, only set when present. |
| `KEI_SKIPPED_BY_STATE` | Skip count from state. |
| `KEI_SKIPPED_ON_DISK` | Skip count from trusted local file. |
| `KEI_SKIPPED_BY_MEDIA_TYPE` | Skip count from media filters. |
| `KEI_SKIPPED_BY_DATE_RANGE` | Skip count from date filters. |
| `KEI_SKIPPED_BY_LIVE_PHOTO` | Skip count from Live Photo mode. |
| `KEI_SKIPPED_BY_FILENAME` | Skip count from filename filters or malformed filename data. |
| `KEI_SKIPPED_BY_EXCLUDED_ALBUM` | Skip count from excluded albums. |
| `KEI_SKIPPED_LIVE_PHOTO_VARIANT` | Skip count from existing AM/PM filename variant. |
| `KEI_SKIPPED_DUPLICATES` | Duplicate skip count. |
| `KEI_SKIPPED_RETRY_EXHAUSTED` | Skip count from exhausted retry budget. |
| `KEI_SKIPPED_RETRY_ONLY` | Skip count from `--retry-failed` scope. |

Scripts run through `/bin/sh` with stdin closed, stdout closed, stderr inherited, a 30 second timeout, and a maximum of 8 concurrent invocations. On Windows, configured notification scripts are ignored.

## Counter and checkpoint limits

Stable v0.25.3 includes #887, which fixed the demonstrated #818 transfer and media counter aggregation defect. Preserve that qualification for historical reports from affected builds; a fixed counter is still not proof of selected or historical cloud completeness.
A zero failed-download count does not clear metadata, state, enumeration, or
checkpoint failures. No media loss was demonstrated by that counter report.

Zone tokens can progress after transfer failures when enumeration proof and
exact durable retry work permit it. Aggregate database prechecks have stricter
gates. See [State Tracking](State-Tracking) and the serializer-backed sample in
[historical v0.24 validation evidence](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/docs/v0.24-validation.md).

## Related

- [State Tracking](State-Tracking)
- [Watch Mode](Watch-Mode)
- [Docker](Docker)
- [Service](Service)
