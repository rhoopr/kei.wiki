# `--size`

Image size variant to download.

## Usage

```sh
icloudpd-rs -u my@email.address -d /photos --size medium
```

## Details

- **Default**: `original`
- **Type**: Enum
- **Values**: `original`, `medium`, `thumb`, `adjusted`, `alternative`

| Value | Description |
|-------|-------------|
| `original` | Full-resolution original |
| `medium` | Mid-resolution version |
| `thumb` | Thumbnail |
| `adjusted` | Edited version (falls back to original if unavailable) |
| `alternative` | Alternative version (e.g., RAW when JPEG is original) |

Only a single size can be specified per run.
