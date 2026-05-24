# `--reset-sync-token`

This flag was removed in v0.20.

Use [`kei reset sync-token`](Reset) to clear stored sync tokens.

This deletes the per-zone syncToken entries from the state database's metadata table. The next sync performs a full library enumeration and stores fresh tokens.

Use this if incremental sync gets into a bad state, e.g. the server keeps rejecting the stored token even after automatic fallback.

## Usage

```sh
kei reset sync-token -u you@example.com
```

## Related

- [`--no-incremental`](CLI‑no-incremental)
- [State Tracking - Incremental Sync](State-Tracking#incremental-sync)
