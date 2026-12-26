# Artifact Verification Guide

Status: **draft (established decisions recorded; awaiting maintainer acceptance).**

Use the commands below to verify Depot release artifacts, checksums, Android APK signatures, and repository trust roots before installing or trusting them.

## 1. Verify SHA-256 Checksums

Download the artifact together with its `SHA256SUMS` file into the same directory, then verify:

**Linux:**

```bash
sha256sum -c SHA256SUMS
```

**macOS:**

```bash
shasum -a 256 -c SHA256SUMS
```

Do not use any artifact if a line reports `FAILED` or if the expected filename is missing.

## 2. Verify Detached Sigstore Signature (`cosign`)

When `SHA256SUMS.sig` and `SHA256SUMS.pem` are provided alongside `SHA256SUMS`, verify the keyless OIDC signature against the originating GitHub Actions workflow identity:

```bash
cosign verify-blob \
  --certificate SHA256SUMS.pem \
  --signature SHA256SUMS.sig \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github\.com/entropiee12/(depot|depot-cli|depot-sdk|noura)/\.github/workflows/' \
  SHA256SUMS
```

Replace the identity regular expression with the exact repository and workflow ref when pinning a specific release.

## 3. Verify Android APK Signature (`apksigner`)

Verify that the APK signature is valid under Android v2/v3 signing schemes and inspect the signing certificate SHA-256 digest:

```bash
apksigner verify --print-certs --verbose app-apk-release.apk
```

Confirm that the printed `Signer #1 certificate SHA-256 digest` matches the official fingerprint published for the release.

## 4. Pin TUF Root Metadata (`1.root.json`)

Each Depot repository uses its own TUF 1.0 trust root (`metadata/1.root.json`; see [trust.md](trust.md)). Compute and verify its SHA-256 fingerprint out of band before passing it to a client:

**Linux:**

```bash
sha256sum metadata/1.root.json
```

**macOS:**

```bash
shasum -a 256 metadata/1.root.json
```

Once pinned, Depot clients verify sequential root rotations (`N+1.root.json`), metadata expiration, rollback/freeze protection, and exact target lengths and SHA-256 digests automatically via `tough`. Never reuse one repository's `1.root.json` for another repository.

## License

`SPDX-License-Identifier: CC-BY-SA-4.0`
