# Migration from Python icloudpd

Use the [v0.26.0 migration guide](https://github.com/rhoopr/kei/blob/cc3faff80d237aedcaa07a6d30e791550d1d9f07/docs/migration-from-icloudpd.md) to reuse an existing photo archive with kei.

Back up first, match your settings to the existing folders and filenames, then preview the import before running it. Check unmatched files before starting a normal sync: import does not guarantee that every file can be reused or remove duplicates.

The guide covers:

- Signing in with kei and keeping the existing photos safe.
- Matching folders, filenames, libraries, Live Photos and RAW settings.
- Previewing and importing files, including the limits of the strict check.
- Moving a Docker setup to kei without starting an automatic sync too soon.

For an older kei or icloudpd-rs setup, follow [Upgrade](Upgrade) and the older-version section of the guide. Do not copy old authentication files into kei's current session directory. [Import Existing](Import-Existing) describes the import command.

For historical v0.20 settings, see [v0.20 Migration](v0.20-Migration).
