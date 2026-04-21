# `--set-exif-gps`

Write EXIF GPS tags from iCloud location metadata when the file lacks GPS.

## Usage

```sh
kei sync -u my@email.address -d /photos --set-exif-gps
kei sync -u my@email.address -d /photos --set-exif-gps=false
```

## Details

- **Default**: `false`
- **Type**: Boolean flag
- **Env**: `KEI_SET_EXIF_GPS`
- **TOML**: `[download] set_exif_gps`

Embeds latitude, longitude, and altitude into standard EXIF GPS tags when iCloud reports a location for the asset.

Defensive: GPS is only written if the file doesn't already have GPS tags. This avoids overwriting coordinates that the camera embedded (which are usually more accurate than iCloud's stored values).

Apple's location metadata is plist-encoded; kei decodes both the legacy plist format and the newer direct-field format that CloudKit returns for some assets.

## Atomicity

Writes go through a `.part` copy + rename. See [EXIF Handling](Exif) for the full write sequence.

## See Also

- [`--embed-xmp`](CLI‑embed-xmp) - richer metadata including GPS in XMP
- [`--xmp-sidecar`](CLI‑xmp-sidecar)
- [`--set-exif-rating`](CLI‑set-exif-rating)
- [`--set-exif-description`](CLI‑set-exif-description)
- [EXIF Handling](Exif)
