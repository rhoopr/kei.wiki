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

### Smart `{album}` expansion

When `{album}` is in the template and no `-a` is passed, kei implicitly runs [`-a all`](CLI‑album) and syncs every user-created album.

In either mode (explicit `-a all` or implicit via template), using `{album}` in the template adds a library-wide pass for photos that aren't in any user album. `{album}` collapses to empty for those, so `{album}/%Y/%m/%d` puts unfiled photos at `%Y/%m/%d/` rather than under an album folder.

Without `{album}` in the template, `-a all` skips unfiled photos entirely.

Photos in more than one album are copied into each album folder.

### `{album}` placement rules

`{album}` must be the first path segment in the template and may appear only once.

- OK: `{album}`, `{album}/%Y/%m/%d`, `{album}/%Y`
- Rejected: `Photos/{album}/%Y`, `%Y/{album}/%m`, `{album}/%Y/{album}`

The restriction keeps unfiled-photo paths stable. Without it, collapsing `{album}` to empty would shift path segments around and the unfiled tree would no longer match the album tree.

## See Also

- [`--download-dir`](CLI‑download-dir)
- [Folder Structure](Folder-Structure)
