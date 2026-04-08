# --no-incremental

Force a full library enumeration even when a stored sync token exists.

By default, kei uses CloudKit syncTokens to fetch only what changed since the last sync. This flag skips the token check and scans the full library.

Useful when you suspect incremental sync missed something, or after changing filters that affect which assets are visible.

Available on `sync` and `retry-failed`.

## Usage

```sh
kei sync -u you@example.com -d ~/Photos --no-incremental
```

## TOML config

Not available in the TOML config file. This is a one-shot flag intended for CLI use only.

## Related

- [`--reset-sync-token`](CLI‑reset-sync-token)
- [State Tracking - Incremental Sync](State-Tracking#incremental-sync)
