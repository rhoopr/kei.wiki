# `--exclude-album` (deprecated)

> [!WARNING]
> Deprecated in v0.13, removed in v0.20. Use [`--album '!NAME'`](CLI‑album) instead. The old form still works and logs a deprecation warning until removal.

## Migration

```sh
# v0.12 (deprecated)
kei sync --exclude-album "Screenshots"
kei sync --exclude-album "Screenshots" --exclude-album "Bursts"

# v0.13 (preferred)
kei sync --album '!Screenshots'
kei sync --album '!Screenshots' --album '!Bursts'
```

The v0.13 inline-exclusion grammar applies to `--album`, [`--smart-folder`](CLI‑smart-folder), and [`--library`](CLI‑library) uniformly. Bare `!NAME` operates against the category default (`all` for albums), so `--album '!Family'` means "every album except Family". Quote the value so the shell doesn't interpret `!`.

The comma-separated env form (`KEI_EXCLUDE_ALBUM=A,B`) expands to one entry per name in v0.13: pass `--album '!A' --album '!B'`, or use the TOML array form below.

## TOML migration

```toml
# v0.12 (deprecated)
[filters]
exclude_albums = ["Screenshots", "Bursts"]

# v0.13 (preferred)
[filters]
albums = ["!Screenshots", "!Bursts"]
```

Mixing inclusions and exclusions in one array is fine: `albums = ["Vacation", "!Drafts"]`.

## See Also

- [`--album`](CLI‑album)
- [`docs/v0.13-migration.md`](https://github.com/rhoopr/kei/blob/main/docs/v0.13-migration.md)
- [Content Filtering](Content-Filtering)
