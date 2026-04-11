# `--live-photo-mode`

Control which components of live photos are downloaded.

## Usage

```sh
# Download only the still image (skip MOV)
kei sync --live-photo-mode image-only

# Download only the MOV video
kei sync --live-photo-mode video-only

# Skip live photos entirely
kei sync --live-photo-mode skip
```

## Details

- **Default**: `both`
- **Type**: Enum (`both`, `image-only`, `video-only`, `skip`)
- **Env**: `KEI_LIVE_PHOTO_MODE`
- **TOML**: `[photos] live_photo_mode`

| Mode | Still image | MOV companion |
|------|-------------|---------------|
| `both` | Yes | Yes |
| `image-only` | Yes | No |
| `video-only` | No | Yes |
| `skip` | No | No |

This does not affect standalone videos or photos - use [`--skip-videos`](CLI‑skip-videos) and [`--skip-photos`](CLI‑skip-photos) for those.

Replaces the deprecated [`--skip-live-photos`](CLI‑skip-live-photos) flag, which maps to `--live-photo-mode skip`.

## See Also

- [`--live-photo-size`](CLI‑live-photo-size)
- [`--live-photo-mov-filename-policy`](CLI‑live-photo-mov-filename-policy)
- [Live Photos](Live-Photos)
