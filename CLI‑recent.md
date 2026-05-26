# `--recent`

Limit a sync to recent assets.

## Usage

```sh
# Limit by count per selected library, album, or smart-folder pass
kei sync --recent 100

# Limit to assets from the last 30 days
kei sync --recent 30d
```

## Details

- Default: none
- Type: integer count, or a days window such as `30d` for `sync`
- TOML key: `[filters].recent` for permanent count-limited mirrors

Numeric limits cap API pagination per selected library, album, or smart-folder pass. This is not a global exact file count. Filters and Live Photo components can change the final number of files.

The days form maps to `skip_created_before`. `import-existing --recent` accepts numeric counts only and errors on the days form.

Recent-limited full syncs don't advance full-enumeration sync tokens, because the library was intentionally only partly enumerated.

## Related

- [`--skip-created-before`](CLI‑skip-created-before)
- [`--skip-created-after`](CLI‑skip-created-after)
- [Content Filtering](Content-Filtering)
