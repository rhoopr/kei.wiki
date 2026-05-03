# `--max-download-attempts`

Maximum number of sync runs an asset gets before kei gives up on it.

## Usage

```sh
# Lower the threshold for flaky assets
kei sync -u my@email.address -d /photos --max-download-attempts 5

# Let assets retry indefinitely (not recommended)
kei sync -u my@email.address -d /photos --max-download-attempts 0
```

## Details

- **Default**: `10`
- **Type**: Integer (0 = unlimited)
- **Env**: `KEI_MAX_DOWNLOAD_ATTEMPTS`
- **TOML**: `[download.retry] max_download_attempts` (added in v0.13.2)

The attempt counter is tracked in the state DB and persists across sync runs. Each time an asset fails a download (after exhausting its per-attempt [`--max-retries`](CLI‑max-retries)), the counter increments. Once it hits this limit, the asset is marked `failed` and skipped on future syncs.

Failed assets show up in `kei status --failed`. Running `kei sync --retry-failed` resets all attempt counters and tries again.

This is different from `--max-retries`, which controls HTTP-level retries within a single download attempt. `--max-download-attempts` controls how many sync runs an asset gets across the lifetime of the state DB.

## See Also

- [`--max-retries`](CLI‑max-retries)
- [`--retry-failed`](CLI‑retry-failed)
- [Retry & Resilience](Retry)
- [State Tracking](State-Tracking)
