# Metadata output

> Guide links labeled "Draft" point to unmerged [PR #1018](https://github.com/rhoopr/kei/pull/1018), pinned to its documentation revision. Their procedures target released v0.25.3 behavior; they are not released documentation. Other release links remain pinned to v0.25.3.

Kei captures provider metadata in its catalogue automatically. Local embedded metadata writes and XMP sidecars are opt-in and off by default. Back up originals before enabling embedded writes.

The repository owns the [Draft: format, feature and preservation reference](https://github.com/rhoopr/kei/blob/17954394a826c33604b34c78147778ab4657c5c4/docs/metadata.md) for stable v0.25.3. Native JPEG/TIFF EXIF is available without the `xmp` feature. Supported XMP/HEIF output needs that feature; compiled capability alone does not enable writes.

Read [the release's MOV limitations](https://github.com/rhoopr/kei/blob/a2081bfd109993c76f34ac13b12ee15b48c86008/docs/v0.25.3-upgrade.md#metadata-and-remaining-recovery-limits) before enabling in-file output for a library containing movies. The demonstrated unsafe layout is guarded; existing damage is not repaired. Sidecars do not repair damaged containers.

Stable v0.25.3 still buffers HEIF files during embedded writes. Main's later streaming change is [development-only](Development); neither establishes universal format, filesystem or memory qualification. Ordinary writes preserve native timestamps; explicit timestamp replacement belongs in [Backup maintenance](Backup-Maintenance).

See [Configuration](Configuration) for settings, [EXIF handling](Exif) for the existing detail, [Sync](Sync), and [State Tracking](State-Tracking).
