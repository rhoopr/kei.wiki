# `reconcile`

Detect assets the state DB thinks are downloaded but are missing or truncated on disk, and mark them for re-download on the next sync.

## Usage

```sh
# Preview what would change (safe, no writes)
kei reconcile --dry-run

# Apply: flip every missing or truncated file's row to status=failed
kei reconcile
```

## What it does

For each asset with `status = 'downloaded'` in the state DB, check whether the recorded `local_path` still exists on disk and still has the expected size. If the file is missing or truncated, mark the row as `failed`. A later sync can retry missing files. Replacing an existing recorded truncated file requires explicit `kei sync --repair-truncated`; normal sync does not silently overwrite damaged bytes. Size checks account for recorded metadata rewrites.

## When to run it

- After manually moving, renaming, or deleting photos from the download directory.
- After restoring from a partial backup where not every file came back.
- After an external tool reorganized the tree (dedupers, migration scripts).
- When `kei status` reports fewer files on disk than the DB expects.

## Safety

- **Never deletes media.** Reconcile reads media but writes SQLite state unless `--dry-run` is used.
- **Never deletes DB rows.** Missing or truncated assets are flipped from `downloaded` to `failed`, not purged. The row keeps its metadata, checksum, and history.
- **`--dry-run` is a read-only preview.** Reports the count of would-flip assets; writes nothing.

## Flags

| Flag | Description |
|------|-------------|
| `--dry-run` | Preview the count without updating the state DB |

Common runtime flags such as `--config`, `--log-level`, `--friendly`, and `--no-friendly` apply to this command.

## Periodic reconcile in watch mode

Watch-mode users can run reconcile on a schedule with `[watch].reconcile_every_n_cycles` instead of invoking the command by hand. Off by default. Pair it with `[watch].interval` for things like hourly sync plus daily reconcile.

## Explicit replacement

After inspecting `kei reconcile --dry-run`, run `kei reconcile` to record damage,
then `kei sync --repair-truncated` only when replacement is intended. The writer
verifies the new download and old fingerprint before replacement. The option is
one-shot and rejected under `service run`. See [Backup maintenance](Backup-Maintenance).

This command is separate from automatic path reconciliation after config changes.
It is not a full checksum audit or general HEIF container repair.

## Related

- [State Tracking](State-Tracking)
- [`kei status`](Status)
- [`kei verify`](Verify) - cross-check SHA256 checksums (stricter, slower)
- [Watch Mode](Watch-Mode) - periodic reconcile in watch mode
