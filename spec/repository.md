# Repository Format and Client Semantics

Status: **draft (established decisions recorded; awaiting maintainer acceptance).**

## Static Layout

A repository is a static file tree served over HTTPS with no required server-side code:

```text
repo.toml           repository metadata
metadata/           TUF metadata (root, targets, snapshot, timestamp)
index/              generated package index
packages/           .dpk files
assets/             icons, banners (optional)
```

Requirements:
- Deterministic index regeneration from the package set.
- Signed repository metadata verified using TUF via `tough` (see [trust.md](trust.md)).
- Atomic updates so clients never observe partially written metadata or indexes.
- Mirrorability by plain file copy.

## Repository Priorities

- Clients maintain explicit, ordered repository priorities.
- When multiple repositories provide a package matching a request, selection respects configured priority ordering.
- Dependency resolution uses PubGrub across the enabled repository metadata, honoring version constraints, optional dependencies, and ABI constraints.

## Local State and Transactions

- Installed package metadata is stored in SQLite, recording package ID, version, primary category, tags, origin repository, ABI metadata, configuration files, exclusive file ownership records, and transaction journal state.
- **Exclusive ownership**: installing a package must fail rather than overwrite a file owned by a different installed package.
- **Configuration preservation**: package-defined configuration files are preserved by default on upgrade/remove, with user-configurable overrides.
- **Rollback**: targets transaction recovery and file restoration for interrupted or failed transactions (using staging and a transaction journal). Advanced generational filesystem rollback is deferred.
- **Shared state**: accessed directly where platform permissions permit, and through a documented service interface where isolation requires it.

## Open Questions

- Final index wire encoding (JSON vs CBOR).
- Content-addressed vs named package path conventions under `packages/`.
