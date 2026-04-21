# `--embed-xmp`

Embed a full XMP packet into the downloaded file.

## Usage

```sh
kei sync -u my@email.address -d /photos --embed-xmp
kei sync -u my@email.address -d /photos --embed-xmp=false
```

## Details

- **Default**: `false`
- **Type**: Boolean flag
- **Env**: `KEI_EMBED_XMP`
- **TOML**: `[download] embed_xmp`

Writes a complete XMP (Extensible Metadata Platform) packet into the file after it lands on disk. The packet carries every metadata field kei captured: favorite, rating, GPS, orientation, keywords, title, description, dimensions, timezone offset, and modification times.

Unlike individual `--set-exif-*` flags that write narrow EXIF tags, `--embed-xmp` delivers the whole metadata record in a format that Lightroom, Darktable, digiKam, Bridge, Photo Mechanic, and other asset managers natively understand.

## Supported formats

| Format | Write path |
|--------|-----------|
| JPEG | Adobe XMP Toolkit (vendored C++) |
| PNG | Adobe XMP Toolkit |
| TIFF | Adobe XMP Toolkit |
| MP4 | Adobe XMP Toolkit |
| MOV | Adobe XMP Toolkit |
| HEIC | pure-Rust `mp4-atom` writer |
| HEIF | pure-Rust `mp4-atom` writer |
| AVIF | pure-Rust `mp4-atom` writer |

For HEIC / HEIF / AVIF, the XMP packet is inserted as a MIME item inside the `meta` box. The encoded image bytes are not touched: the file's pixel content is byte-identical to the original, only the metadata container is extended.

## Drift detection

When iCloud metadata changes after download (you star a photo, add a keyword, edit the caption), kei detects the drift via `metadata_hash` comparison at the next sync and queues a rewrite pass. The already-downloaded file is patched in place without re-fetching the pixel bytes.

## Atomicity

Writes go through a `.part` copy + atomic rename. A RAII guard removes the `.meta-tmp` copy on any exit path, including a C++ FFI panic inside xmp_toolkit.

## See Also

- [`--xmp-sidecar`](CLI‑xmp-sidecar) - write an `.xmp` sidecar instead of modifying the file
- [`--set-exif-rating`](CLI‑set-exif-rating)
- [`--set-exif-gps`](CLI‑set-exif-gps)
- [`--set-exif-description`](CLI‑set-exif-description)
- [EXIF Handling](Exif)
