# `--library`

Select which iCloud library zones to sync. v0.13 makes `--library` repeatable, adds `primary` / `shared` / `all` / `none` sentinels, and accepts inline `!name` exclusions.

## Usage

```sh
# default: primary library only
kei sync -u my@email.address -d /photos

# shared library by name
kei sync -u my@email.address -d /photos --library "SharedSync-ABCD1234-5678-90EF"

# every library (primary + every shared zone)
kei sync -u my@email.address -d /photos --library all

# every shared zone, primary excluded
kei sync -u my@email.address -d /photos --library shared

# mixed shape: primary plus one named shared zone
kei sync -u my@email.address -d /photos --library primary --library SharedSync-AB12CD34

# every library except one
kei sync -u my@email.address -d /photos --library all --library '!SharedSync-Photos'
```

## Details

- **Default**: `primary`
- **Type**: String (repeatable)
- **Env**: `KEI_LIBRARY`
- **TOML**: `[filters].libraries` (array)

### Sentinels

- `primary` — your personal library (`PrimarySync`).
- `shared` — every shared library zone (any `SharedSync-*` zone you have access to). Excludes primary.
- `all` — primary plus every shared zone.
- `none` — disable library passes (rarely useful; provided for symmetry with [`--album`](CLI‑album) / [`--smart-folder`](CLI‑smart-folder)).

### Named zones

Pass the literal zone name shown by [`kei list libraries`](List), or the truncated 8-char form (`SharedSync-A1B2C3D4`). The truncated form is what kei renders for the `{library}` token in folder paths, so a path segment can be copied directly back into `--library`.

### Inline exclusions

`--library all '!SharedSync-Photos'` syncs every library except that one. `!`-prefixed values operate against whatever set the other selectors produced.

### Validation

- Duplicate values bail at parse time.
- A name that doesn't match any live zone bails at startup with the available zone list (this includes typos in `!`-prefixed names).
- Two selected libraries whose UUIDs collapse to the same truncated 8-char form bail at startup, naming both full UUIDs and the colliding short form. Add `{library}` to your folder template using the full UUID, or rename one of the zones in iCloud.

## Multi-library paths

When more than one library is in scope and no active folder template carries `{library}`, kei prints a startup warning that paths share a namespace and the state DB will dedup cross-library matches by ID. To keep libraries separate on disk, add `{library}` as the first segment in the relevant template:

```sh
kei sync --library all --folder-structure "{library}/%Y/%m/%d"
kei sync --library all --folder-structure-albums "{library}/{album}"
```

The token is allowed in any template ([`--folder-structure`](CLI‑folder-structure), [`--folder-structure-albums`](CLI‑folder-structure-albums), [`--folder-structure-smart-folders`](CLI‑folder-structure-smart-folders)) but must be the first path segment and may appear at most once per template.

The state DB schema (v9) keys `assets`, `asset_albums`, and `asset_people` on `(library, ...)`, so per-library album / person memberships stay distinct on upgrade. Existing rows backfill to `library = "PrimarySync"` on the first sync after upgrade.

## TOML config

```toml
[filters]
libraries = ["primary", "SharedSync-AB12CD34"]
# or
libraries = ["all", "!SharedSync-Photos"]
```

## Migrating from v0.12

- `[filters].library = "name"` (single string) → `[filters].libraries = ["name"]` (array). Old key still works and logs a deprecation warning. Removed in v0.20.

## See Also

- [`kei list libraries`](List)
- [`--album`](CLI‑album)
- [`--folder-structure`](CLI‑folder-structure)
