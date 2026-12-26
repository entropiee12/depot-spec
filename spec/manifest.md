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
icon = "assets/icon.png"
screenshots = ["assets/screen-1.png"]
changelog = "CHANGELOG.md"
provides = ["org.example.virtual-tool"]
conflicts = ["org.example.legacy-app"]
replaces = ["org.example.legacy-app"]

[compatibility]
android_min = 34
architectures = ["arm64", "x86_64"]
root_required = false

[[dependencies]]
id = "org.depot.libdepot"
version = "^0.1.0"
abi = "1"
optional = false

[[config_files]]
path = "etc/example.toml"
preserve = true
description = "Primary user configuration"
```

## Normative Rules

- **Manifest filename**: `depot.toml`, placed at the root of the `.dpk` archive.
- **Package identity (`package.id`)**: lowercase reverse-DNS identifier matching `[a-z0-9_.-]{3,255}`, containing at least one dot.
- **Versioning (`package.version`)**: SemVer 2.0.0 (see [versioning.md](versioning.md)).
- **Classification**:
  - Exactly one primary `category`.
  - Multiple searchable `tags`.
- **Rich presentation metadata (optional)**:
  - `icon`: optional relative normalized asset path (no absolute paths or `..` traversal) or `https://` URL.
  - `screenshots`: optional list of relative normalized asset paths or `https://` URLs; deduplicated and sorted deterministically on normalization.
  - `changelog`: optional safe relative normalized path (no absolute paths or `..` traversal), `https://` URL, or non-empty multi-line inline changelog text without disallowed control characters.
  - Plaintext `http://` URLs are rejected. Clients only render populated metadata sections.
- **Target architectures (`compatibility.architectures`)**: canonical `.dpk` architecture identifiers (`arm64` and `x86_64`). See the ABI mapping table in [distribution.md](distribution.md).
- **Dependencies**:
  - Version constraints follow SemVer 2.0.0 ranges for resolution via PubGrub.
  - Nonessential dependencies are marked `optional = true`.
  - Native shared-library dependencies (such as `libdepot`) carry explicit ABI compatibility constraints (`abi`).
- **Virtual packages and relations**:
  - `provides`: optional list of virtual package identifiers or capabilities satisfied by this package.
  - `conflicts`: optional list of package IDs (or virtual IDs) that cannot be installed simultaneously with this package.
  - `replaces`: optional list of package IDs superseded by this package during upgrades or migrations.
- **Package holds / pinning**:
  - Clients support user-configured holds/pins that prevent automatic upgrades or removals of held packages until explicitly unheld or overridden.
- **Configuration preservation**:
  - Packages declare configuration file paths (with optional `preserve` default) and must not list duplicate normalized paths.
  - **Precedence order**:
    1. Explicit user setting (highest priority)
    2. Package-declared default (`preserve`)
    3. Preserve if undefined (default safe behavior)
- **Lifecycle hooks**:
  - Install, upgrade, and remove lifecycle hooks are **deferred** and must not be executed.
- **File ownership**:
  - Each installed file is exclusively owned by a single package.
- **Shared state**:
  - Shared state uses direct access where permitted by platform permissions and a documented service interface where necessary.

## Open Questions

- Strict rejection vs forward-compatible ignoring of unknown manifest keys.
- Localized metadata representation (e.g., `[package.<lang>]` tables).
- Standardized list of canonical primary categories.
