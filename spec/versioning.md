# Versioning and ABI Compatibility

Status: **draft (established decisions recorded; awaiting maintainer acceptance).**

## Package Versions

- All Depot packages use **Semantic Versioning 2.0.0** (`MAJOR.MINOR.PATCH[-PRERELEASE][+BUILD]`).
- Dependency resolution uses **PubGrub** with SemVer version requirement ranges.

## Target Architectures

Initial supported architectures (see full mapping table in [distribution.md](distribution.md)):
- `arm64` (Android ABI `arm64-v8a`, Rust target `aarch64-linux-android`)
- `x86_64` (Android ABI `x86_64`, Rust target `x86_64-linux-android`)

## ABI Compatibility Constraints

- Native shared libraries distributed as `.dpk` packages (such as `libdepot.dpk`) declare an explicit ABI identifier/version.
- Consumers distributed as `.dpk` packages (such as `depot.dpk` and `depot-cli.dpk`) must declare explicit version and ABI compatibility constraints on their native shared-library dependencies.
- Clients and resolvers must reject upgrades or installations that violate declared ABI constraints.
