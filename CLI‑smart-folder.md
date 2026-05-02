# `--smart-folder`

Select Apple smart folders to sync (Favorites, Hidden, Recently Deleted, Screenshots, Videos, etc.). Smart folders are not user albums — they're Apple-defined views over your library. New in v0.13.

## Usage

```sh
# default: no smart-folder passes
kei sync -u my@email.address -d /photos

# specific smart folders (repeatable)
kei sync -u my@email.address -d /photos --smart-folder "Favorites"
kei sync -u my@email.address -d /photos --smart-folder "Favorites" --smart-folder "Screenshots"

# every smart folder except Hidden + Recently Deleted (matches iOS Photos UX)
kei sync -u my@email.address -d /photos --smart-folder all

# every smart folder including Hidden + Recently Deleted
kei sync -u my@email.address -d /photos --smart-folder all-with-sensitive

# all-but-one
kei sync -u my@email.address -d /photos --smart-folder all --smart-folder '!Screenshots'
```

## Details

- **Default**: `none`
- **Type**: String (repeatable)
- **Env**: `KEI_SMART_FOLDER`
- **TOML**: `[filters].smart_folders` (array)

### Sentinels

- `all` — every Apple smart folder *except* Hidden and Recently Deleted, matching the iOS Photos UI (which hides those by default).
- `all-with-sensitive` — every smart folder including Hidden and Recently Deleted.
- `none` — no smart-folder passes (the default, so existing setups don't gain extra passes on upgrade).

### Named smart folders

Pass the literal Apple name. Common values: `Favorites`, `Hidden`, `Recently Deleted`, `Screenshots`, `Videos`, `Bursts`, `Live Photos`, `Animated`, `Selfies`, `Panoramas`, `Portrait`, `Time-lapse`, `Slo-mo`. Names match exactly (case-sensitive).

A `--smart-folder NAME` value that doesn't match any Apple smart folder bails at startup with the available list.

### Inline exclusions

`!`-prefixed values exclude from the active set. `--smart-folder '!Hidden'` operates against the category default (`none` for smart folders), which produces an empty active set; pass an explicit sentinel first: `--smart-folder all '!Screenshots'`.

## Folder structure

Smart-folder passes use [`--folder-structure-smart-folders`](CLI‑folder-structure-smart-folders), which defaults to `{smart-folder}` (one flat folder per smart folder). To add a date hierarchy:

```sh
kei sync --smart-folder all --folder-structure-smart-folders '{smart-folder}/%Y/%m/%d'
```

The `{smart-folder}` token expands to the smart folder's display name; the path is sanitized for filesystem safety.

## TOML config

```toml
[filters]
smart_folders = ["Favorites", "Screenshots"]
# or
smart_folders = ["all", "!Screenshots"]
```

## See Also

- [`--album`](CLI‑album)
- [`--unfiled`](CLI‑unfiled)
- [`--folder-structure-smart-folders`](CLI‑folder-structure-smart-folders)
- [`kei list albums`](List)
