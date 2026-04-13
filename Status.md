# `status`

Show a summary of the state database - total assets, download counts, and last sync time.

## Usage

```sh
# Show sync summary
kei status -u my@email.address

# List failed assets with their error messages
kei status -u my@email.address --failed
```

## Flags

[Global flags](#global-flags) (`--username`, `--config`, `--data-dir`, `--domain`, `--log-level`) apply to this command.

| Flag | Description |
|------|-------------|
| `--failed` | Show individual failed assets with error messages |

## Working with Failures

`--failed` lists each asset that didn't download, along with the error. To retry them:

```sh
kei sync --retry-failed -u my@email.address -d /photos
```

This resets failed assets to pending and re-attempts the download.

## Related

- [State Tracking](State-Tracking)
