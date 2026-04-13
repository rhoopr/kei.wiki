# `--skip-videos`

Don't download video files.

## Usage

```sh
kei sync -u my@email.address -d /photos --skip-videos
```

## Details

- **Default**: `false`
- **Type**: Boolean flag

Filters out all video assets (MOV, MP4, etc.) from the download. Photos and live photo still images are still downloaded.

> [!NOTE]
> This does not affect live photo MOV companion files. Use [`--live-photo-mode`](CLI‑live-photo-mode) to control those.

## See Also

- [`--skip-photos`](CLI‑skip-photos)
- [`--live-photo-mode`](CLI‑live-photo-mode)
