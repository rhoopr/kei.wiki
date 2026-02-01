# `--recent`

Download only the N most recent photos.

## Usage

```sh
icloudpd-rs -u my@email.address -d /photos --recent 100
```

## Details

- **Default**: None (download all)
- **Type**: Integer

Limits the download to the N most recently added photos. When used with [`--album`](CLI‑album), the limit applies per album.

API enumeration stops after N photos are fetched, avoiding the overhead of paginating through your entire library.

## See Also

- [`--skip-created-before`](CLI‑skip-created-before) / [`--skip-created-after`](CLI‑skip-created-after) for date-based filtering
