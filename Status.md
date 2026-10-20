# `status`

Show a summary of the state database: total assets, download counts, service status, and last sync time.

Use the same account, realm and configuration as your worker. Opening owned state with a newer binary can migrate it, even for local inspection or an import preview. Read [Upgrade](Upgrade) and take the matched cold backup first; older unowned databases need [account-state adoption](Migrate-State).

## Usage

```sh
kei status
kei status --failed
kei status --pending
kei status --downloaded
```

## Flags

| Flag | Description |
|------|-------------|
| `--failed` | Show individual failed assets with error messages |
| `--pending` | Show pending assets with filename, ID, and last-seen time. Includes assets the current sync scope excludes via filters or album selection. |
| `--downloaded` | Show downloaded assets with filename, ID, and local path |

## Working with failures

`--failed` lists each asset that didn't download, along with the error. To retry only failed assets:

```sh
kei sync --retry-failed
```

Normal syncs also retry failed assets alongside new work.

## Metadata progress

Catalogue capture repair and configured local-output rewrites are separate work.
Automatic repair processes at most 500 stale assets per selected library per
cycle. Watch/service can follow up after at most 60 seconds when clean progress
leaves work; stalled/failed work uses normal cadence. A one-shot does one batch.
No provider changes does not mean no local work. See [Metadata output](Metadata-Output).

## Related

- [State Tracking](State-Tracking)
- [Service](Service)
