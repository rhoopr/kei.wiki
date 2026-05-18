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

## Runtime flags

| Flag | Description |
|------|-------------|
| `--config` | Config file path |
| `--password`, `--password-file`, `--password-command` | Password sources when auth is needed |

## Related

- [Content Filtering](Content-Filtering)
- [Configuration](Configuration)
