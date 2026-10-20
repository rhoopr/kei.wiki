# Retry & Resilience

kei retries transient iCloud and download failures, verifies downloaded bytes, and records failed assets in the state database.

## Config

```toml
[download.retry]
per_transfer = 3
per_asset = 10
```

`per_transfer` is the retry budget inside one file transfer. `per_asset` bounds recorded rendition attempts during a run. Normal retry preparation resets eligible non-deleted failed rows to pending and clears stale pending attempt counts; it is not an irreversible lifetime stop across later runs. Set `per_asset = 0` to disable the cap.

## Error classification

| Type | Examples | Retried? |
|------|----------|----------|
| Transient | HTTP 5xx, 429, timeouts, connection resets, checksum mismatch | yes |
| Stop this same-URL transfer retry | HTTP 4xx except 429, disk I/O errors | no at this layer; session/URL recovery below is separate |

Checksum mismatches are treated as transient because they usually mean a truncated transfer or expired CDN URL.

HTML and JSON CDN error pages served as HTTP 200 are treated as retryable download failures. The response is rejected before it can be promoted to the final media path.

## Backoff

The initial delay is derived from `per_transfer`:

| `per_transfer` | Initial delay |
|---|---|
| 1-2 | 2s |
| 3 | 5s |
| 4-6 | 10s |
| 7+ | 30s |

Random jitter is added so concurrent downloads don't retry at the same moment. The exponential base is capped at 60 seconds, then integer jitter from zero up to (but excluding) the initial delay is added. For the default 5-second initial delay, a capped ordinary backoff sleeps 60-64 seconds. A server `Retry-After` override is separately capped and does not use that added jitter. This describes one pause, not the total duration of a sync or every recovery layer.

## Cleanup pass

The download pipeline has two phases:

1. Main pass - downloads all assets with per-file retries.
2. Cleanup pass - re-fetches CDN URLs for failures, then retries them at concurrency 1.

The cleanup pass handles expired CDN URLs during long syncs. A 401/403 can stop retries against that URL while the outer session owner reauthenticates and resumes eligible work; a nonretryable transfer classification does not mean account recovery is impossible. See [Authentication: mid-sync session recovery](Authentication#mid-sync-session-recovery).

When an unfiled pass is deferred behind album work, kei reopens the unfiled stream before it starts downloading. This gives the pass fresh signed URLs instead of using URLs fetched much earlier in the cycle.

## API call retries

Retries also apply to CloudKit calls:

- Album and photo enumeration
- Zone listing
- Library fetching

CloudKit sometimes returns HTTP 200 with retryable error codes in the JSON body, such as `TRY_AGAIN_LATER`, `CAS_OP_LOCK`, `RETRY_LATER`, or `THROTTLED`. kei detects and retries those too.

## Failed assets

Assets that still fail are marked `failed` with the error message. The next normal sync prepares failed assets for retry. Use `kei status --failed` to inspect them and [the failed-only control](CLI‑retry-failed) after fixing the cause. That control is not an offline DB replay or a promise to avoid provider enumeration.

Pending/failed work uses targeted identity revalidation and exact retry tasks, with full-enumeration fallback when needed. Unknown/transient identity stays durable. Policy-excluded rows are not provider deletions. Complete enumeration proof plus durable retries can permit zone progress after transfer failure; aggregate database prechecks require a cleaner result. See [State Tracking](State-Tracking).

## Related

- [State Tracking](State-Tracking)
- [Download Pipeline](Download-Pipeline)
- [Configuration](Configuration)
