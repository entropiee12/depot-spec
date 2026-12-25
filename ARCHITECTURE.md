# Architecture

`depot-spec` contains specifications and documentation only. It has no runtime code.

## Shared Library Architecture

- `depot-format` (`Apache-2.0`) defines shared archive, manifest, and package-format types.
- `libdepot` (`GPL-3.0-or-later`) depends on `depot-format` and implements repository verification, dependency resolution, SQLite state, and transactions.
- `depot-sdk` (`Apache-2.0`) depends on `depot-format` only (no dependency on `libdepot`).
- `depot` (`GPL-3.0-or-later`) and `depot-cli` (`GPL-3.0-or-later`) depend on `libdepot`.

## Change Control

Specification changes land via pull request with a summary of normative impact and a corresponding entry in [DECISIONS.md](DECISIONS.md).
