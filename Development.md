# Development features

This page describes main at [`1d6187e2b789`](https://github.com/rhoopr/kei/commit/1d6187e2b7899f4cd55d94e382056558cd524b16). These capabilities are absent from stable v0.25.3. Main currently has the same package version string, so `kei --version` alone does not prove the feature is present. Retain an exact build revision or image digest.

- [Trusted Legacy Files](https://github.com/rhoopr/kei/blob/1d6187e2b7899f4cd55d94e382056558cd524b16/docs/trusted-legacy-files.md) adds a bounded offline plan/review/apply workflow for qualifying mapped renditions in preserved legacy families. It records explicit local trust separately from provider-source verification. It does not enable general adoption or advance a checkpoint by itself. Keep private plans local and follow the complete eligibility and revalidation rules.
- [Missing-parent reference inventory](https://github.com/rhoopr/kei/blob/1d6187e2b7899f4cd55d94e382056558cd524b16/docs/missing-reference-inventory.md) is an explicitly live diagnostic, distinct from offline support export. Follow its exact account/cache prerequisites; do not apply it as routine first-backup advice.
- [Streaming HEIF metadata writes](https://github.com/rhoopr/kei/commit/8d6e04b725e9af3f8c95b5d4ba9d7c6c886592f2) is later than v0.25.3. It bounds retained control data and streams file ranges, while supported-layout and publication checks remain. This does not qualify every format/filesystem or establish a universal process-memory ceiling.

Use [Upgrade](Upgrade), [Backup maintenance](Backup-Maintenance), and [Support](Support) for the stable route. Do not install a development build or change account/runtime settings merely to follow the wiki.
