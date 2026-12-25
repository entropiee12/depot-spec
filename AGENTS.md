# AGENTS.md — depot-spec

Specifications are the contract. Changes here ripple into libdepot, depot-cli, depot-sdk.

- Never mark a spec section "accepted" without explicit maintainer sign-off.
- Distinguish draft / proposed / accepted sections clearly.
- Every normative statement should be testable and have a fixture in `fixtures/`.
- Do not weaken security requirements to make implementation easier; raise it instead.
- Changing the trust model, manifest schema, or archive format requires a design decision recorded with the change (see DECISIONS.md) and maintainer approval.
