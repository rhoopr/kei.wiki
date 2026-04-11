# `--data-dir`

Directory for session files, state database, and credential storage.

## Usage

```sh
kei sync -u my@email.address --data-dir ~/.config/kei
kei login --data-dir ~/.config/kei
```

## Details

- **Default**: parent directory of the config file, or `~/.config/kei/`
- **Type**: Path
- **Env**: `KEI_DATA_DIR`
- **TOML**: `data_dir` (top-level)
- **Scope**: Global (accepted on all subcommands)

Replaces the deprecated [`--cookie-directory`](CLI‑cookie-directory) flag. The directory is created if it doesn't exist.

Resolution order:
1. `--data-dir` CLI flag
2. `--cookie-directory` CLI flag (deprecated)
3. TOML `data_dir` top-level field
4. TOML `[auth] cookie_directory` (deprecated)
5. Parent directory of the config file

Contents stored in this directory:

- Session cookies
- Trust tokens (from 2FA)
- State database (SQLite)
- Encrypted credential key
- Lock file

## See Also

- [`--config`](CLI‑config)
- [`--cookie-directory`](CLI‑cookie-directory) (deprecated)
- [Configuration](Configuration)
- [Credentials](Credentials)
