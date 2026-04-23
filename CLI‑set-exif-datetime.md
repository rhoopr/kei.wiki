# `--set-exif-datetime`

Write the DateTimeOriginal EXIF tag to downloaded photos if it is missing.

## Usage

```sh
kei sync -u my@email.address -d /photos --set-exif-datetime
```

## Details

- **Default**: `false`
- **Type**: Boolean flag
- **Env**: `KEI_SET_EXIF_DATETIME`
- **TOML**: `[download] set_exif_datetime`

When enabled, after downloading a JPEG file, kei checks whether the `DateTimeOriginal` EXIF tag (tag 36867) is present. If missing, it writes the asset's iCloud creation date into all three standard EXIF date tags: `DateTime` (306), `DateTimeOriginal` (36867), and `DateTimeDigitized` (36868).

This is useful for photos that were uploaded without EXIF data (screenshots, downloaded images, etc.) where you want the file's metadata to reflect when it was added to your library.

## See Also

- [EXIF Handling](Exif)
