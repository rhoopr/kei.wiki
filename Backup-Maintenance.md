# Backup maintenance

> Guide links labeled "Draft" point to unmerged [PR #1018](https://github.com/rhoopr/kei/pull/1018), pinned to its documentation revision. Their procedures target released v0.25.3 behavior; they are not released documentation. Other release links remain pinned to v0.25.3.

Preserve an independent matched backup before repairs. [Upgrade](Upgrade) covers backup and rollback before a newer binary opens state.

| Goal | Start with | Operation boundary |
|---|---|---|
| Understand incomplete work | [Incomplete backups](Incomplete-Backups), then [Status](Status) | Recorded progress is not cloud completeness |
| Check local files | [Verify](Verify) | Existence or available stored-hash checks; no restoration |
| Preview missing/truncated rows | [Reconcile](Reconcile) | No repair-row changes in dry-run; opening state can migrate it |
| Queue missing/truncated files or authorize replacement | [Draft: Stable maintenance procedure](https://github.com/rhoopr/kei/blob/17954394a826c33604b34c78147778ab4657c5c4/docs/backup-maintenance.md#repair-a-truncated-file) | Explicit reconcile writes state; `sync --repair-truncated` separately authorizes guarded replacement |
| Refresh metadata or change layout | [Draft: Stable maintenance procedure](https://github.com/rhoopr/kei/blob/17954394a826c33604b34c78147778ab4657c5c4/docs/backup-maintenance.md) | Outputs follow opt-in settings; old layout copies remain |
| Prepare a bug report | [Support](Support) | Offline local export; no automatic upload |

The repository owns the complete [Draft: maintenance procedure](https://github.com/rhoopr/kei/blob/17954394a826c33604b34c78147778ab4657c5c4/docs/backup-maintenance.md). The draft corrects the released guide: v0.25.3 uses schema 35, and the opt-in periodic full reconcile only warns. A separate bounded automatic drift probe can mark rows failed; explicit `kei reconcile` also writes state. See [Watch Mode](Watch-Mode#periodic-reconcile).

Preview and local-only commands can still authenticate, create runtime files, or migrate owned state depending on the command. Preserve the backup before inspection with a newer binary. Never delete state, conflicting files, `.kei-history` or temporary siblings to clear a warning.

[Existing media import](Import-Existing), [legacy database adoption](Migrate-State), and [development-only local-file acceptance](Development) have different evidence and eligibility requirements.

See also [Sync](Sync), [State Tracking](State-Tracking), and [EXIF handling](Exif).
