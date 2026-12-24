# Repository trust — proposed, unresolved

Status: **proposal, not accepted.**

Requirements established so far:
- Initial trust establishment (fingerprint pinning / out-of-band).
- Key rotation and revocation without bricking clients.
- Metadata expiration and replay protection (snapshot/timestamp-style).
- Downgrade protection.
- Consistent snapshots across index and packages.
- Package hash verification independent of signature checks.
- Signatures: Ed25519. Hashing: SHA-256.

Candidate designs: TUF (The Update Framework), or a reduced TUF-like profile.
We explicitly do not invent primitives. Decision required before Milestone 4.

A valid signature proves authenticity relative to a trusted key; it does NOT prove
the package is harmless.
