# `--list-libraries`

List all available iCloud Photos libraries and exit.

## Usage

```sh
icloudpd-rs -u my@email.address --list-libraries
```

## Details

- **Default**: `false`
- **Type**: Boolean flag

Lists both private and shared libraries available in your iCloud account, then exits without downloading. Use the zone names from this output with [`--library`](CLI‑library) to download from a specific library.

## See Also

- [`--library`](CLI‑library)
- [`--list-albums`](CLI‑list-albums)
