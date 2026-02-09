# `--temp-suffix`

Set the file extension used for in-progress downloads.

## Usage

```sh
# Use default (.icloudpd-tmp)
icloudpd-rs -u my@email.address -d /photos

# Use custom suffix
icloudpd-rs -u my@email.address -d /photos --temp-suffix .downloading
```

## Details

- **Default**: `.icloudpd-tmp`
- **Type**: String

Partial downloads are written to a temporary file with this suffix, then atomically renamed to the final filename on completion. The default was changed from `.part` in v0.2.0 to avoid conflicts with Nextcloud, Seafile, and other WebDAV sync clients that reject or delete `.part` files.

If you are not using a sync client that conflicts with `.part`, or if you want to match Python icloudpd's behavior, you can set `--temp-suffix .part`.

## See Also

- [Download Pipeline](Download-Pipeline)
