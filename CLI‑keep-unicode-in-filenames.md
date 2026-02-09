# `--keep-unicode-in-filenames`

Preserve Unicode characters in downloaded filenames instead of stripping them.

## Usage

```sh
icloudpd-rs -u my@email.address -d /photos --keep-unicode-in-filenames
```

## Details

- **Default**: `false`
- **Type**: Boolean flag

By default, icloudpd-rs strips non-ASCII Unicode characters from filenames during sanitization. This prevents issues on filesystems that don't handle Unicode well (e.g., FAT32, some NAS devices).

With `--keep-unicode-in-filenames`, the original Unicode characters are preserved. Use this if your filesystem and tooling handle Unicode correctly and you want to keep original filenames intact (e.g., photos with CJK characters or emoji in their names).

## See Also

- [Folder Structure](Folder-Structure)
