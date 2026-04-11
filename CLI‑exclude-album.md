# `--exclude-album`

Exclude specific albums from sync.

## Usage

```sh
# Exclude one album
kei sync --exclude-album "Screenshots"

# Exclude multiple albums
kei sync --exclude-album "Screenshots" --exclude-album "Bursts"
```

## Details

- **Default**: none
- **Type**: Multi-value string
- **Env**: `KEI_EXCLUDE_ALBUM` (comma-separated)
- **TOML**: `[filters] exclude_albums`

Albums matching these names are skipped during album resolution. This is applied before downloads begin, so excluded albums are never enumerated.

Useful when syncing the full library but wanting to skip certain albums. Combine with [`--album`](CLI‑album) to include specific albums while excluding others.

## TOML Example

```toml
[filters]
exclude_albums = ["Screenshots", "Bursts"]
```

## See Also

- [`--album`](CLI‑album)
- [Content Filtering](Content-Filtering)
