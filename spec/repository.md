# Repository format — draft 0

Status: **draft, unstable.**

A repository is a static file tree served over HTTPS. No server-side code required.

Proposed layout:

```
repo.toml           repository metadata
index/              generated package index (format unresolved: JSON vs CBOR)
packages/           .dpk files, content-addressed or by name
assets/             icons, banners
```

Requirements under consideration:
- Deterministic index regeneration from package set.
- Signed top-level metadata (see trust.md).
- Atomic updates: clients must never observe a partially written index.
- Mirrorability by plain file copy.
