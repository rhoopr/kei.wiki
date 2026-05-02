# `--unfiled`

Toggle the **unfiled pass** — a library-wide enumeration that captures photos not in any user album. New in v0.13.

## Usage

```sh
# default: unfiled pass runs
kei sync -u my@email.address -d /photos

# explicit on
kei sync -u my@email.address -d /photos --unfiled
kei sync -u my@email.address -d /photos --unfiled true

# off (only album / smart-folder passes run)
kei sync -u my@email.address -d /photos --unfiled false
```

## Details

- **Default**: `true`
- **Type**: Boolean (`true` / `false`)
- **Env**: `KEI_UNFILED`
- **TOML**: `[filters].unfiled`

The unfiled pass is a library-wide enumeration that grabs every asset, then writes only those that the album / smart-folder passes haven't already routed. It's how kei picks up:

- photos that aren't in any user-created album (the "unfiled" set the flag is named after)
- photos in shared libraries that aren't browsable through smart folders
- anything dropped into the library since the last sync

Unfiled photos use [`--folder-structure`](CLI‑folder-structure) (default `%Y/%m/%d`).

### When to set `--unfiled false`

- You've built an explicit `--album` list and don't want anything outside it.
- You only want smart-folder passes (e.g. `--smart-folder Favorites --unfiled false`).
- You're curating: every photo you care about is in an album, and unfiled photos are noise.

If you set `--unfiled false`, no library-wide pass runs. Photos that aren't in your selected albums or smart folders are not synced.

### v0.12 behavior

In v0.12 there was no `--unfiled` flag. The behavior was:

- `--folder-structure` containing `{album}` and no `-a` flag → implicit `-a all` *and* an extra library-wide pass for unfiled photos. The `{album}` token collapsed to empty for those.
- `--folder-structure` without `{album}` → no separate unfiled pass; the single library-wide enumeration already covered everything.

v0.13 splits these concerns: `--album` controls whether album passes run; `--unfiled` controls whether the library-wide pass runs; `--folder-structure` covers only the unfiled tree.

## See Also

- [`--album`](CLI‑album)
- [`--smart-folder`](CLI‑smart-folder)
- [`--folder-structure`](CLI‑folder-structure)
