# `--set-exif-description`

Write the EXIF `ImageDescription` tag from iCloud description / title.

## Usage

```sh
kei sync -u my@email.address -d /photos --set-exif-description
kei sync -u my@email.address -d /photos --set-exif-description=false
```

## Details

- **Default**: `false`
- **Type**: Boolean flag
- **Env**: `KEI_SET_EXIF_DESCRIPTION`
- **TOML**: `[download] set_exif_description`

Writes EXIF tag `0x010E` (ImageDescription) from the asset's iCloud description. If the asset has no description but does have a title, the title is used instead.

Apple stores both fields plist-encoded inside the CloudKit record. kei decodes the plist and writes the plain text into the EXIF tag.

## Atomicity

Writes go through a `.part` copy + rename. See [EXIF Handling](Exif) for the full write sequence.

## See Also

- [`--embed-xmp`](CLI‑embed-xmp) - richer metadata with full `dc:description` and `dc:title`
- [`--xmp-sidecar`](CLI‑xmp-sidecar)
- [`--set-exif-rating`](CLI‑set-exif-rating)
- [`--set-exif-gps`](CLI‑set-exif-gps)
- [EXIF Handling](Exif)
