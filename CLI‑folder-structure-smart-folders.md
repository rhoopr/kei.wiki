# `--folder-structure-smart-folders`

Template that drives **smart-folder passes** in v0.13. New in v0.13.

## Usage

```sh
# default: flat folder per smart folder
kei sync --smart-folder Favorites --smart-folder Screenshots
# → photos land at /photos/Favorites/, /photos/Screenshots/

# smart-folder + date hierarchy
kei sync --smart-folder all --folder-structure-smart-folders '{smart-folder}/%Y/%m/%d'

# multi-library separation
kei sync --library all --smart-folder all --folder-structure-smart-folders '{library}/{smart-folder}'
```

## Details

- **Default**: `{smart-folder}` (flat per-smart-folder folders)
- **Type**: String (strftime + `{smart-folder}` and `{library}` tokens)
- **Env**: `KEI_FOLDER_STRUCTURE_SMART_FOLDERS`
- **TOML**: `[download].folder_structure_smart_folders`

This template covers every photo synced via [`--smart-folder`](CLI‑smart-folder).

### Tokens

- `{smart-folder}` — the smart folder's display name (e.g. `Favorites`, `Screenshots`), sanitized for filesystem safety.
- `{library}` — the library zone name. Same rules as on [`--folder-structure-albums`](CLI‑folder-structure-albums).

Standard strftime specifiers (`%Y`, `%m`, `%d`, `%B`, `%A`, `%j`, etc.) and the Python `{:%Y}` syntax are supported.

### Placement rules

- `{library}` (when present) must be the first path segment, and may appear at most once.
- `{smart-folder}` must come before any strftime specifiers, and may appear at most once.

## Notes

- Smart folders default to **off** (`--smart-folder none`), so this template only matters once you opt in with `--smart-folder`.
- `Hidden` and `Recently Deleted` are excluded from `--smart-folder all` by default. Use `--smart-folder all-with-sensitive` to include them.
- A photo can appear in multiple smart folders (e.g. a Favorited screenshot is in both `Favorites` and `Screenshots`); kei copies it into each smart folder's path.

## See Also

- [`--folder-structure`](CLI‑folder-structure)
- [`--folder-structure-albums`](CLI‑folder-structure-albums)
- [`--smart-folder`](CLI‑smart-folder)
- [`--library`](CLI‑library)
- [Folder Structure](Folder-Structure)
