# depot-spec

Authoritative specifications for Depot package and repository formats.

## Specifications

| Document | Scope | Status |
|---|---|---|
| [spec/dpk-format.md](spec/dpk-format.md) | `.dpk` archive container and determinism | draft (decisions recorded) |
| [spec/manifest.md](spec/manifest.md) | `depot.toml` manifest schema and package metadata | draft (decisions recorded) |
| [spec/repository.md](spec/repository.md) | Repository layout, priorities, indexing, and transactions | draft (decisions recorded) |
| [spec/trust.md](spec/trust.md) | Repository trust model (TUF / `tough`, Ed25519, SHA-256) | draft (decisions recorded) |
| [spec/versioning.md](spec/versioning.md) | SemVer 2.0.0 and ABI compatibility constraints | draft (decisions recorded) |
| [spec/distribution.md](spec/distribution.md) | Distribution model, artifact layout, and component boundaries | draft (decisions recorded) |
| [spec/verification.md](spec/verification.md) | End-user checksum, signature, APK, and TUF root verification | draft (decisions recorded) |

Design decisions and their status are tracked in [DECISIONS.md](DECISIONS.md).
Nothing here is final until marked accepted by maintainer sign-off.

## Related Repositories

| Repository | Role | License |
|---|---|---|
| [depot](https://github.com/entropiee12/depot) | Android GUI application and frontend Rust bridge | `GPL-3.0-or-later` |
| [libdepot](https://github.com/entropiee12/libdepot) | Core package-management engine | `GPL-3.0-or-later` |
| [depot-cli](https://github.com/entropiee12/depot-cli) | Command-line client | `GPL-3.0-or-later` |
| [depot-sdk](https://github.com/entropiee12/depot-sdk) | Authoring, validation, and repository-indexing tools | `Apache-2.0` |
| [depot-format](https://github.com/entropiee12/depot-format) | Shared archive, manifest, and package-format library | `Apache-2.0` |
| [depot-spec](https://github.com/entropiee12/depot-spec) | Public format and protocol specifications | `CC-BY-SA-4.0` |

## Reading and Contributing

1. Read the relevant specification in `spec/` and decision records in [DECISIONS.md](DECISIONS.md).
2. Follow [CONTRIBUTING.md](CONTRIBUTING.md) for branch naming, commit style, and pull requests.
3. Run the local documentation checks from `.github/workflows/ci.yml` before submitting changes.

## License

`SPDX-License-Identifier: CC-BY-SA-4.0`

Specifications and documentation in this repository are licensed under the
[Creative Commons Attribution-ShareAlike 4.0 International License](LICENSE).
