# Package Lifecycle Operations

Status: **draft (established decisions recorded; awaiting maintainer acceptance).**

This document summarizes the expected behavior of package lifecycle operations across `libdepot`, `depot-cli`, and `depot`.

## Operations

| Operation | Behavior |
|---|---|
| `install` | Resolves dependencies via PubGrub, verifies target length and SHA-256 before extraction, enforces exclusive file ownership, stages files, records `explicit = true` for directly requested packages (and `explicit = false` for auto-installed dependencies), and commits state to SQLite. |
| `upgrade` | Upgrades installed packages to newer compatible versions while honoring holds/pinning, ABI constraints, and configuration preservation precedence (`user setting > package default > preserve`). |
| `downgrade` | Rejected by default. Allowed only when the caller explicitly sets downgrade permission (e.g., `downgrade_allowed = true`). |
| `remove` | Removes an installed package after checking reverse dependencies and holds/pinning. Preserves configuration files according to the preservation precedence policy. |
| `autoremove` | Identifies and removes orphaned auto-installed packages (`explicit = false`) that are no longer required by any explicitly installed or held package. Existing migrated records default to `explicit = true` so upgrades never trigger unexpected removals. |
| `clean` | Removes stale temporary files and cached downloads strictly inside the configured Depot cache/state directory and reports reclaimed bytes. |
| `--dry-run` | Computes and prints the resolved transaction plan (installs, upgrades, removals, conflicts, disk impact) without modifying installed files or SQLite state. |
| `cancel` | Cooperative cancellation checked at safe operation boundaries; leaves the system recoverable with no partial unjournaled writes. |
| `recover` | Replays or rolls back interrupted transactions from the SQLite transaction journal, restoring backed-up files and verifying database integrity (`PRAGMA integrity_check`). |

## Guarantees and Boundaries

- **Idempotency**: Running `recover` or `verify` repeatedly on a clean state must succeed without mutating installed packages.
- **Fail-closed**: Signature, expiration, rollback, freeze, length, SHA-256, ABI, ownership, or disk-space check failures abort the operation before mutating installed files.
- **Platform boundary**: Android `PackageInstaller` sessions require platform user confirmation and are not globally atomic with Depot's SQLite journal; see [distribution.md](distribution.md).

## License

`SPDX-License-Identifier: CC-BY-SA-4.0`
