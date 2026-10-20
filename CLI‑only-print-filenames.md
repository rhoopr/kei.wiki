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

kei authenticates, enumerates, applies filters, derives paths, and prints planned paths without media downloads. It uses normal non-dry-run initialization, including runtime/auth files and opening owned state, which can migrate it. Print-only is not a no-write substitute for a cold backup.

This mode forces machine output. Friendly UI is disabled automatically.

Don't combine this with a configured watch interval. It is meant for one-shot inspection.

## Related

- [`--dry-run`](CLI‑dry-run)
- [Download Pipeline](Download-Pipeline)
- [Folder Structure](Folder-Structure)
