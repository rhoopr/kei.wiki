# Check an incomplete backup

Use this when some media downloaded but the cycle has warnings, pending work or a held checkpoint. A zero failed-download count does not clear metadata, state, enumeration or identity failures.

1. Preserve the configuration, state and media. If you are upgrading, follow [Upgrade](Upgrade) before a new binary opens state.
2. Review the cycle result and `kei status` with the same configuration as the worker. Check failed/pending work and unresolved identity or metadata progress. Counts describe recorded selected work, not every iCloud item.
3. Open expected selected media and companions. [Verify](Verify) can check existence and available local checksum baselines; it cannot restore damage or prove cloud completeness.
4. Choose the next action below. If the result remains unclear, collect [offline support evidence](Support) without starting a new sync just for diagnostics.

| What you see | Next action |
|---|---|
| Required 2FA | Follow [Login](Login); use the worker's config and container owner. Retry an exited foreground command; a waiting watch/service worker resumes. |
| Apple indexing is `RUNNING` | Keep state and media across restarts. Ordinary downloads are provisional; managed edited-primary layouts wait. Let future cycles retry. |
| Indexing became `FINISHED`, but recovery remains held | Full selected inventory, final readiness and retained-cursor replay are separate steps. Bounds, expired cursors, failed work or missing readiness can retain the hold. Do not reset tokens or remove obligations to conceal it. |
| Missing/truncated local files | Follow [Backup maintenance](Backup-Maintenance); explicit state queuing and existing-file replacement have separate steps. |
| Metadata, identity or checkpoint work stays pending | Keep its evidence. Fix a reported permissions/storage cause if applicable, otherwise prepare [Support](Support). Do not infer deletion or ownership from a missing lookup. |

Stable v0.25.3's [indexing/rollback guide](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/docs/v0.25.3-upgrade.md) is the canonical procedure. It does not establish why Apple reports indexing, historical completeness, or recovery of every Shared Library identity.

HTTP health describes sync health, not simply whether the process is alive. Repeated HTTP 503 can coexist with a running worker that can retry. Avoid using `/healthz` as a Kubernetes liveness probe for a diagnostic retest; keep monitoring and review the actual supervisor policy. See [Reports and Metrics](Reports-and-Metrics#health) and [State Tracking](State-Tracking#incremental-sync) for detail.
