# Depot Package Format (`.dpk`)

Status: **draft (established decisions recorded; awaiting maintainer acceptance).**

## Container

- File extension: `.dpk`.
- Archive format: POSIX.1-2001 (`pax`) TAR archive compressed with Zstandard (`zstd`).
- Entries use relative, normalized forward-slash paths.
- Absolute paths, parent-directory (`..`) components, device nodes, FIFOs, and sockets are forbidden.
- Symbolic links and hard links are forbidden.
- Duplicate entry paths are an error.
- Decompression and extraction must enforce configurable limits on total decompressed size, entry count, and per-entry size. Implementations must reject archives that exceed configured limits (decompression bomb protection).
- Package integrity is verified using SHA-256 digests recorded in repository metadata.

## Layout

```text
depot.toml          manifest (required, at archive root)
assets/             icons, screenshots (optional)
payload/            installable content
resources/          non-executable resources (optional)
LICENSE             license text (recommended)
```

## Determinism

Package builders must produce byte-identical `.dpk` output for identical inputs:
sorted entry order, normalized `uid`/`gid`/`uname`/`gname`/`mtime`/`mode`, and no environment leakage.

## Simplicity Principle

Ordinary `.dpk` packages remain conventional and simple:
- No Nix flakes.
- No mandatory source compilation.
- No compulsory Nix-style content-addressed store.

## Open Questions

- Seekable Zstandard vs single-frame Zstandard compression framing.
- Whether to define an optional in-archive manifest signature entry in addition to repository TUF metadata.
- Default numeric caps for total archive size, entry count, and per-entry size.
