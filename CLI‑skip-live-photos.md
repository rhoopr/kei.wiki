# `--skip-live-photos`

> **Deprecated** - Use [`--live-photo-mode skip`](CLI‑live-photo-mode) instead.

Don't download live photo MOV companion files. This flag is hidden from `--help` but still accepted. It maps to `--live-photo-mode skip`.

When a photo is a live photo, iCloud stores both a still image and a short MOV video. By default, both are downloaded. This flag skips the MOV companion - the still image is still downloaded.

## See Also

- [`--live-photo-mode`](CLI‑live-photo-mode)
- [Live Photos](Live-Photos)
