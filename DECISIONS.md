# Specification decisions

This file records decisions about the Depot specifications. Each entry states its status.

## Accepted

_None yet._

## Proposed

### SPEC-0001 — `.dpk` is zstd-compressed POSIX pax tar
Status: proposed. Targets Milestone 1. See `spec/dpk-format.md`.

### SPEC-0002 — Manifest filename is `depot.toml`
Status: proposed.

### SPEC-0003 — Package identity is reverse-DNS, lowercase, `[a-z0-9_.-]{3,255}` with at least one dot
Status: proposed.

## Unresolved

- Repository trust protocol (candidate: TUF-like). Out of scope until Milestone 4.
- Version semantics (SemVer vs distro-style). Blocks manifest freeze.
- Index encoding (JSON vs CBOR).
- Localized metadata representation.
- Seekable vs single-frame zstd.
