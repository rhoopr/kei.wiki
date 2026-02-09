# `--force-size`

Only download the requested size variant. Skip assets that don't have the exact size available, instead of falling back to the original.

## Usage

```sh
# Download only medium-sized versions; skip assets without a medium variant
icloudpd-rs -u my@email.address -d /photos --size medium --force-size
```

## Details

- **Default**: `false`
- **Type**: Boolean flag

By default, if the requested [`--size`](CLI‑size) variant isn't available for an asset, icloudpd-rs falls back to downloading the original. With `--force-size`, assets without the exact requested size are skipped entirely.

## See Also

- [`--size`](CLI‑size)
