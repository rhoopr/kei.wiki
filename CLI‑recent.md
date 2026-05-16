# `--recent`

Download only the N most recent photos.

## Usage

```sh
# Limit by count
kei sync -u my@email.address -d /photos --recent 100

# Limit to assets from the last 30 days
kei sync -u my@email.address -d /photos --recent 30d
```

## Details

- **Default**: None (download all)
- **Type**: Integer count, or a days window like `30d` for `sync`

With a number, limits the download to the N most recently added photos. When used with [`--album`](CLI‑album), the limit applies per pass.

With a days value, `sync` maps the value to [`--skip-created-before`](CLI‑skip-created-before). `import-existing` accepts numeric counts only and errors on the days form.

For numeric counts, API enumeration stops after N photos are fetched, avoiding the overhead of paginating through your entire library.

## See Also

- [`--skip-created-before`](CLI‑skip-created-before) / [`--skip-created-after`](CLI‑skip-created-after) for date-based filtering
