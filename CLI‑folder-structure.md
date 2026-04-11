# `--folder-structure`

Template for organizing downloaded photos into subdirectories.

## Usage

```sh
# Year/month/day (default)
kei sync -u my@email.address -d /photos --folder-structure "%Y/%m/%d"

# By album and month
kei sync --album "Favorites" --folder-structure "{album}/%Y/%m"

# Year only
kei sync -u my@email.address -d /photos --folder-structure "%Y"

# Flat (no subdirectories)
kei sync -u my@email.address -d /photos --folder-structure "none"
```

## Details

- **Default**: `%Y/%m/%d`
- **Type**: String (strftime format + `{album}` token)
- **Env**: `KEI_FOLDER_STRUCTURE`
- **TOML**: `[download] folder_structure`

Uses the asset's creation date and album name to determine the subdirectory. All standard strftime specifiers are supported (e.g., `%Y`, `%m`, `%d`, `%B`, `%A`, `%j`).

The `{album}` token expands to the album name for each asset. Album names are sanitized for filesystem safety.

The Python `{:%Y}` syntax is also supported for compatibility.

Setting the value to `none` places all photos directly in the download directory.

## See Also

- [`--directory`](CLI‑directory)
- [Folder Structure](Folder-Structure)
