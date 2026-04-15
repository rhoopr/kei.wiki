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

When `--size adjusted` is used, this defaults to `adjusted` too, so both the still image and MOV companion get the edited version. Pass `--live-photo-size original` explicitly to override.

## See Also

- [`--size`](CLI‑size)
- [`--live-photo-mode`](CLI‑live-photo-mode)
- [`--live-photo-mov-filename-policy`](CLI‑live-photo-mov-filename-policy)
- [Live Photos](Live-Photos)
