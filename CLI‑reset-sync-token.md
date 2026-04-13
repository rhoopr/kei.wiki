# `--reset-sync-token`

> **Deprecated** - Use [`kei reset sync-token`](Reset) instead. This flag is hidden from `--help` but still accepted.

Clear all stored sync tokens before syncing.

This deletes the per-zone syncToken entries from the state database's metadata table. The next sync performs a full library enumeration and stores fresh tokens.

Use this if incremental sync gets into a bad state, e.g. the server keeps rejecting the stored token even after automatic fallback.

## Usage

```sh
# Preferred
kei reset sync-token -u you@example.com

# Still works (hidden flag on sync)
kei sync -u you@example.com -d ~/Photos --reset-sync-token
```

## Related

- [`--no-incremental`](CLI‑no-incremental)
- [State Tracking - Incremental Sync](State-Tracking#incremental-sync)
