# `--no-incremental`

This flag was removed in v0.20.

Use [`kei reset sync-token`](Reset) when you need the next sync to do a full CloudKit enumeration.

```sh
kei reset sync-token
kei sync
```

`reset sync-token` clears stored CloudKit sync tokens but keeps download history. The next sync re-enumerates the selected libraries and stores fresh tokens when the run completes safely.

Use `--yes` for non-interactive runs:

```sh
kei reset sync-token --yes
```

## Related

- [`reset`](Reset)
- [State Tracking - Incremental Sync](State-Tracking#incremental-sync)
