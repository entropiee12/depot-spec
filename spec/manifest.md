# Manifest (`depot.toml`) — draft 0

Status: **draft, unstable.**

Illustrative only; the schema is NOT final.

```toml
schema = 1

[package]
id = "org.example.app"     # reverse-DNS, lowercase, required
name = "Example"
version = "1.0.0"
description = "..."
license = "MIT"

[compatibility]
android_min = 34
architectures = ["aarch64"]
root_required = false
```

Rules under consideration:
- `id`: lowercase reverse-DNS, `[a-z0-9_.-]{3,255}`, must contain at least one dot.
- `version`: semantics unresolved (semver vs deb-like). See versioning.md.
- Unknown keys: error (strict) vs ignored (forward-compat) — undecided.
- Localized metadata via `[package.<lang>]` tables — under investigation.
