# `--only-print-filenames`

Print planned output paths, one per line, without downloading anything.

## Usage

```sh
kei sync --only-print-filenames
kei sync --config /path/to/config.toml --only-print-filenames
```

For scripting:

```sh
kei sync --only-print-filenames | wc -l
kei sync --only-print-filenames | grep '\.MOV$'
```

## Details

- Default: `false`
- Type: boolean flag
- Available on `sync` and `service run`
- Not available in TOML

kei authenticates, enumerates, applies filters, derives paths, and prints each path that would be written. It doesn't create files, write state rows, or advance sync tokens.

This mode forces machine output. Friendly UI is disabled automatically.

Don't combine this with a configured watch interval. It is meant for one-shot inspection.

## Related

- [`--dry-run`](CLI‑dry-run)
- [Download Pipeline](Download-Pipeline)
- [Folder Structure](Folder-Structure)
