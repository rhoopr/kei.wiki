# `verify`

Check that downloaded files still exist on disk and optionally verify their content.

## Usage

```sh
kei verify
kei verify --checksums
```

## Flags

| Flag | Description |
|------|-------------|
| `--checksums` | Compute and compare SHA-256 hashes for each file. Catches silent corruption but takes longer on large libraries. |

## How it works

Without `--checksums`, verify reads the state database and checks that each file marked as `downloaded` exists at its `local_path`. Missing files are reported.

With `--checksums`, it also computes the SHA-256 of each file and compares it against the hash stored at download time. This catches files that exist but have been modified or corrupted since download.

## Evidence limits

Provider MMCS identity is not a local SHA-256. Recorded local hashes describe
post-metadata bytes; historical download hashes do not establish original-source
provenance. Adoption does not create verified source evidence. Integrity checks
do not prove iCloud completeness or restore damaged containers. See
[Backup maintenance](Backup-Maintenance) and [Metadata output](Metadata-Output).

## Related

- [State Tracking](State-Tracking)
- [Content Validation](Content-Validation)
