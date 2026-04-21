# `--set-exif-rating`

Write the EXIF `Rating` tag from iCloud favorite / rating metadata.

## Usage

```sh
kei sync -u my@email.address -d /photos --set-exif-rating
kei sync -u my@email.address -d /photos --set-exif-rating=false
```

## Details

- **Default**: `false`
- **Type**: Boolean flag
- **Env**: `KEI_SET_EXIF_RATING`
- **TOML**: `[download] set_exif_rating`

Writes EXIF tag `0x4746` (Rating, 1-5 scale):

- iCloud's favorite flag maps to rating=5 when no explicit rating is set.
- If iCloud provides an explicit rating, that value is used instead.
- Non-favorited, unrated photos get no tag written.

## Atomicity

Writes go through a `.part` copy + rename. A crash during the write never leaves a half-patched file at the destination path. See [EXIF Handling](Exif) for the full write sequence.

## See Also

- [`--embed-xmp`](CLI‑embed-xmp) - richer metadata in XMP packet
- [`--xmp-sidecar`](CLI‑xmp-sidecar) - sidecar file instead of in-place modification
- [`--set-exif-gps`](CLI‑set-exif-gps)
- [`--set-exif-description`](CLI‑set-exif-description)
- [EXIF Handling](Exif)
