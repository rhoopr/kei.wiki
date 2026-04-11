# `--filename-exclude`

Exclude files matching glob patterns.

## Usage

```sh
# Skip AAE sidecar files
kei sync --filename-exclude "*.AAE"

# Skip multiple patterns
kei sync --filename-exclude "*.AAE" --filename-exclude "Screenshot*"
```

## Details

- **Default**: none
- **Type**: Multi-value glob pattern
- **Env**: `KEI_FILENAME_EXCLUDE` (comma-separated)
- **TOML**: `[filters] filename_exclude`

Patterns are matched against the asset filename (not the full path). Matching is case-insensitive. Standard glob syntax is supported (`*`, `?`, `[...]`).

Patterns are compiled once at startup for performance.

## TOML Example

```toml
[filters]
filename_exclude = ["*.AAE", "Screenshot*", "IMG_E*"]
```

## See Also

- [Content Filtering](Content-Filtering)
