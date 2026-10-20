# EXIF and XMP output

Metadata capture in the catalogue is automatic. Local embedded writes and XMP
sidecars are opt-in and off by default. Enable only the fields you need:

```toml
[metadata]
xmp_sidecar = true
```

See [Metadata output](Metadata-Output) for the format/feature table, capture-local
dates, native timestamp preservation, sidecar ownership, and GPS provenance.
Native JPEG/TIFF EXIF works without the default `xmp` Cargo feature. The feature
enables XMP and supported HEIF layouts; it does not automatically enable writes.
`set_exif_datetime` also supports HEIF XMP datetime output with that feature.

## HEIF embedding

HEIC/HEIF/AVIF embedded writes use the byte-preserving item-map writer, not the
old test-only typed writer. It targets the primary image's packet and preserves
encoded media and auxiliary gain-map, depth, and matte content. Ambiguous
tone-map relationships, conflicting XMP ownership, external item references,
and unsupported layouts fail without replacing the file. This is advanced
opt-in support, not universal layout support or historical container repair.
Stable v0.25.3 buffers whole HEIF files; later streaming is [development-only](Development). The canonical [metadata reference](https://github.com/rhoopr/kei/blob/2c59e9962ea926b810abc814ab34aeea3658d08a/docs/metadata.md) owns the capability and memory qualifications.

## Existing files and sidecars

Ordinary writes preserve native timestamps. Explicit capture replacement needs
`sync --refresh-metadata --repair-capture-timestamps`, enabled datetime output,
a usable offset, and recorded checksum/repair evidence. It can replace camera
values. See [Backup maintenance](Backup-Maintenance) before running it.

Sidecars update and clear kei-owned fields while preserving unowned/custom
properties. Unreadable, malformed, or concurrently changed packets are preserved
with retry evidence, not replaced with a fresh packet. Album/people membership
converges on supported rewrites; recorded paths retry independently.

Original-source evidence and matching native/provider coordinates are required
for exported native horizontal GPS accuracy. A match created by kei GPS embedding
is insufficient. Missing historical provenance can omit valid-looking accuracy.
Native/unowned metadata remains. Untouched-output catch-up is deferred in #799;
path reconciliation copies an existing packet without upgrading it.

## Publication and failures

Writers use exclusive temporary files, stable-input and fingerprint checks,
permission preservation, fsync, and guarded publication. Media exchange, sidecar
ownership checks, and report replacement do not have identical rules.
A successful media download can still have failed metadata work. Check metadata
failures and pending rewrites in [Status](Status) and [Reports](Reports-and-Metrics).
