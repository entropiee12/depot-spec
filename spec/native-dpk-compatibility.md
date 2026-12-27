# Native DPK Compatibility Contract

Status: **draft (established decisions recorded; awaiting maintainer acceptance).**

This document defines compatibility, dependency, ownership, and configuration semantics for the native `.dpk` distribution packages (`libdepot.dpk`, `depot-cli.dpk`, and `depot.dpk`).

## Package Dependency Contracts

| Package | Package ID | `libdepot` Role | Required Constraints |
|---|---|---|---|
| `libdepot.dpk` | `org.depot.libdepot` | Provider (shared library) | Declares explicit `package.abi` and target architecture (`arm64` / `x86_64`) |
| `depot-cli.dpk` | `org.depot.cli` | Consumer | Versioned SemVer dependency + matching `abi` constraint on `org.depot.libdepot`; must **not** bundle `libdepot` |
| `depot.dpk` | `org.depot.app` | Consumer | Runtime SemVer dependency + matching `abi` constraint on `org.depot.libdepot`; must **not** bundle `libdepot` |

Rules:
- `.dpk` consumer packages must **never** bundle `libdepot`.
- Dependency resolution uses PubGrub across enabled repositories respecting configured priority order.

## ABI Versioning

- `libdepot.dpk` declares an explicit ABI identifier (e.g., `abi = "1"`).
- Consumer packages declare the required ABI alongside their SemVer version requirement.
- Resolvers and installers must reject upgrades or installations that violate either the SemVer range or the declared ABI compatibility constraint.
- Canonical architecture mapping (`arm64-v8a` <-> `aarch64-linux-android` <-> `arm64`, `x86_64` <-> `x86_64-linux-android` <-> `x86_64`) is defined in [distribution.md](distribution.md).

## Ownership and Configuration Semantics

- **Exclusive file ownership**: Each installed path belongs to a single package in the SQLite package database. An installation or upgrade must fail rather than overwrite a file owned by another package.
- **Configuration preservation precedence**:
  1. Explicit user policy (`Preserve`, `Replace`, or `Remove`)
  2. Package-declared default in `depot.toml`
  3. `Preserve` when neither is specified
- **Interoperability**: Native Depot repositories and explicitly added read-only F-Droid v2 repositories may coexist; package selection respects explicit repository priorities without disabling repository-specific trust verification.

## Stock Android Sandbox Limitations

On standard unrooted Android devices:
- A separately installed `libdepot.dpk` shared library is **not** automatically loadable by another application's process due to app-private data directories, SELinux contexts, W^X restrictions on writable directories (API 29+), linker namespaces, and `nativeLibraryDir` / `dlopen` isolation.
- Standard unrooted Android installations therefore use `depot.apk`, which bundles `libdepot` inside the APK.
- Cross-sandbox use of an externally distributed `libdepot.dpk` requires either a supported IPC / bound-service interface or a managed runtime environment that explicitly permits shared-library loading.

## License

`SPDX-License-Identifier: CC-BY-SA-4.0`
