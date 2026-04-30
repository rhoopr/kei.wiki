# `--retry-failed`

Re-sync only previously-failed assets.

## Usage

```sh
kei sync -u my@email.address -d /photos --retry-failed
```

## Details

- **Type:** boolean flag
- **Default:** off

When set, kei skips the normal CloudKit enumeration path and instead re-queues every asset currently in `failed` state in the state DB. Useful after fixing a transient cause (CDN outage, disk full, expired session) without doing a full sync.

Failed assets are reset to `pending` and run through the standard download pipeline. Successes flip to `downloaded`; failures bump `download_attempts` and stay `failed` (subject to [`--max-download-attempts`](CLI‑max-download-attempts)).

This is also the path triggered automatically on subsequent normal syncs — every `failed` asset is retried alongside any new pending work. `--retry-failed` is the explicit "only do that, skip everything else" form.

## See Also

- [`--max-retries`](CLI‑max-retries)
- [`--max-download-attempts`](CLI‑max-download-attempts)
- [`kei status --failed`](Status) — list current failures with their error messages
- [State Tracking](State-Tracking)
