# `--live-photo-size`

Size variant for live photo MOV companion files.

## Usage

```sh
kei sync -u my@email.address -d /photos --live-photo-size medium
```

## Details

- **Default**: `original`
- **Type**: Enum
- **Values**: `original`, `medium`, `thumb`, `adjusted`

Controls the quality of the short video clip that accompanies live photos. The still image size is controlled separately by [`--size`](CLI‑size).

## See Also

- [`--size`](CLI‑size)
- [`--skip-live-photos`](CLI‑skip-live-photos)
- [`--live-photo-mov-filename-policy`](CLI‑live-photo-mov-filename-policy)
- [Live Photos](Live-Photos)
