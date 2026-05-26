# `--reset-sync-token`

This flag was removed in v0.20.

Use [`kei reset sync-token`](Reset) to clear stored CloudKit sync tokens.

```sh
kei reset sync-token
kei sync
```

This keeps download history and clears the per-zone sync token rows. The next sync performs a full library enumeration and stores fresh tokens when the run completes safely.

Use `--yes` for non-interactive runs:

```sh
kei reset sync-token --yes
```

## Related

- [`reset`](Reset)
- [State Tracking - Incremental Sync](State-Tracking#incremental-sync)
