# Security Policy

## Architectural Security Model

**BIGF Gate Compiler & Studio** (`index.html`) is a zero-dependency, client-side browser compiler and deterministic runtime gate simulator for the **Business Impact Governance Framework (BIGF v3.0)**.

- **Air-Gapped Client-Side Execution:** All canonicalization (RFC 8785 JCS), SHA-256 hashing (Web Crypto API), and policy boundary evaluations execute locally in the user's browser with zero server-side state or external telemetry.
- **Separation of Signing Keys:** Private Tier 0/1 Ed25519 signing keys are intentionally excluded from browser execution and remain isolated in offline HSM/TPM signing pipelines (`policy.bundle.sig`).
- **Fail-Closed Semantics:** Invalid bounds, malformed inputs, or unverified telemetry states resolve deterministically to `403_HALT` or `403_UNCERTAIN_QUARANTINED`.

## Reporting a Vulnerability

If you discover a security vulnerability in the compiler studio or generated policy artifacts, please report it responsibly via GitHub Issues or contact the maintainer directly.
