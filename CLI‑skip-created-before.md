# `--skip-created-before`

Skip assets created before a date or relative interval.

## Usage

```sh
kei sync --skip-created-before 2024-01-01
kei sync --skip-created-before 30d
```

## Details

- Default: none
- Type: ISO date or interval string
- TOML key: `[filters].skip_created_before`

Accepted formats:

| Format | Example | Meaning |
|--------|---------|---------|
| ISO date | `2024-01-01` | Skip assets created before this date |
| Interval | `30d` | Skip assets older than 30 days from now |

Use the TOML key for a permanent mirror scope. Use the CLI flag for one run.

## Related

- [`--skip-created-after`](CLI‑skip-created-after)
- [`--recent`](CLI‑recent)
- [Content Filtering](Content-Filtering)
