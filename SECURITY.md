# Security Policy

## Scope & Asynchronous Maintenance (`AS-IS`)

All repositories published under this organization are maintained independently and asynchronously (`AS-IS`, with **no 24/7 on-call coverage and no contractual SLA**). We still take genuine security vulnerabilities, supply-chain integrity issues, and formal soundness flaws seriously and review verified reports calmly in priority batches.

## How to Report a Vulnerability

1. **Preferred (private on GitHub):** Use **GitHub Private Vulnerability Reporting** (*Security -> Advisories -> Report a vulnerability*) on the affected repository whenever enabled.
2. **Project contact channel:** If private advisories are unavailable for a repository, send a concise technical report to `oriented.cells@gmail.com` (or open a non-confidential pointer via the structured [Bug / Soundness Form](https://github.com/oriented-cells/.github/issues/new?template=bug.yml) without publishing exploit secrets).

## What to Include

- Exact repository name and release tag or commit hash.
- Exact Python / Lean 4 version and operating system.
- Minimal deterministic reproduction steps and observed impact.
- Proof-of-concept input (public-safe or privately attached via GitHub Security Advisory).

## Out of Scope

- Automated scanner noise without a concrete reproducible impact.
- Requests for custom hardening, bespoke audits, or guaranteed response timelines (SLAs).
- Theoretical attacks requiring arbitrary local code execution on an already compromised machine.

Thank you for helping keep our open proofs and tools trustworthy.
