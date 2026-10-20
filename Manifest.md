# `manifest`

Export the local state catalog without contacting iCloud. The command reads the state database only. It does not download files, rewrite files, or advance sync tokens.

Use it for local inventory, backup checks, support, or external scripts:

```sh
kei manifest --format json
kei manifest --format csv
```

The command still needs to know which account's state DB to read. Set `ICLOUD_USERNAME` or `[auth].username` in your config. It does not need a password or a valid iCloud session.

Keep manifest output private: it includes paths, provider identifiers, hashes and album names. Use [Support](Support) for a reviewed offline diagnostic export. Stable manifest uses a read-only account-owned database opener; it refuses older schemas rather than migrating them. Older unowned databases need [account adoption](Migrate-State).

## JSON

JSON output is a pretty-printed array. Each item is one asset version known to the local state DB. Fields include library, asset ID, version, filename, local path, checksums, size, timestamps, media type, status, and albums. Fields may be `null` when kei does not have that value.

The schema may grow in later releases, so consumers should ignore fields they do not recognize.

## CSV

CSV output has the same information with one row per asset version. The `albums` cell is a JSON array string so album names with commas stay unambiguous.

Columns:

```text
library,asset_id,version,filename,local_path,checksum,local_checksum,download_checksum,size_bytes,created_at,added_at,downloaded_at,last_seen_at,media_type,status,albums
```

Managed [edited-primary layouts](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/docs/edited-primary.md) can add `preserved_files` provenance to JSON and a conditional JSON-valued CSV column. Ordinary suffix archives retain the sixteen-column shape above. A superseded rendition can have no current `local_path`; preserved receipts identify retained history. See [the complete manifest reference](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/docs/manifest.md).

## Related

- [State Tracking](State-Tracking)
- [Status](Status)
