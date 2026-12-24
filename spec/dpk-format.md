# Depot package format (.dpk) — draft 0

Status: **draft, unstable. Not for implementation yet.**

## Container
- A `.dpk` is a POSIX.1-2001 (pax) TAR archive compressed with Zstandard.
- Entries use relative, normalized paths. Absolute paths, `..` components,
  device nodes, fifos and sockets are forbidden.
- Symbolic and hard links are forbidden in v0.
- Duplicate entry names are an error.
- Decompression must be subject to configurable limits on total size, entry
  count and per-entry size. Implementations must refuse archives exceeding limits.

## Layout (proposed)

```
depot.toml          manifest (required, at archive root)
assets/             icons, screenshots
payload/            installable content
resources/          non-executable resources
LICENSE             license text
```

## Determinism
`depot package build` must produce byte-identical output for identical inputs:
sorted entries, normalized uid/gid/uname/gname/mtime/mode, no environment leakage.

## Open questions
- Seekable zstd vs single-frame zstd.
- Whether to mandate a manifest signature entry inside the archive.
- Maximum archive and file sizes.
