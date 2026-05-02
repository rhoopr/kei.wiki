# `--folder-structure`

Template that drives the **unfiled pass only** in v0.13. Album passes use [`--folder-structure-albums`](CLI‑folder-structure-albums); smart-folder passes use [`--folder-structure-smart-folders`](CLI‑folder-structure-smart-folders).

## Usage

```sh
# year/month/day (default for unfiled pass)
kei sync -u my@email.address -d /photos --folder-structure "%Y/%m/%d"

# year only
kei sync -u my@email.address -d /photos --folder-structure "%Y"

# flat (everything in the download dir)
kei sync -u my@email.address -d /photos --folder-structure "none"

# multi-library: prefix every unfiled path with the library name
kei sync --library all --folder-structure "{library}/%Y/%m/%d"
```

## Details

- **Default**: `%Y/%m/%d`
- **Type**: String (strftime format + `{library}` token)
- **Env**: `KEI_FOLDER_STRUCTURE`
- **TOML**: `[download].folder_structure`

In v0.13 this template is consumed only by the [unfiled pass](CLI‑unfiled). Photos that belong to a user album go through `--folder-structure-albums`; smart-folder pass photos go through `--folder-structure-smart-folders`. Each template has its own default ([flat by category](CLI‑folder-structure-albums)).

All standard strftime specifiers are supported (`%Y`, `%m`, `%d`, `%B`, `%A`, `%j`, etc.). The Python `{:%Y}` syntax is also accepted for compatibility.

`none` places unfiled photos directly in the download directory with no date hierarchy.

### `{library}` token

Renders as `PrimarySync` or a truncated raw zone name (`SharedSync-A1B2C3D4`) so multi-library syncs can keep paths separate. The token must be the first path segment and may appear at most once per template. The truncated form round-trips back through [`--library`](CLI‑library), so a path segment is a valid `--library` value.

When more than one library is in scope and **no active template** carries `{library}`, kei warns at startup that paths share a namespace and the state DB will dedup cross-library matches by ID. The check is per-pass-active: only templates whose pass actually runs are required to carry the token. Add `{library}` to whichever templates your selectors activate.

## Migrating from v0.12

In v0.12, `--folder-structure` covered every download — including album passes via the `{album}` token. v0.13 splits this:

- `{album}` in `--folder-structure` is **deprecated**. kei auto-migrates at startup: `{album}/%Y/%m/%d` lifts into `--folder-structure-albums "{album}/%Y/%m/%d"` and `--folder-structure` strips the `{album}` prefix. A one-line warning prints with the equivalent new-flag pair so the suggestion is paste-ready. Removed in v0.20.
- The auto-promotion of `{album}` in template to implicit `--album all` is also deprecated and now redundant — `--album` defaults to `all` in v0.13.

If your v0.12 template had no `{album}` (e.g. `%Y/%m/%d`), no migration is needed: that template now drives the unfiled pass with the same default.

### Recommended explicit migration

```sh
# v0.12
kei sync --folder-structure "{album}/%Y/%m/%d"

# v0.13 (silences the deprecation warning)
kei sync --folder-structure-albums "{album}/%Y/%m/%d"
```

Keep `--folder-structure` set if you want a date hierarchy under the unfiled pass; leave it at the default if `%Y/%m/%d` is fine.

## See Also

- [`--folder-structure-albums`](CLI‑folder-structure-albums)
- [`--folder-structure-smart-folders`](CLI‑folder-structure-smart-folders)
- [`--unfiled`](CLI‑unfiled)
- [`--library`](CLI‑library)
- [Folder Structure](Folder-Structure)
- [`docs/v0.13-migration.md`](https://github.com/rhoopr/kei/blob/main/docs/v0.13-migration.md)
