# Migration from Python icloudpd

The full migration guide lives in the main repo:

[docs/migration-from-icloudpd.md](https://github.com/rhoopr/kei/blob/main/docs/migration-from-icloudpd.md)

It covers:

- Importing existing files with `import-existing` so kei doesn't re-download the library.
- Mapping Python path options to v0.20 TOML.
- Matching Python filename, size, Live Photo, and RAW behavior.
- Docker migration from icloudpd-style wrappers.

For v0.20 flag and env cleanup, see [v0.20 Migration](v0.20-Migration).
