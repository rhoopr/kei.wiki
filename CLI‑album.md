# `--album` / `-a`

Select user albums to sync. v0.13 makes `--album` repeatable, adds the `all` / `none` sentinels, and accepts inline `!name` exclusions.

## Usage

```sh
# default: every user album
kei sync -u my@email.address -d /photos

# specific albums (repeatable)
kei sync -u my@email.address -d /photos -a "Vacation 2024" -a "Favorites"

# every album except one
kei sync -u my@email.address -d /photos -a "!Drafts"

# explicit "all", with one exclusion
kei sync -u my@email.address -d /photos -a all -a "!Drafts"

# turn off album passes entirely
kei sync -u my@email.address -d /photos -a none
```

## Details

- **Default**: `all` (every user-created album in scope)
- **Type**: String (repeatable)
- **Short**: `-a`
- **Env**: `KEI_ALBUM`
- **TOML**: `[filters].albums` (array)

### Sentinels

- `all` — every user-created album. Apple smart folders (Favorites, Screenshots, Videos, Hidden, Recently Deleted, etc.) are not albums and are not included; use [`--smart-folder`](CLI‑smart-folder) for those.
- `none` — disable album passes entirely. Useful when you only want `--smart-folder` and/or `--unfiled` passes.

### Inline exclusions

Prefix any name with `!` to exclude it from the active set. `--album '!Family'` means "every album except Family" (operates against the default `all`). `--album all '!Drafts'` is the explicit form. Quote the value so the shell doesn't interpret `!`.

### Validation

- Duplicate values bail at parse time (`--album Foo --album Foo`).
- A name that doesn't match any user album bails at startup with the available album list, including `!`-prefixed names.
- A name that is actually a smart folder (e.g. `Favorites`) bails with a hint pointing at [`--smart-folder`](CLI‑smart-folder).
- `all` cannot be combined with bare album names. Use `--album all --album '!Drafts'` for all-with-exclusions, or pass only the album names you want.

Use [`kei list albums`](List) to see available album names.

## Multi-library

When more than one library is in scope (see [`--library`](CLI‑library)), `--album Family` resolves to an album named "Family" in *every* selected library. To get distinct paths per library, add `{library}` to your folder-structure template; otherwise album paths commingle and the state DB dedups by asset ID. kei warns at startup when this happens.

## Migrating from v0.12

- `--exclude-album NAME` → `--album '!NAME'`. The comma-separated form (`--exclude-album A,B`) expands to one flag per name (`--album '!A' --album '!B'`); v0.13 `--album` does not split on commas.
- TOML `[filters].album` (singular string) → `[filters].albums` (array).
- TOML `[filters].exclude_albums` → merge into `[filters].albums` as `"!name"` entries.

Old shapes still work and log a deprecation warning. Removed in v0.20.

## See Also

- [`--smart-folder`](CLI‑smart-folder)
- [`--library`](CLI‑library)
- [`--unfiled`](CLI‑unfiled)
- [`--folder-structure-albums`](CLI‑folder-structure-albums)
- [`kei list albums`](List)
