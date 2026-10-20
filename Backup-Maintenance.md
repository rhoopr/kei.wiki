# Backup maintenance

Preserve an independent matched backup before repairs. [Upgrade](Upgrade) covers backup and rollback before a newer binary opens state.

| Goal | Start with | Operation boundary |
|---|---|---|
| Understand incomplete work | [Incomplete backups](Incomplete-Backups), then [Status](Status) | Recorded progress is not cloud completeness |
| Check local files | [Verify](Verify) | Existence or available stored-hash checks; no restoration |
| Preview missing/truncated rows | [Reconcile](Reconcile) | No repair-row changes in dry-run; opening state can migrate it |
| Queue missing/truncated files or authorize replacement | [Stable maintenance procedure](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/docs/backup-maintenance.md#repair-a-truncated-file) | Explicit reconcile writes state; `sync --repair-truncated` separately authorizes guarded replacement |
| Refresh metadata or change layout | [Stable maintenance procedure](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/docs/backup-maintenance.md) | Outputs follow opt-in settings; old layout copies remain |
| Prepare a bug report | [Support](Support) | Offline local export; no automatic upload |

The repository owns the complete [maintenance procedure](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/docs/backup-maintenance.md). Its pinned text has two outdated details: v0.25.3 uses schema 35, and the opt-in periodic full reconcile only warns. A separate bounded automatic drift probe can mark rows failed; explicit `kei reconcile` also writes state. See [Watch Mode](Watch-Mode#periodic-reconcile).

Preview and local-only commands can still authenticate, create runtime files, or migrate owned state depending on the command. Preserve the backup before inspection with a newer binary. Never delete state, conflicting files, `.kei-history` or temporary siblings to clear a warning.

[Existing media import](Import-Existing), [legacy database adoption](Migrate-State), and [development-only local-file acceptance](Development) have different evidence and eligibility requirements.

See also [Sync](Sync), [State Tracking](State-Tracking), and [EXIF handling](Exif).
