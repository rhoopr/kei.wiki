# Content Filtering

kei provides several ways to control which assets are downloaded. In v0.20, persistent filters live in TOML.

## Media type

```toml
[filters]
media = ["photos", "videos", "live-photos"]
```

To skip standalone videos:

```toml
[filters]
media = ["photos", "live-photos"]
```

To skip normal photos but keep videos and live photos:

```toml
[filters]
media = ["videos", "live-photos"]
```

Live photo component handling is separate:

```toml
[photos]
live_photo_mode = "both" # both, image-only, video-only, skip
```

## Date range

For one run:

```sh
kei sync --skip-created-before 2024-01-01 --skip-created-after 2024-12-31
```

For a permanent mirror scope:

```toml
[filters]
skip_created_before = "2024-01-01"
skip_created_after = "2024-12-31"
```

Both accept ISO dates or relative intervals such as `30d`.

## Libraries

```toml
[filters]
libraries = ["primary"]
```

Accepted selectors:

- `primary`
- `shared`
- `all`
- `none`
- a CloudKit zone name
- `!name` to exclude
- `=literal` to escape a value that looks like a sentinel

Use `kei list libraries` to see available libraries.

## Albums, smart folders, and unfiled

```toml
[filters]
albums = ["all", "!Drafts"]
smart_folders = ["none"]
unfiled = true
```

Defaults:

| Key | Default | Picks |
|---|---|---|
| `albums` | `["all"]` | User-created albums |
| `smart_folders` | `["none"]` | Apple smart folders |
| `unfiled` | `true` | Photos not in any user album |

Example: only Favorites, no user albums, no unfiled pass:

```toml
[filters]
albums = ["none"]
smart_folders = ["Favorites"]
unfiled = false
```

Example: every smart folder including sensitive folders:

```toml
[filters]
smart_folders = ["all-with-sensitive"]
```

Explicit albums and smart folders are collection-scoped in v0.20. If you name an album or smart folder, kei resolves that pass across every visible library so shared-library albums can pull their source assets. `[filters].libraries` still controls unfiled photos and library-wide enumeration.

## Filename patterns

```toml
[filters]
filename_exclude = ["*.AAE", "Screenshot*"]
```

Patterns are case-insensitive globs.

## Recency

For one run:

```sh
kei sync --recent 100
kei sync --recent 30d
```

For a permanent mirror scope:

```toml
[filters]
recent = 100
recent_scope = "global" # global, per-filter
```

Numeric limits use `recent_scope`:

- `global` is the default. kei takes the library-wide recent N, then album, smart-folder, unfiled, media, filename, and date filters narrow that set.
- `per-filter` takes up to N from each selected album, smart folder, or unfiled pass.

The days form maps to `skip_created_before` and does not use `recent_scope`.

## RAW policy

```toml
[photos]
raw_policy = "as-is" # as-is, prefer-raw, prefer-jpeg
```

| Policy | Effect |
|--------|--------|
| `as-is` | Keep Apple's primary/alternative ordering |
| `prefer-raw` | Prefer RAW when RAW+JPEG are available |
| `prefer-jpeg` | Prefer JPEG when RAW+JPEG are available |

## Filter order

1. Library, album, smart-folder, and unfiled selectors decide which passes run.
2. Media filters and live-photo mode filter tasks.
3. Date range filters run.
4. Filename patterns run.
5. Recency limits cap enumeration.
6. Existing files and state DB rows skip already-downloaded work.
