# `verify`

Check that downloaded files still exist on disk and optionally verify their content.

Use the same account, realm and configuration as your worker. Opening owned state with a newer binary can migrate it, even for local inspection or an import preview. Read [Upgrade](Upgrade) and take the matched cold backup first; older unowned databases need [account-state adoption](Migrate-State).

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

With `--checksums`, it computes SHA-256 where a local checksum baseline exists and compares it with that stored value. Rows without a baseline skip the hash comparison even though the current summary counts them as verified. A clean result therefore does not establish that every file was hashed, that the selected scope covers iCloud, or that damaged files can be restored.

## Evidence limits

Provider MMCS identity is not a local SHA-256. Recorded local hashes describe
post-metadata bytes; historical download hashes do not establish original-source
provenance. Adoption does not create verified source evidence. Integrity checks
do not prove iCloud completeness or restore damaged containers. See
[Backup maintenance](Backup-Maintenance) and [Metadata output](Metadata-Output).

## Related

- [State Tracking](State-Tracking)
- [Content Validation](Content-Validation)
