# `--skip-created-after`

Skip assets created after a date or relative interval.

## Usage

```sh
kei sync --skip-created-after 2023-12-31
kei sync --skip-created-after 7d
```

## Details

- Default: none
- Type: ISO date or interval string
- TOML key: `[filters].skip_created_after`

Accepted formats match [`--skip-created-before`](CLI‑skip-created-before).

Use the TOML key for a permanent mirror scope. Use the CLI flag for one run.

## Related

- [`--skip-created-before`](CLI‑skip-created-before)
- [Content Filtering](Content-Filtering)
