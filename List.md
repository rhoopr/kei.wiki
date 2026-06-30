# `list`

List available albums or libraries from your iCloud account.

## Usage

```sh
kei list albums
kei list libraries
```

The account and default library scope come from the config file.

## Subcommands

| Subcommand | Description |
|------------|-------------|
| `albums` | List album names. Useful when filling `[filters].albums`. |
| `libraries` | List library zone names. Useful when filling `[filters].libraries`. |

`list libraries` labels primary and shared zones and prints selector values you can paste into TOML, including the short `SharedSync-...` form used by `{library}` paths.

## Runtime flags

| Flag | Description |
|------|-------------|
| `--config` | Config file path |
| `--library` | Library scope for `list albums`; repeatable; same grammar as `[filters].libraries`. Ignored by `list libraries`, which always lists every library. |
| `--password`, `--password-file`, `--password-command` | Password sources when auth is needed |

## Related

- [Content Filtering](Content-Filtering)
- [Configuration](Configuration)
