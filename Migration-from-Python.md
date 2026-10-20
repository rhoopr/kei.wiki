# Migration from Python icloudpd

> Guide links labeled "Draft" point to unmerged [PR #1018](https://github.com/rhoopr/kei/pull/1018), pinned to its documentation revision. Their procedures target released v0.25.3 behavior; they are not released documentation. Other release links remain pinned to v0.25.3.

The full migration guide lives in the main repo:

[Draft: docs/migration-from-icloudpd.md](https://github.com/rhoopr/kei/blob/17954394a826c33604b34c78147778ab4657c5c4/docs/migration-from-icloudpd.md)

The draft separates the current v0.25.3 route from retained historical v0.20 mappings and path-copy examples. Use [Upgrade](Upgrade) for current account/state compatibility and [Import Existing](Import-Existing) for preview/operation effects. Do not choose an old image tag or copy old auth files merely because they appear in historical sections.

It covers:

- Importing existing files with `import-existing` so kei doesn't re-download the library.
- Mapping Python path options to v0.20 TOML.
- Matching Python filename, size, Live Photo, and RAW behavior.
- Docker migration from icloudpd-style wrappers.

For v0.20 flag and env cleanup, see [v0.20 Migration](v0.20-Migration).
