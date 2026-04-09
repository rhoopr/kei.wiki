# `--list-albums` / `-l`

> **Deprecated:** use `kei list albums` instead. This flag still works but prints a warning.

List all available albums and exit.

## Usage

```sh
kei -u my@email.address -l
kei -u my@email.address --list-albums
```

## Details

- **Default**: `false`
- **Type**: Boolean flag
- **Short**: `-l`

Prints the names of all albums (user-created and smart folders) in your iCloud Photos library, then exits without downloading.

## See Also

- [`--album`](CLI‑album)
- [`--list-libraries`](CLI‑list-libraries)
