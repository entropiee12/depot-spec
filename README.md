# depot-spec

Authoritative specifications for Depot package and repository formats.

## Specifications

| Document | Scope | Status |
|---|---|---|
| [spec/dpk-format.md](spec/dpk-format.md) | `.dpk` archive container and determinism | draft |
| [spec/manifest.md](spec/manifest.md) | `depot.toml` schema, metadata, and relations | draft |
| [spec/repository.md](spec/repository.md) | Repository layout, priorities, F-Droid v2 interop, and SQLite state | draft |
| [spec/lifecycle.md](spec/lifecycle.md) | Package lifecycle operations, autoremove, cache cleanup, and recovery | draft |
| [spec/trust.md](spec/trust.md) | Repository trust model (TUF 1.0 / `tough`, Ed25519, SHA-256) | draft |
| [spec/versioning.md](spec/versioning.md) | SemVer 2.0.0 and ABI compatibility constraints | draft |
| [spec/distribution.md](spec/distribution.md) | APK/DPK distribution model and component boundaries | draft |
| [spec/native-dpk-compatibility.md](spec/native-dpk-compatibility.md) | Native DPK dependency, ABI, ownership, and sandbox contract | draft |
| [spec/verification.md](spec/verification.md) | Checksum, Sigstore, APK signature, and TUF root verification | draft |

Decisions are tracked in [DECISIONS.md](DECISIONS.md). No specification is final until accepted by maintainer sign-off.

## Repositories

| Repository | Role | License |
|---|---|---|
| [depot](https://github.com/entropiee12/depot) | Android GUI application and JNI bridge | `GPL-3.0-or-later` |
| [libdepot](https://github.com/entropiee12/libdepot) | Core package-management engine | `GPL-3.0-or-later` |
| [depot-cli](https://github.com/entropiee12/depot-cli) | Command-line client | `GPL-3.0-or-later` |
| [depot-sdk](https://github.com/entropiee12/depot-sdk) | Package authoring, validation, and repo-indexing tools | `Apache-2.0` |
| [depot-format](https://github.com/entropiee12/depot-format) | Shared archive, manifest, and format library | `Apache-2.0` |
| [depot-spec](https://github.com/entropiee12/depot-spec) | Public format and protocol specifications | `CC-BY-SA-4.0` |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and run the checks in `.github/workflows/ci.yml` before opening a pull request.

## License

`SPDX-License-Identifier: CC-BY-SA-4.0` — see [LICENSE](LICENSE).
