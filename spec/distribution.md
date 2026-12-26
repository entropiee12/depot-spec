# Distribution Model and Component Boundaries

Status: **draft (established decisions recorded; awaiting maintainer acceptance).**

## Distribution Artifacts

| Artifact | Format | Manifest / Package ID | `libdepot` Linkage | Required Constraints |
|---|---|---|---|---|
| `depot.apk` | Android APK | `AndroidManifest.xml` (`org.depot.android`) | Bundled inside APK (`lib/<abi>/libdepot_jni.so`) | `arm64-v8a` and `x86_64` native libs |
| `depot.dpk` | `.dpk` package | `depot.toml` (`org.depot.app`) | Runtime dependency on `libdepot` | Explicit SemVer + `abi` constraint; must **not** bundle `libdepot` |
| `depot-cli.dpk` | `.dpk` package | `depot.toml` (`org.depot.cli`) | Versioned runtime dependency on `libdepot` | Explicit SemVer + `abi` constraint; must **not** bundle `libdepot` |
| `libdepot.dpk` | `.dpk` package | `depot.toml` (`org.depot.libdepot`) | Provides the native shared library | Declares explicit `package.abi` and target architecture |

Rules:
- `.dpk` packages must **never** bundle `libdepot`.
- All `.dpk` consumers of `libdepot` must declare explicit version constraints and ABI compatibility constraints.
- End-user verification commands for release checksums, Sigstore signatures, Android APK certificates, and TUF root pinning are documented in [verification.md](verification.md).

## Canonical ABI Mapping

All Depot components use the following canonical mapping across Android packaging, Rust toolchains, and `.dpk` manifests:

| Android ABI | Rust Target Triple | `.dpk` Architecture |
|---|---|---|
| `arm64-v8a` | `aarch64-linux-android` | `arm64` |
| `x86_64` | `x86_64-linux-android` | `x86_64` |

## Android Sandbox Native-Library Loading Status

- On standard unrooted Android devices, a separately installed `libdepot.dpk` shared library is **not** automatically loadable across application sandboxes due to app-private data directories, SELinux contexts, W^X execution restrictions on writable directories (API 29+), linker namespaces, and `nativeLibraryDir` / `dlopen` constraints.
- Consequently, `depot.apk` bundles `libdepot` directly inside the APK for standard unrooted Android installations.
- Cross-sandbox loading of an externally managed `libdepot.dpk` requires either a supported IPC / bound-service boundary or a managed environment that explicitly permits shared library access.

## Android `PackageInstaller` vs Isolated DPK Transactions

- **Isolated DPK transactions** operate on a single explicit root directory with staging, backups, exclusive file ownership checks in SQLite, configuration preservation, and a transaction journal supporting recovery and file restoration after interrupted operations.
- **Android `PackageInstaller` sessions** manage ordinary APK installations through platform-controlled APIs and user confirmation intents (`STATUS_PENDING_USER_ACTION`). Multi-step operations combining APK installation with DPK state changes are **not** globally atomic across the Android platform installer and Depot's SQLite journal; clients must surface partial outcomes clearly and never bypass platform authorization or admin policies.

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
