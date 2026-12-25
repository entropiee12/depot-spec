# Repository Trust

Status: **draft (established decisions recorded; awaiting maintainer acceptance).**

## Model

Depot uses **The Update Framework (TUF) 1.0**, verified in Rust via **`tough` (`0.24+`)**.

- **Canonical serialization**: OLPC Canonical JSON (`cjson` — sorted keys, compact UTF-8 JSON without extraneous whitespace).
- **Spec version**: `spec_version: "1.0.0"`.
- **Signatures**: Ed25519 (`scheme: "ed25519"`, `keyval: { "public": "<hex>" }`, `keyid = sha256(cjson(key_obj))`).
- **Expiration format**: RFC-3339 UTC timestamp (`expires`).
- **Artifact hashing**: SHA-256.
- **Transport**: HTTPS (`https://`) for remote repositories and local filesystem (`file://`) for local/offline repositories and isolated testing.

No custom cryptographic primitives are introduced.

## Metadata Layout

```text
metadata/1.root.json        initial signed root metadata
metadata/2.root.json        subsequent rotated root metadata (sequential)
metadata/timestamp.json     signed timestamp metadata
metadata/snapshot.json      signed snapshot metadata
metadata/targets.json       signed targets metadata (lengths + SHA-256 hashes)
targets/packages/*.dpk      verified package artifacts
```

## Verification Pipeline and `tough` Interoperability

Clients must perform full TUF verification using `tough` for every repository:

1. **Repo-specific trust**: Each configured repository has its own pinned initial root metadata (`root.json`) and its own rollback/freeze datastore. Trust or version state for one repository must never be reused for another.
2. **Sequential root key rotation**:
   - Start from the trusted root version `N`.
   - Fetch `N+1.root.json` sequentially until no newer root version exists.
   - Verify `N+1.root.json` satisfies **both** the threshold of trusted version `N` and its own new threshold before promoting version `N+1` as trusted.
   - Persist the promoted root metadata atomically in the repository datastore.
   - Never skip intermediate root versions.
3. **Timestamp verification**: Validate `timestamp.json` signature against current trusted root keys, enforce version monotonicity, and verify `expires` has not passed.
4. **Snapshot verification**: Validate `snapshot.json` signature, version monotonicity, expiration, and exact byte length and SHA-256 hash referenced by `timestamp.json`.
5. **Targets verification**: Validate `targets.json` signature, version monotonicity, expiration, and exact byte length and SHA-256 hash referenced by `snapshot.json`.
6. **Expiration, rollback, and freeze protection**: Reject expired metadata, older version numbers than previously accepted (rollback), and stale metadata beyond expiration (freeze).
7. **Artifact hash and length verification**: Verify both exact byte length and SHA-256 digest of every downloaded index and `.dpk` package against verified TUF targets metadata before extraction or installation.

## No Silent Downgrade

- Clients must **refuse** to silently downgrade a verified repository to unsigned, unverified, plaintext HTTP (`http://`), or stale metadata.
- Transport errors, expired metadata, signature failures, hash mismatches, and length mismatches must fail closed with an explicit error.

## Trust Boundaries

A valid signature proves authenticity relative to a trusted key; it does **not** prove that a package is harmless or bug-free. Clients must still enforce safe archive extraction, file ownership checks, and platform security boundaries.
