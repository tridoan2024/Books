# Appendix D: Production Security Checklists

> **Part:** Appendices
> **Purpose:** Actionable, audit-ready engineering checklists across seven production domains (AuthN / NIST SP 800-63-4, JWT & OAuth 2.1, TLS & PQC Migration, Cloud IAM & Zero Trust, API & Business Logic, Supply Chain & EU CRA, and LLM / Agentic AI).

---

Checklists never replace threat modeling (Chapter 2) or architectural design (Chapter 1), but high-performing engineering teams use explicit **release-gate checklists** to verify that invariants have not drifted silently under feature velocity. Every item below links directly to its governing chapter and verification evidence.

---

## D.1 Authentication & Digital Identity (NIST SP 800-63-4 — Chapter 9)

- [ ] **Phishing-Resistant Primary / Admin Auth (AAL3 / AAL2+):** Enforce FIDO2/WebAuthn hardware-bound security keys (or enterprise passkeys with device-bound attestation) for all privileged, engineering, CI/CD, and production-console accounts; remove SMS OTP and voice fallback for privileged roles (Sec. 9.3.2).
- [ ] **Exact Origin Binding:** Verify `clientDataJSON.origin` and `rpIdHash` strictly against allowlisted production HTTPS origins in server-side WebAuthn verifiers; never disable RP ID checks in production (Sec. 9.3.2).
- [ ] **Memory-Hard Password Hashing:** Store legacy passwords exclusively with **Argon2id** (minimum OWASP baseline, e.g., $m \ge 19\text{ MiB}$, $t \ge 2$, $p=1$ or $m \ge 46\text{ MiB}$, $t=1$, tuned per server benchmark) with per-user 128-bit CSPRNG salts and optional KMS-backed HMAC pepper (Sec. 9.2.1–9.2.2).
- [ ] **Pre-Hash & Truncation Safety:** When supporting bcrypt during migration, guard against bcrypt's 72-byte silent truncation (or migrate transparently on login to Argon2id); never expose raw password lengths or timing side channels (Sec. 9.2.2).
- [ ] **Breached-Password & Stuffing Defense:** Screen new/reset passwords against k-anonymity breached-password corpora (HIBP range API); enforce multi-bucket rate limiting (IP, subnet, account, device) without enabling trivial account-lockout DoS (Sec. 9.2.3).
- [ ] **Hardened Account Recovery & Helpdesk Controls:** Require out-of-band verification, multi-party approval, or cooldown windows for MFA resets; never allow helpdesk staff to bypass MFA via knowledge-based questions alone (Sec. 9.3.3, 9.4.1).
- [ ] **SP 800-63-4 Proofing & Media Integrity:** Where IAL2/IAL3 identity proofing applies, protect liveness/document capture pipelines against deepfake and camera-injection attacks and avoid forced arbitrary password-rotation calendars (Sec. 9.1.2).

---

## D.2 Sessions, Tokens, JWT & OAuth 2.1 / OIDC (Chapters 10–11)

