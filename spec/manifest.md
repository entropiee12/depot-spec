# Manifest (`depot.toml`)

Status: **draft (established decisions recorded; awaiting maintainer acceptance).**

## Example

```toml
schema = 1

[package]
id = "org.example.app"
name = "Example"
version = "1.0.0"
description = "Concise package description"
license = "MIT"
category = "utilities"
tags = ["cli", "productivity"]

[compatibility]
android_min = 34
architectures = ["arm64", "x86_64"]
root_required = false

[[dependencies]]
id = "org.depot.libdepot"
version = "^0.1.0"
abi = "1"
optional = false

[config]
preserve = ["etc/example.toml"]
```

## Normative Rules

- **Manifest filename**: `depot.toml`, placed at the root of the `.dpk` archive.
- **Package identity (`package.id`)**: lowercase reverse-DNS identifier matching `[a-z0-9_.-]{3,255}`, containing at least one dot.
- **Versioning (`package.version`)**: SemVer 2.0.0 (see [versioning.md](versioning.md)).
- **Classification**:
  - Exactly one primary `category`.
  - Multiple searchable `tags`.
- **Target architectures (`compatibility.architectures`)**: ARM64 (`arm64`, corresponding to Android ABI `arm64-v8a`) and x86-64 (`x86_64`).
- **Dependencies**:
  - Version constraints follow SemVer 2.0.0 ranges for resolution via PubGrub.
  - Nonessential dependencies are marked `optional = true`.
  - Native shared-library dependencies (such as `libdepot`) carry explicit ABI compatibility constraints (`abi`).
- **Configuration preservation**:
  - Packages declare configuration file paths to preserve across upgrades/removals.
  - Default behavior is to preserve user-modified configuration files; users may override this policy.
- **Lifecycle hooks**:
  - Install, upgrade, and remove lifecycle hooks are **deferred** and are not executed.
- **File ownership**:
  - Each installed file is exclusively owned by a single package.
- **Shared state**:
  - Shared state uses direct access where permitted by platform permissions and a documented service interface where necessary.

## Open Questions

- Strict rejection vs forward-compatible ignoring of unknown manifest keys.
- Localized metadata representation (e.g., `[package.<lang>]` tables).
- Standardized list of canonical primary categories.
