# `list`

List available albums or libraries from your iCloud account.

Replaces the deprecated `--list-albums` and `--list-libraries` flags.

## Usage

```sh
# List all albums in your personal library
kei list albums -u my@email.address

# List albums across all libraries (including shared)
kei list albums -u my@email.address --library all

# List albums across primary plus one named shared zone
kei list albums -u my@email.address --library primary --library SharedSync-AB12CD34

# List available libraries
kei list libraries -u my@email.address
```

## Subcommands

| Subcommand | Description |
|------------|-------------|
| `albums` | List album names. Useful for finding exact names to pass to [`--album`](CLI‑album). |
| `libraries` | List library zone names. Useful for finding names to pass to [`--library`](CLI‑library). |

## Flags

[Global flags](Home#global-flags) (`--username`, `--config`, `--data-dir`, `--domain`, `--log-level`) apply to this command.

| Flag | Description |
|------|-------------|
| [`--library`](CLI‑library) | Scope listing to specific libraries. Repeatable; accepts the v0.13 selector grammar (`primary` / `shared` / `all` / raw zone names / `!name` exclusions). Default: `primary`. |
| [`-p, --password`](CLI‑password) | iCloud password |
| [`--password-file`](CLI‑password-file) | Read password from a file |
| [`--password-command`](CLI‑password-command) | Run a command to get the password |

## Related

- [Content Filtering](Content-Filtering)
