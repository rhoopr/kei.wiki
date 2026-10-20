# Adopt legacy account state

This is a stable upgrade operation, available since v0.25.0. Use it for an older Kei database that lacks current account ownership. For a Python or other media tree, use [Import Existing](Import-Existing) instead.

Follow the repository's [complete account-state adoption procedure](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/docs/account-state-migration.md) and [v0.25.3 upgrade guide](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/docs/v0.25.3-upgrade.md). Stop all workers and writers and preserve a matched cold backup first. Independently verify that the entire legacy database belongs to the exact configured username and iCloud realm; case, punctuation and Unicode spelling matter. Do not confirm mixed or unknown ownership.

With that verified source and the same configuration as the worker, the adoption command is:

```sh
kei migrate-state --config /path/to/config.toml --legacy-db /path/to/legacy.db --confirm-ownership
```

Adoption performs a fresh password login and may require 2FA. It preserves the source database and companions, stages an account-bound migrated copy, and refuses to overwrite or merge a destination. Inspect an uncertain publication outcome before retrying. Legacy auth/encrypted-credential files remain but are ignored; do not rename them into the new namespace. Users of the encrypted-file password backend must save their password again.

After adoption, inspect recorded work and expected media, then a normal and reopened unchanged cycle as the upgrade guide directs. A matched pre-upgrade state-and-media backup with the old binary is required for rollback; resetting state is not a substitute.
