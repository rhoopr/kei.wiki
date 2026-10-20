# `--dry-run`

Preview sync downloads without publishing media or advancing sync tokens. Authentication and runtime initialization still have disk effects.

## Usage

```sh
kei sync --dry-run
kei sync --config /path/to/config.toml --dry-run
```

Put durable settings such as username, download directory, albums, and media filters in TOML. `--dry-run` is only the one-run safety switch.

## Details

- Default: `false`
- Type: boolean flag
- Available on `sync`, `service run`, `import-existing`, `reconcile`, and `install`

For `sync`, kei still authenticates and enumerates assets. It skips the normal state database and media publication, but startup can create the destination and a writability probe, session/auth files and support evidence. Import/reconcile previews skip adoption/repair-row changes but open owned state through the migration-capable opener. Do not treat preview as an immutable-state or no-filesystem-write guarantee; back up before using a newer binary.

Useful for:

- Estimating how many files a config will select.
- Checking `[filters]` and recency settings.
- Checking folder templates before committing to a layout.

`kei install --dry-run` is different: it renders the service artifact and reports what would happen without writing unit, plist, or SCM entries.

## Related

- [Configuration](Configuration)
- [Folder Structure](Folder-Structure)
- [Content Filtering](Content-Filtering)
