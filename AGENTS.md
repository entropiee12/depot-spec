# AGENTS.md — depot-spec

Specifications are the contract. Changes here ripple into `depot-format`, `libdepot`, `depot-cli`, `depot-sdk`, and `depot`.

- Never mark a spec section "accepted" without explicit maintainer sign-off.
- Distinguish draft / proposed / accepted sections clearly.
- Every normative statement should be testable and have a fixture when fixtures are added.
- Do not weaken security requirements to make implementation easier; raise it instead.
- Changing the trust model, manifest schema, archive format, or distribution contract requires recording a decision in [DECISIONS.md](DECISIONS.md) and maintainer approval.
