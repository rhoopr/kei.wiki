# `--file-match-policy`

Controls how files are matched and deduplicated when multiple iCloud assets share the same filename.

## Usage

```sh
icloudpd-rs -u my@email.address -d /photos --file-match-policy name-size-dedup-with-suffix
```

## Details

- **Default**: `name-size-dedup-with-suffix`
- **Type**: Enum
- **Values**: `name-size-dedup-with-suffix`, `name-id7`

## Policies

### `name-size-dedup-with-suffix` (default)

When a file already exists on disk with the same name but a different size, the new file is saved with a size suffix to preserve both versions.

| On-disk file | iCloud asset | Result |
|--------------|--------------|--------|
| `photo.jpg` (5000 bytes) | `photo.jpg` (5000 bytes) | Skip (same size, likely same file) |
| `photo.jpg` (5000 bytes) | `photo.jpg` (12345 bytes) | Download as `photo-12345.jpg` |
| (none) | `photo.jpg` (12345 bytes) | Download as `photo.jpg` |

This is useful when:
- Photos were imported from multiple sources (camera, screenshots, shared albums)
- Restored backups contain duplicates with different edits
- The same filename was reused across different dates/events

### `name-id7`

Adds the iCloud asset ID to all filenames, preventing any collisions. This policy is more aggressive and changes all filenames, not just collisions.

## When Collisions Occur

File collisions can happen when:
- Multiple photos from different sources have generic names like `IMG_0001.jpg`
- Photos were edited and re-imported, creating new assets with the same name
- Shared albums contain photos that also exist in your personal library
- Burst photos or live photos have companion files with predictable names

## See Also

- [`--folder-structure`](CLI‑folder-structure)
- [Download Pipeline](Download-Pipeline)
