# `--only-print-filenames`

Print the paths of files that would be downloaded, one per line, without actually downloading anything.

## Usage

```sh
kei sync -u my@email.address -d /photos --only-print-filenames
```

## Details

- **Default**: `false`
- **Type**: Boolean flag
- **Conflicts with**: `--watch-with-interval`

Performs full authentication, asset enumeration, and filtering, then prints each file path that would be written. No files are created or modified, and sync tokens are not advanced.

Similar to `--dry-run`, but outputs bare paths (one per line) with no additional logging, making it suitable for piping into other tools:

```sh
# Count how many files would be downloaded
kei sync -u my@email.address -d /photos --only-print-filenames | wc -l

# Check which MOV files would be downloaded
kei sync -u my@email.address -d /photos --only-print-filenames | grep '\.MOV$'
```

Available on `sync`.

## TOML config

Not available in the TOML config file. This is a one-shot flag intended for CLI use only.

## See Also

- [`--dry-run`](CLI‑dry-run)
- [Download Pipeline](Download-Pipeline)
