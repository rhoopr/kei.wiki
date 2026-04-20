# `--album` / `-a`

Download photos from specific album(s) instead of the entire library.

## Usage

```sh
kei sync -u my@email.address -d /photos -a "Vacation 2024"
kei sync -u my@email.address -d /photos -a "Vacation" -a "Favorites"
kei sync -u my@email.address -d /photos -a all
```

## Details

- **Default**: All photos (no album filter)
- **Type**: String (repeatable)
- **Short**: `-a`
- **Env**: `KEI_ALBUM`
- **TOML**: `filters.albums`

When specified, only photos from the named album(s) are downloaded. Use `-a` multiple times to select multiple albums. Album names are matched exactly (case-sensitive).

Use [`kei list albums`](List) to see available album names.

### `-a all`

`-a all` syncs every user-created album in one run. Case-insensitive. Works as a CLI flag, `KEI_ALBUM=all`, or `filters.albums = ["all"]` in TOML.

Apple's smart folders (Favorites, Screenshots, Videos, Hidden, Recently Deleted, Time-lapse, Slo-mo, Bursts, Panoramas, Portrait, Live Photos, Animated, Selfies) are skipped. To include one, name it explicitly: `-a Favorites`.

Combining `-a all` with specific album names is rejected at startup.

If `--folder-structure` contains `{album}` and you don't pass `-a`, kei implicitly runs `-a all`. See [`--folder-structure`](CLI‑folder-structure) for the interaction with the `{album}` token.

## See Also

- [`kei list albums`](List)
- [`--exclude-album`](CLI‑exclude-album)
- [`--recent`](CLI‑recent)
