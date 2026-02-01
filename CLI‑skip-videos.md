# `--skip-videos`

Don't download video files.

## Usage

```sh
icloudpd-rs -u my@email.address -d /photos --skip-videos
```

## Details

- **Default**: `false`
- **Type**: Boolean flag

Filters out all video assets (MOV, MP4, etc.) from the download. Photos and live photo still images are still downloaded.

> [!NOTE]
> This does not affect live photo MOV companion files. Use [`--skip-live-photos`](CLI‑skip-live-photos) to skip those.

## See Also

- [`--skip-photos`](CLI‑skip-photos)
- [`--skip-live-photos`](CLI‑skip-live-photos)
