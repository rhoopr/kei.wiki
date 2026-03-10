# --reset-sync-token

Clear all stored sync tokens before syncing.

This deletes the per-zone syncToken entries from the state database's metadata table. The next sync performs a full library enumeration and stores fresh tokens.

Use this if incremental sync gets into a bad state, e.g. the server keeps rejecting the stored token even after automatic fallback.

Available on `sync` and `retry-failed`.

## Usage

```sh
icloudpd-rs sync -u you@example.com -d ~/Photos --reset-sync-token
```

## TOML config

```toml
[download]
reset_sync_token = true
```

## Related

- [`--no-incremental`](CLI‑no-incremental)
- [State Tracking - Incremental Sync](State-Tracking#incremental-sync)
