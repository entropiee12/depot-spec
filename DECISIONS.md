# Specification Decisions

This file records design decisions governing the Depot specifications.
Each entry records its status (`accepted`, `proposed`, or `deferred`).

> Note: Entries below record established technical decisions awaiting final maintainer sign-off to freeze individual specification documents.

## Proposed (Established Direction)

### SPEC-0001 — `.dpk` container format
- Status: proposed
- `.dpk` packages are POSIX.1-2001 (`pax`) TAR archives compressed with Zstandard (`zstd`).
- Deterministic archive creation and strict hostile-archive extraction defenses are required.
- See [spec/dpk-format.md](spec/dpk-format.md).

### SPEC-0002 — Manifest filename and schema
- Status: proposed
- Package manifest filename is `depot.toml` at archive root.
- Metadata requires one primary `category` and supports multiple searchable `tags`.
- Nonessential dependencies are marked optional.
- Package-defined configuration files are preserved by default and remain user-configurable.
- See [spec/manifest.md](spec/manifest.md).

### SPEC-0003 — Package identity
- Status: proposed
- Package IDs are lowercase reverse-DNS identifiers matching `[a-z0-9_.-]{3,255}` with at least one dot.

### SPEC-0004 — Versioning and target architectures
- Status: proposed
- Package versions follow SemVer 2.0.0.
- Initial target architectures are ARM64 (`arm64` / `arm64-v8a`) and x86-64 (`x86_64`).
- Dependency resolution uses PubGrub with SemVer and ABI compatibility constraints.
- See [spec/versioning.md](spec/versioning.md).

### SPEC-0005 — Repository trust and verification
- Status: proposed
- Repositories use TUF (The Update Framework) implemented via `tough`.
- Signatures use Ed25519; package integrity uses SHA-256 digests.
- Clients enforce explicit repository priority ordering.
- See [spec/trust.md](spec/trust.md) and [spec/repository.md](spec/repository.md).

### SPEC-0006 — Local state, ownership, and rollback
- Status: proposed
- Local package state is stored in SQLite.
- Installed files have exclusive ownership by a single package.
- Rollback targets transaction recovery and file restoration for interrupted or failed operations.
- Shared state uses direct access where permitted and a documented service interface where necessary.
- See [spec/repository.md](spec/repository.md).

### SPEC-0007 — Distribution model and shared library boundaries
- Status: proposed
- `depot.apk` is self-contained and bundles `libdepot`.
- `depot.dpk` declares `libdepot` as a runtime dependency.
- `depot-cli.dpk` declares a versioned `libdepot` dependency.
- `libdepot.dpk` distributes `libdepot` as an independent native shared library.
- `libdepot` is never bundled inside `.dpk` packages; explicit ABI compatibility and version constraints are required.
- `depot-format` (`Apache-2.0`) holds shared format types used by both `libdepot` (`GPL-3.0-or-later`) and `depot-sdk` (`Apache-2.0`).
- See [spec/distribution.md](spec/distribution.md).

### SPEC-0008 — Package simplicity
- Status: proposed
- Ordinary packages stay conventional and simple: no Nix flakes, no mandatory source compilation, and no compulsory Nix-style store.

### SPEC-0009 — Documentation licensing
- Status: proposed
- Public specifications and documentation in `depot-spec` are licensed under `CC-BY-SA-4.0`.

## Deferred

- Lifecycle hooks (install/upgrade/remove scripts).
- Source package compilation and Nix-style stores.
- Advanced generational filesystem rollback beyond transaction recovery and file restoration.
- Seekable Zstandard vs single-frame Zstandard optimization.
- Index encoding wire format finalization (JSON vs CBOR).
- Localized manifest metadata tables.
