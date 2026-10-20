# Get help

Describe the expected result, observed symptoms and when they happened. Include the installed version and build/image identity when available. Stable v0.25.3 has offline support export; older versions or partial evidence are still useful.

Use the same configuration and data directory as your worker. Choose a new output filename:

```sh
kei support-export --config /path/to/config.toml --output kei-support.json
```

The command reads saved evidence offline. It does not log in, run a sync, scan media, calculate media checksums, repair state or migrate a database. It writes only the requested new output file and uploads nothing automatically. It can report partial or unavailable sections. No new sync is required to collect saved evidence.

For Docker, use the existing container with the numeric owner of `/config`:

```sh
docker exec --user UID:GID kei kei support-export --config /config/config.toml --output /config/kei-support.json
```

Replace `UID:GID` with the configured PUID/PGID, or `0:0` for the default root setup. Prepare a writable output directory yourself; collection does not repair permissions. The repository's [complete support export guide](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/docs/support-export.md) explains the allowlist, older-wrapper boundaries and unavailable evidence.

Review the JSON locally before choosing whether to attach it to a [bug report](https://github.com/rhoopr/kei/issues). Do not attach the database, authentication directory, configuration, raw cycle report, manifest or unreviewed logs. Those can contain private paths, identifiers, account details or metadata even when passwords are absent.

[Doctor](Doctor) defaults to local checks; `--live` intentionally contacts iCloud. [Development-only diagnostics](Development) are separate from this stable offline route.
