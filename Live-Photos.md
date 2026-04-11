# Live Photos

Live photos consist of a still image and a short MOV video clip. kei downloads both components.

## How It Works

When a photo asset has a live photo component, the download pipeline creates two download tasks: one for the still image and one for the MOV file. Both are downloaded to the same directory, side by side.

## MOV Filename Policy

The [`--live-photo-mov-filename-policy`](CLI‑live-photo-mov-filename-policy) flag controls how the MOV file is named:

### `suffix` (default)

Adds a suffix to distinguish the MOV from the still image:

| Source | Still image | MOV file |
|--------|-------------|----------|
| HEIC | `IMG_1234.HEIC` | `IMG_1234_HEVC.MOV` |
| JPEG | `IMG_1234.JPG` | `IMG_1234.MOV` |

### `original`

Replaces the extension with `.MOV`:

| Source | Still image | MOV file |
|--------|-------------|----------|
| HEIC | `IMG_1234.HEIC` | `IMG_1234.MOV` |
| JPEG | `IMG_1234.JPG` | `IMG_1234.MOV` |

## MOV Collision Handling

If a regular video already exists at the same path as a live photo companion MOV, kei detects the collision by comparing file sizes. When the sizes differ (indicating a different file), the companion MOV is saved with the asset ID appended before the extension - for example, `IMG_0001-ASSET_ID.MOV`. If the sizes match, the file is assumed to be already downloaded and is skipped.

## MOV Size

The MOV video quality can be controlled independently from the still image using [`--live-photo-size`](CLI‑live-photo-size). Options are `original`, `medium`, `thumb`, and `adjusted`.

The `adjusted` option downloads Apple's edited version of the live photo MOV (if one exists). When no adjusted version is available, it falls back to `original` unless `--force-size` is set.

## Dedup Suffix Consistency

When two live photos share the same base filename and size-based deduplication adds a suffix to the HEIC (e.g., `IMG_1234-12345.HEIC`), the MOV companion now derives from the deduped HEIC name (`IMG_1234-12345_HEVC.MOV`). This keeps the pair visually matched on disk.

## Live Photo Mode

Use [`--live-photo-mode`](CLI‑live-photo-mode) to control which components are downloaded:

| Mode | Still image | MOV companion |
|------|-------------|---------------|
| `both` (default) | Yes | Yes |
| `image-only` | Yes | No |
| `video-only` | No | Yes |
| `skip` | No | No |

This does not affect standalone videos - use [`--skip-videos`](CLI‑skip-videos) for that.

## Related Flags

- [`--live-photo-size`](CLI‑live-photo-size)
- [`--live-photo-mov-filename-policy`](CLI‑live-photo-mov-filename-policy)
- [`--live-photo-mode`](CLI‑live-photo-mode)