- [ ] **Session Cookie Hardening:** Issue stateful session cookies with `HttpOnly`, `Secure`, `SameSite=Lax` (or `Strict`), `__Host-` prefix (`Path=/`, no `Domain`), and $\ge 128$ bits of CSPRNG entropy; store only the cryptographic hash of session IDs server-side (Sec. 10.1.1–10.1.2).
- [ ] **Session Lifecycle Invariants:** Regenerate session IDs unconditionally on login, privilege elevation, and MFA step-up; enforce both idle and absolute timeouts and revoke server-side sessions on logout and password change (Sec. 10.1.3).
- [ ] **JWT Strict Verification:** Pin a server-side allowlist of asymmetric algorithms (`EdDSA`, `ES256`, `RS256`—never `"none"` and never derived from the token's `alg` header); pin `iss`, `aud`, `exp`, `nbf` (bounded clock skew $\le 60\text{ s}$); reject untrusted `jku`, `x5u`, `jwk`, or path-traversal `kid` headers (Sec. 10.2.1–10.2.2).
- [ ] **Sender-Constrained Tokens & Refresh Rotation:** Prefer short-lived access tokens ($\le 5$–$15\text{ min}$) paired with rotating refresh tokens with reuse detection (revoking the entire token family on replay); bind high-value/FAPI tokens with **DPoP (RFC 9449)** or **mTLS (RFC 8705)** (Sec. 10.2.3, 10.3.2).
- [ ] **OAuth 2.1 Compliance:** Enforce **PKCE (`S256`)** for all clients (confidential and public); forbid Implicit (`response_type=token`) and Resource Owner Password Credentials grants; require exact byte-for-byte redirect URI matching (Sec. 11.1.1).
- [ ] **Federation Mix-Up & CSRF Prevention:** Enforce cryptographic `state` and OIDC `nonce` binding, validate `iss` parameter in authorization responses (RFC 9207) in multi-IdP clients, verify `email_verified: true` before account linking, and use **PAR (RFC 9126)** for sensitive flows (Sec. 11.1.3, 11.2.1, 11.3.1).
- [ ] **SAML XML Hardening:** Disable DTD/external entity parsing before signature verification, verify signatures over canonicalized XML with strict single-root/assertion position checks (blocking XSW1–XSW8 and comment truncation), and enforce assertion ID replay caches (Sec. 11.2.2).

---

## D.3 Applied Cryptography, TLS 1.3 & Post-Quantum Readiness (Chapters 5–8)

- [ ] **AEAD Only:** Use `AES-256-GCM`, `ChaCha20-Poly1305`, or nonce-misuse-resistant `AES-256-GCM-SIV` via high-level libraries (`Google Tink`, `libsodium`, `cryptography` AEAD); forbid raw ECB, unauthenticated CBC/CTR, RC4, 3DES, MD5, and SHA-1 (Sec. 5.1, 5.3.3).
- [ ] **Nonce & Key Discipline:** Guarantee unique nonces per $(K, N)$ pair (never exceed $2^{32}$ random 96-bit GCM invocations per key); derive purpose-separated subkeys with **HKDF** and explicit domain-separation `info` strings; verify MACs/HMACs only with constant-time `hmac.compare_digest` (Sec. 5.2.2–5.2.3).
- [ ] **Asymmetric Hygiene:** Use `Ed25519` or `ECDSA P-256` with RFC 6979 deterministic nonces (or `RSA-PSS` / `RSA-OAEP` $\ge 2048$-bit only for legacy compatibility); use `X25519` for key agreement; protect private keys in Cloud KMS/HSMs with envelope encryption (KEK/DEK) and automatic rotation (Sec. 6.1, 6.3).
- [ ] **TLS 1.3 & Certificate Validation:** Restrict servers to TLS 1.3 (and TLS 1.2 AEAD PFS suites only where required by legacy clients); enforce full X.509 chain, SAN hostname, EKU, and expiration checks in *every* client library (`InsecureSkipVerify=false`); disable 0-RTT on non-idempotent endpoints (Sec. 7.1, 7.3.2).
- [ ] **PQC Migration & CBOM (NIST IR 8547 / CNSA 2.0):** Maintain an automated Cryptographic Bill of Materials (CBOM); enable hybrid **X25519MLKEM768** on public TLS 1.3 ingress/egress protecting HNDL-exposed data; plan ML-DSA (FIPS 204) / SLH-DSA (FIPS 205) certificate/signing rollout ahead of 2030/2035 deprecation cutoffs (Sec. 8.1–8.2).

---

## D.4 Zero Trust, Cloud IAM & Infrastructure Hardening (Chapters 12–14, 16–18)

- [ ] **Eliminate Standing Admin & Static Cloud Keys:** Replace static IAM access keys and CI service-account JSON keys with short-lived **OIDC federation** and **SPIFFE/SPIRE** workload identities; enforce just-in-time (JIT) elevation for human production access (Sec. 13.2–13.3).
- [ ] **Sever IAM Privilege-Escalation Graphs:** Audit `iam:PassRole`, `sts:AssumeRole`, GCP service-account impersonation, and Azure RBAC graphs continuously; require `aws:SourceAccount`/`ExternalId` on cross-account trusts; enforce org-level SCP/Org-Policy guardrails (Sec. 13.2.2–13.2.3).
- [ ] **Secrets Hygiene:** Store database/API secrets in Vault or Cloud Secrets Manager with dynamic short-lived leases where supported; enforce pre-commit and Git push protection (`Gitleaks`/`TruffleHog`) (Sec. 13.3.2–13.3.3).
- [ ] **Container, Kernel & Sandbox Isolation:** Run production containers as non-root UIDs with `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, dropped capabilities (`drop: ["ALL"]`), Pod Security Admission `restricted`, and seccomp/AppArmor/Landlock; isolate untrusted multi-tenant code execution inside **Firecracker microVMs** or **gVisor** (Sec. 14.1–14.2, 18.2.2).
- [ ] **Default-Deny Cloud & K8s Networking:** Restrict IMDS to **IMDSv2** (`HttpTokens=required`, hop limit `1`); isolate internal traffic with VPC PrivateLink, default-deny Kubernetes `NetworkPolicy` (L3–L7 via Cilium/mTLS), and egress allowlist proxies (Sec. 18.1–18.2, 22.1).
- [ ] **Hardware Attestation (Where Confidential Compute Applies):** Require TPM 2.0 measured boot and RATS remote-attestation quotes (TDX/SEV-SNP/Nitro) before KMS Secure Key Release (SKR); guard against persistent-storage rollback via monotonic counters (Sec. 16.1–16.2).

---

## D.5 Web, API, Injection & Server-Side Boundary Controls (Chapters 20–24)

- [ ] **Authorization on Every Object & Function (A01:2025 / API1 / API5):** Enforce tenant and owner predicates inside repository/DB layers (e.g., PostgreSQL Row-Level Security) on *every* query—never rely on unguessable UUIDs alone; enforce default-deny route policies and explicit Pydantic/DTO schemas (blocking mass assignment) (Sec. 23.1).
- [ ] **Concurrency & Fail-Closed Logic (A10:2025):** Protect balance/quota/coupon mutations against HTTP/2 single-packet race attacks using atomic SQL updates, `SELECT ... FOR UPDATE`, and unique idempotency keys; ensure auth/policy middleware fails closed (`403`/`503`) on errors and timeouts (Sec. 1.2.2, 23.3).
- [ ] **Injection Elimination (A05:2025):** Enforce parameterized SQL/ORM bindings (allowlist dynamic column/sort names), `subprocess.run(..., shell=False)`, context-aware output encoding, **Strict CSP** (`'nonce-...' 'strict-dynamic'`), and **Trusted Types** on DOM sinks; ban dangerous sinks via Semgrep CI rules (Sec. 21.1–21.3, 24.3).
- [ ] **Browser Boundary Protection:** Validate CORS origins against an exact static allowlist (never reflect arbitrary `Origin` with credentials or trust `null`); enforce `Sec-Fetch-Site` + anti-CSRF tokens; set `frame-ancestors 'none'` and `Cross-Origin-Opener-Policy: same-origin`; run end-to-end HTTP/2 without HTTP/1.1 downgrade smuggling (Sec. 20.1–20.3).
- [ ] **SSRF & Integrity Defenses (A01 / A08:2025):** Route outbound user-triggered fetches through an isolated egress proxy that resolves DNS once, blocks RFC 1918 / loopback / `169.254.0.0/16` / IPv6-mapped ranges, disables unsafe redirects, and connects directly to the pinned IP; forbid `pickle`/polymorphic deserialization and disable XML DTDs/external entities (Sec. 22.1–22.2).
- [ ] **API Surface & GraphQL Limits:** Inventory and retire shadow/zombie `v1` endpoints; enforce query depth, complexity cost, alias limits, and field-level authZ on GraphQL; enforce pagination and payload caps on REST/gRPC/WebSockets (Sec. 23.2).

---

## D.6 Software Supply Chain, CI/CD & EU CRA Readiness (Chapters 25–26, 32–33)

- [ ] **Dependency & Registry Hygiene:** Pin exact cryptographic hashes in lockfiles (`pip --require-hashes`, `npm ci`, `Cargo.lock`); configure private proxy caching with quarantine delays to block dependency confusion and typosquatting; audit install hooks (Sec. 25.1, 25.3.3).
- [ ] **CI/CD Pipeline Isolation (Tier-0):** Pin third-party GitHub Actions / CI plugins to immutable **40-character commit SHAs**; never trigger privileged writes from untrusted fork PRs via `pull_request_target`; avoid interpolating untrusted event strings (`github.event.issue.title`) directly into shell commands (Sec. 26.1).
- [ ] **Ephemeral Runners & Binary Authorization:** Execute CI builds on ephemeral single-use runners with egress allowlisting; generate **SLSA Build L3** provenance attestations and **CycloneDX/SPDX SBOMs** in CI; sign images/artifacts with **Sigstore Cosign** and enforce signature verification at K8s/cloud admission (Sec. 25.2–25.3, 26.2–26.3).
- [ ] **Risk-Based Vuln Triage & EU CRA Timeline:** Triage vulnerabilities using **CISA KEV + EPSS + VEX reachability** rather than raw CVSS counts; prepare 24-hour early-warning / 72-hour notification workflows for actively exploited vulnerabilities (EU CRA Sep 2026) and SBOM/5-year support processes (EU CRA Dec 2027) (Sec. 25.3.2, 32.1, 33.1.2).

---

## D.7 Machine Learning, LLM & Agentic AI Security (Chapters 27–29)

- [ ] **Model Weight & Pipeline Provenance (LLM03 / ASI04):** Ban `.pkl` / `.pt` pickle checkpoints in favor of `safetensors`; sign models and datasets with Sigstore and verify hashes prior to loading; isolate training/evaluation datasets against split-view/expired-domain poisoning (Sec. 27.2.3).
- [ ] **Treat Prompts & Retrieved Content as Untrusted Data (LLM01 / ASI01):** Never place secrets, authorization checks, or trust boundaries inside system prompts (LLM07); assume indirect prompt injection will occur in external emails, PDFs, web pages, and logs (Sec. 28.1, 29.1.1).
- [ ] **Capability Isolation & Deterministic PEP (LLM06 / ASI02–ASI03):** Enforce per-user OAuth delegation and deterministic policy gates outside the LLM for every tool call; restrict tool parameters (allowlisted URLs, file paths, row caps); require explicit human-in-the-loop (HITL) approval bound to exact arguments for irreversible side effects (Sec. 28.3).
- [ ] **Authorization-Preserving RAG & Memory Provenance (LLM08 / ASI06):** Evaluate document ACL filters *inside* the vector database query before retrieval; isolate long-term agent memory per tenant and user, tag write provenance, and block untrusted external passages from writing standing behavioral instructions (Sec. 28.2).
- [ ] **Sandboxed Execution & Egress Controls (ASI05 / LLM05 / LLM10):** Run all LLM-generated code inside Firecracker/gVisor sandboxes with zero ambient cloud credentials and default-deny egress; validate LLM outputs against strict JSON schemas and sanitize HTML/SQL/shell downstream; enforce per-session token, tool-call, and cost budgets (Sec. 28.1.3, 28.3.3).
- [ ] **Monitoring, Red-Teaming & Kill Switches (ASI08–ASI10):** Assign distinct first-class identities to agents, log every tool invocation and inter-agent (A2A) message with correlation IDs, maintain a tested instant credential-revocation kill switch, and run continuous automated injection/exfiltration regression suites before deployment (Sec. 28.3–28.4).
