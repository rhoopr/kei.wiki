# `--data-dir`

Directory for sessions, state database, and credentials.

## Usage

```sh
kei sync --data-dir /path/to/data
kei login --data-dir /path/to/data
```

## Details

- **Default**: `~/.config/kei/cookies` (when no explicit source is set)
- **Type**: String (path)
- **Env var**: `KEI_DATA_DIR`
- **Global**: Yes (accepted on all subcommands)

Replaces `--cookie-directory`. The old flag still works as a hidden alias.

Resolution order:
1. `--data-dir` CLI flag
2. `--cookie-directory` CLI flag (deprecated)
3. TOML `data_dir` top-level field
4. TOML `[auth] cookie_directory` (deprecated)
5. Parent directory of the config file

The directory stores:
- Session cookies and trust tokens
- SQLite state database
- Encrypted credential key file

## See Also

- [`--config`](CLI‑config)
- [`--cookie-directory`](CLI‑cookie-directory) (deprecated)
