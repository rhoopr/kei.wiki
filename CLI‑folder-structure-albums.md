# `--folder-structure-albums`

Template that drives **album passes** in v0.13. New in v0.13. The base [`--folder-structure`](CLI‑folder-structure) now drives only the unfiled pass.

## Usage

```sh
# default: flat folder per album
kei sync -u my@email.address -d /photos
# → photos land at /photos/Favorites/, /photos/Vacation 2024/, ...

# album + date hierarchy
kei sync --folder-structure-albums '{album}/%Y/%m/%d'

# multi-library separation
kei sync --library all --folder-structure-albums '{library}/{album}'

# everything in one folder per album, regardless of date
kei sync --folder-structure-albums '{album}'
```

## Details

- **Default**: `{album}` (flat per-album folders)
- **Type**: String (strftime + `{album}` and `{library}` tokens)
- **Env**: `KEI_FOLDER_STRUCTURE_ALBUMS`
- **TOML**: `[download].folder_structure_albums`

This template covers every photo synced via [`--album`](CLI‑album). Photos in more than one album are copied into each album folder (the path is computed per pass, not per asset).

### Tokens

- `{album}` — the album's display name, sanitized for filesystem safety. Required for album-pass templates that want per-album folders. Must be the first path segment if `{library}` is not present, or the segment immediately after `{library}`.
- `{library}` — the library zone name (`PrimarySync` or truncated `SharedSync-A1B2C3D4`). Optional. Must be the first path segment when present. See [Multi-library paths](CLI‑library#multi-library-paths) for when this matters.

Standard strftime specifiers (`%Y`, `%m`, `%d`, `%B`, `%A`, `%j`, etc.) and the Python `{:%Y}` syntax are supported.

### Placement rules

- `{library}` (when present) must be the first path segment, and may appear at most once per template.
- `{album}` must come before any strftime specifiers, and may appear at most once.
- Examples that work: `{album}`, `{album}/%Y/%m/%d`, `{library}/{album}`, `{library}/{album}/%Y`.
- Rejected: `Photos/{album}/%Y` (token not first), `%Y/{album}/%m` (token after specifier), `{album}/%Y/{album}` (duplicate).

These rules keep paths stable when albums are renamed or libraries change scope.

## Migrating from v0.12

`--folder-structure "{album}/%Y/%m/%d"` auto-migrates to `--folder-structure-albums "{album}/%Y/%m/%d"` at startup with a one-line deprecation warning. To silence the warning, move the `{album}` portion to the new flag:

```sh
# v0.12 (deprecated, auto-migrated with warning)
kei sync --folder-structure "{album}/%Y/%m/%d"

# v0.13 (silent)
kei sync --folder-structure-albums "{album}/%Y/%m/%d"
```

If your v0.12 template was just `%Y/%m/%d` (no `{album}`), no migration is needed: that template now drives only the unfiled pass, and album passes default to `{album}` flat folders.

## See Also

- [`--folder-structure`](CLI‑folder-structure)
- [`--folder-structure-smart-folders`](CLI‑folder-structure-smart-folders)
- [`--album`](CLI‑album)
- [`--library`](CLI‑library)
- [Folder Structure](Folder-Structure)
