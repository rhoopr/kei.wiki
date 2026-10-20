# Upgrade and compatibility

For stable v0.25.3, follow the [release upgrade and rollback procedure](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/docs/v0.25.3-upgrade.md) before replacing a working binary or container or running state commands.

| Installed version | Route to v0.25.3 |
|---|---|
| v0.24.x or older | [Account-state adoption](Migrate-State), with independent ownership confirmation and fresh authentication |
| v0.25.0 | Follow the release procedure; opening owned state can migrate schema 34 to 35 |
| v0.25.1 or v0.25.2 | Follow the release procedure even though schema remains 35; the same schema does not establish downgrade compatibility |

Stop every worker and other writer, then take and verify a private matched cold backup of configuration/state, SQLite companions and media/sidecars. Keep the old binary or immutable image. A binary-only downgrade or database-only restore can mismatch state and media. Do not lower schema versions, discard recovery journals or reset state to force a rollback.

The canonical release guide covers the exact steps and remaining limits. Release archives, Docker tags and Homebrew can differ from main. Check `kei --version` and record the image digest or build revision when applicable. [Development features](Development) are separate.

See also [Sync](Sync), [State Tracking](State-Tracking), [Backup maintenance](Backup-Maintenance), and [EXIF handling](Exif).
