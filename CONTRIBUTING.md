# Contributing to OrientedCells

Thank you for your interest in strengthening exact mathematics and deterministic open-source tools.

Before opening an issue or pull request, please read our public operating boundaries in **[FEEDBACK_POLICY.md](https://github.com/oriented-cells/.github/blob/main/FEEDBACK_POLICY.md)**.

## Core Operating Principles

- **Published `AS-IS`, asynchronously:** All packages are maintained calmly without corporate staff, contractual SLAs, or guaranteed response windows.
- **Exact & deterministic standards:** Core tools target zero floating-point drift, zero hidden RNG (`0` RNG), and verifiable Lean 4 proofs (`0` `sorry`, `0` `native_decide`, pure standard axioms only).
- **No bespoke contract work:** Please do not open issues requesting custom feature consulting, paid priority SLAs, or roadmap control.

## Structured Issue Forms (Layer 0 Membrane)

Please select the matching structured template so automated Layer 1 triage can route your report cleanly:

1. **Reproducible Bug or Soundness Discrepancy:** [Bug / Soundness Form](https://github.com/oriented-cells/.github/issues/new?template=bug.yml)
2. **Public Ground-Truth Datasets, Benchmarks, or Scientific Critique:** [Empirical Feedback Form](https://github.com/oriented-cells/.github/issues/new?template=empirical.yml)
3. **Self-Serve `AS-IS` Commercial License, Grant, or Patronage Inquiry:** [License / Grant Inquiry Form](https://github.com/oriented-cells/.github/issues/new?template=license.yml)

## Pull Requests & Licensing

- **Small, focused, verifiable changes:** Every PR must include a deterministic verification check and pass the repository's existing automated test suite with zero warnings.
- **No AI-slop spam PRs:** Automated or unverified bulk PRs without clear technical justification are closed at Layer 1 triage.
- **Dual-License repositories (`AGPL-3.0 + Commercial AS-IS`):** Before a third-party pull request can be merged into a dual-licensed repository, the contributor must agree to the repository's Contributor License Agreement (CLA) so commercial `AS-IS` licensing remains legally clean.
- **Pure Open-Source repositories (`MIT` / `Apache-2.0`):** Contributions are accepted under the repository's existing OSI license (inbound = outbound).

## Security Reports

Please follow **[SECURITY.md](https://github.com/oriented-cells/.github/blob/main/SECURITY.md)** instead of posting exploit details publicly.
