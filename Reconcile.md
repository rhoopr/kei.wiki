# `reconcile`

Detect assets the state DB thinks are downloaded but are missing or truncated on disk, and mark them for re-download on the next sync.

## Usage

```sh
# Preview repair-row changes; opening older owned state can still migrate it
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

- **Never deletes media.** Reconcile reads media and explicitly queues repair rows; `--dry-run` skips those row changes, while state opening can still migrate the database.
- **Never deletes DB rows.** Missing or truncated assets are flipped from `downloaded` to `failed`, not purged. The row keeps its metadata, checksum, and history.
- **`--dry-run` skips repair-row changes.** Opening owned state still uses the migration-capable database opener. Back up before inspection with a newer binary; preview is not a cold-backup operation.

## Flags

| Flag | Description |
|------|-------------|
| `--dry-run` | Preview repair-row changes; state opening can still migrate an older owned DB |

Global `--config`, `--log-level`, and `--verbose` apply to this command. Friendly-mode toggles belong to `sync`.

## Periodic reconcile in watch mode

Watch-mode users can enable a full diagnostic walk with `[watch].reconcile_every_n_cycles`, off by default. This scheduled walk only warns; it does not replace explicit state-writing `kei reconcile`. The separate bounded automatic drift probe can mark rows failed. See [Watch Mode](Watch-Mode#periodic-reconcile).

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
