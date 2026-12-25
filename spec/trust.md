# Repository Trust

Status: **draft (established decisions recorded; awaiting maintainer acceptance).**

## Model

Depot uses **The Update Framework (TUF)**, implemented in Rust via **`tough`**.

- **Signatures**: Ed25519.
- **Artifact hashing**: SHA-256.
- **Transport**: HTTPS (`https://`) for remote repositories and local filesystem (`file://`) for local/offline repositories and isolated testing.

No custom cryptographic primitives are introduced.

## Verification Pipeline

Clients must perform full TUF verification using `tough` for every repository:

1. **Repo-specific trust**: Each configured repository has its own pinned initial root metadata (`root.json`). Trust for one repository must never be reused for another.
2. **Root key rotation**: Clients must validate sequential root metadata updates (`N+1.root.json`) signed by both old and new thresholds before advancing the trusted root.
3. **Timestamp verification**: Validate `timestamp.json` signature, version monotonicity, and expiration.
4. **Snapshot verification**: Validate `snapshot.json` signature, version monotonicity, expiration, and hashes/lengths referenced by `timestamp.json`.
5. **Targets verification**: Validate `targets.json` signature, version monotonicity, expiration, and hashes/lengths referenced by `snapshot.json`.
6. **Expiration, rollback, and freeze protection**: Reject expired metadata, older version numbers than previously accepted (rollback), and stale metadata beyond expiration (freeze).
7. **Artifact hash and length verification**: Verify both exact byte length and SHA-256 digest of every downloaded index and `.dpk` package against verified TUF targets metadata before extraction or installation.

## No Silent Downgrade

- Clients must **refuse** to silently downgrade a verified repository to unsigned, unverified, or stale metadata.
- Transport errors, expired metadata, signature failures, hash mismatches, and length mismatches must fail closed with an explicit error.

## Trust Boundaries

A valid signature proves authenticity relative to a trusted key; it does **not** prove that a package is harmless or bug-free. Clients must still enforce safe archive extraction, file ownership checks, and platform security boundaries.
