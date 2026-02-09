# `--library`

Select which iCloud Photos library to download from.

## Usage

```sh
# Download from the default (personal) library
icloudpd-rs -u my@email.address -d /photos

# Download from a shared library
icloudpd-rs -u my@email.address -d /photos --library "SharedSync-ABCD1234-5678-90EF"
```

## Details

- **Default**: `PrimarySync`
- **Type**: String

When omitted, downloads come from your personal photo library (`PrimarySync`). To download from a shared or other private library zone, pass the zone name shown by [`--list-libraries`](CLI‑list-libraries).

The lookup checks private libraries first, then shared libraries. If the name isn't found in either, the command exits with an error suggesting `--list-libraries`.

## Workflow

```sh
# 1. Discover available libraries
icloudpd-rs -u my@email.address --list-libraries

# 2. Download from a specific library
icloudpd-rs -u my@email.address -d /photos --library "SharedSync-ABCD1234"
```

## See Also

- [`--list-libraries`](CLI‑list-libraries)
- [`--album`](CLI‑album)
