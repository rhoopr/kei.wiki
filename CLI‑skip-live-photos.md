# `--skip-live-photos`

Don't download live photo MOV companion files.

## Usage

```sh
icloudpd-rs -u my@email.address -d /photos --skip-live-photos
```

## Details

- **Default**: `false`
- **Type**: Boolean flag

When a photo is a live photo, iCloud stores both a still image and a short MOV video. By default, both are downloaded. This flag skips the MOV companion — the still image is still downloaded.

## See Also

- [`--skip-videos`](CLI‑skip-videos)
- [`--live-photo-size`](CLI‑live-photo-size)
- [`--live-photo-mov-filename-policy`](CLI‑live-photo-mov-filename-policy)
- [Live Photos](Live-Photos)
