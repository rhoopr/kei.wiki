# `--xmp-sidecar`

Write an `.xmp` sidecar file next to each downloaded media file.

## Usage

```sh
kei sync -u my@email.address -d /photos --xmp-sidecar
kei sync -u my@email.address -d /photos --xmp-sidecar=false
```

## Details

- **Default**: `false`
- **Type**: Boolean flag
- **Env**: `KEI_XMP_SIDECAR`
- **TOML**: `[download] xmp_sidecar`

Writes `IMG_1234.xmp` alongside `IMG_1234.JPG` (or `.HEIC`, `.MOV`, etc). The sidecar carries every available metadata field: favorite, rating, GPS, orientation, keywords, title, description, dimensions, timezone offset, and modification times.

Use this instead of [`--embed-xmp`](CLI‑embed-xmp) when:

- The file format doesn't support embedded XMP (raw formats, some video containers).
- You want metadata editable without rewriting the media file.
- Your asset manager (Darktable, digiKam) defaults to sidecars over in-file XMP.

`--embed-xmp` and `--xmp-sidecar` can be set together; they don't conflict.

## Merging with existing sidecars

If a sidecar already exists next to the file (written by Darktable, digiKam, Lightroom, Photo Mechanic, or another tool), kei parses its properties and layers kei's fields on top rather than overwriting the whole packet. Fields the existing sidecar already set take precedence on conflict, so your local edits survive.

A malformed sidecar logs a warning and falls back to a fresh packet.

## Atomicity

The sidecar writer uses the same `fs_util::atomic_install` helper as the sync-report writer: prefers rename, falls back to copy-to-sibling-then-rename under EXDEV. A crash mid-fallback leaves the sibling tmp file but never exposes a half-written sidecar at the destination path.

## See Also

- [`--embed-xmp`](CLI‑embed-xmp) - embed the packet in the media file instead of a sidecar
- [`--set-exif-rating`](CLI‑set-exif-rating)
- [`--set-exif-gps`](CLI‑set-exif-gps)
- [`--set-exif-description`](CLI‑set-exif-description)
- [EXIF Handling](Exif)
