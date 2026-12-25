# Distribution Model and Component Boundaries

Status: **draft (established decisions recorded; awaiting maintainer acceptance).**

## Distribution Artifacts

| Artifact | Format | `libdepot` Linkage | Notes |
|---|---|---|---|
| `depot.apk` | Android APK | Bundled inside the APK | Self-contained Android application distribution |
| `depot.dpk` | `.dpk` package | Runtime dependency on `libdepot` | Must **not** bundle `libdepot` |
| `depot-cli.dpk` | `.dpk` package | Versioned runtime dependency on `libdepot` | Must **not** bundle `libdepot` |
| `libdepot.dpk` | `.dpk` package | Provides the shared library | Independently distributed native shared library |

Rules:
- `.dpk` packages must **never** bundle `libdepot`.
- All `.dpk` consumers of `libdepot` must declare explicit version constraints and ABI compatibility constraints.

## Canonical ABI Mapping

All Depot components use the following canonical mapping across Android packaging, Rust toolchains, and `.dpk` manifests:

| Android ABI | Rust Target Triple | `.dpk` Architecture |
|---|---|---|
| `arm64-v8a` | `aarch64-linux-android` | `arm64` |
| `x86_64` | `x86_64-linux-android` | `x86_64` |

## Shared Library Architecture and Licensing

| Component | Role | License | Dependencies |
|---|---|---|---|
| `depot-format` | Shared archive, manifest, and package-format types | `Apache-2.0` | Format/archive crates only |
| `libdepot` | Core package-management engine | `GPL-3.0-or-later` | `depot-format` |
| `depot-sdk` | Authoring, validation, and repo-indexing tools | `Apache-2.0` | `depot-format` only (must **not** depend on `libdepot`) |
| `depot-cli` | Command-line client | `GPL-3.0-or-later` | `libdepot` |
| `depot` | Android GUI application and frontend Rust bridge | `GPL-3.0-or-later` | `libdepot` |
| `depot-spec` | Public format and protocol specifications | `CC-BY-SA-4.0` | Documentation only |

## Deferred Capabilities

- Lifecycle hooks (install/upgrade/remove scripts).
- Source package compilation and Nix-style stores.
- Advanced generational rollback beyond transaction recovery and file restoration.
