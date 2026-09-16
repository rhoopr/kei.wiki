# `reset`

Delete state data to start fresh.

## Usage

```sh
# Delete the state database (prompts for confirmation)
kei reset state

# Delete without prompting
kei reset state --yes

# Clear sync tokens only (keeps download history; prompts for confirmation on a TTY)
kei reset sync-token

# Skip the confirmation prompt (required under non-interactive use)
kei reset sync-token --yes
```

## Subcommands

### `state`

Deletes the SQLite state database, including ownership, retry, and recovery evidence. Back it up first. The next sync must rebuild catalogue knowledge; existing files still follow normal safety/adoption checks. This is not authentication recovery or a substitute for a compatible pre-upgrade backup. See [Upgrade](Upgrade).

| Flag | Description |
|------|-------------|
| `-y, --yes` | Skip the confirmation prompt |

### `sync-token`

Clears stored CloudKit sync tokens from the database without deleting download history. The next sync does a full library enumeration instead of an incremental check, then stores fresh tokens.

Use this if incremental sync gets stuck - for example, the server keeps rejecting the token even after automatic fallback.

| Flag | Description |
|------|-------------|
| `-y, --yes` | Skip the confirmation prompt (required under non-interactive use) |

Without `--yes`, the command prompts on a TTY, warning that the next sync re-enumerates every asset, and errors under non-interactive use.

## Flags

Common runtime flags such as `--config`, `--log-level`, `--friendly`, and `--no-friendly` apply to this command.

## Session-only recovery

```sh
kei reset session
kei reset session --yes
```

This removes the account's cookie jar, persisted session, validation/response
cache, and trust material. It keeps the stored password and state database.
An active account lock prevents reset. A sleeping watch process stops when it
sees reset-generation drift; restart it after login recovery. Without `--yes`,
reset prompts on a terminal and fails in non-interactive use.

## Related

- [State Tracking](State-Tracking)
