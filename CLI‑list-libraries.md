# `--list-libraries`

> **Deprecated:** use `kei list libraries` instead. This flag still works but prints a warning.

List all available iCloud Photos libraries and exit.

## Usage

```sh
kei -u my@email.address --list-libraries
```

## Details

- **Default**: `false`
- **Type**: Boolean flag

Lists both private and shared libraries available in your iCloud account, then exits without downloading. Use the zone names from this output with [`--library`](CLI‑library) to download from a specific library, or pass `--library all` to sync them all in one run.

## See Also

- [`--library`](CLI‑library)
- [`--list-albums`](CLI‑list-albums)
