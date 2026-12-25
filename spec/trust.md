# Repository Trust

Status: **draft (established decisions recorded; awaiting maintainer acceptance).**

## Model

Depot uses **The Update Framework (TUF)**, implemented in Rust via **`tough`**.

- **Signatures**: Ed25519.
- **Package hashing**: SHA-256.

## Required Properties

- Initial trust establishment via pinned root metadata / out-of-band fingerprint.
- Key rotation and revocation without bricking clients.
- Metadata expiration and replay protection (`timestamp` and `snapshot` roles).
- Downgrade protection against older signed metadata.
- Consistent snapshots across repository metadata, index, and package artifacts.
- Package SHA-256 verification performed independently after download before extraction or installation.

## Trust Boundaries

A valid signature proves authenticity relative to a trusted key; it does **not** prove that a package is harmless or bug-free. Clients must still enforce safe archive extraction, file ownership checks, and platform security boundaries.
