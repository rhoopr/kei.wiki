# --config

```
--config <path>
```

Path to a TOML config file. Defaults to `~/.config/icloudpd-rs/config.toml`.

If the default path doesn't exist, it's silently ignored — the config file is entirely optional. If you pass `--config` explicitly and the file doesn't exist, that's an error.

## How it works

CLI flags override TOML values, which override built-in defaults. So you can put your stable settings in the config file and override individual values on the command line when needed.

```sh
# Uses default config path
icloudpd-rs sync -u me@example.com -d ~/Photos

# Explicit config file
icloudpd-rs --config /path/to/config.toml

# Config file + CLI override (CLI wins)
icloudpd-rs --config /path/to/config.toml --threads-num 20
```

See the [Configuration](Configuration) page for the full TOML format and examples.

## Docker

The default Docker entrypoint passes `--config /config/config.toml`, so drop a `config.toml` in your mounted `/config` volume and it'll be picked up automatically.

## Related

- [Configuration](Configuration) — full TOML config reference
- [`--cookie-directory`](CLI‑cookie-directory)
