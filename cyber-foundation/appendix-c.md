# Appendix C: Standards & Framework Crosswalk

> **Part:** Appendices
> **Purpose:** Unified control-to-engineering mapping across CyBOK v1.1, NIST CSF 2.0, NIST SP 800-53 Rev. 5, ISO/IEC 27001:2022 Annex A, MITRE ATT&CK / ATLAS, CWE, and OWASP 2025/2026 suites.

---

Engineering teams rarely fail because they lack compliance standards; they fail because auditors map controls by narrative PDFs while engineers build systems from code, configs, and telemetry. This appendix translates the book's 33 chapters into a concrete **"engineer once, evidence many"** control matrix connecting global governance taxonomies (Chapter 4, Chapter 33) directly to technical enforcement mechanisms and telemetry evidence.

---

## C.1 Unified Control Mapping Matrix ("Test Once, Comply Many")

Notice how a single well-engineered technical control satisfies overlapping requirements across NIST CSF 2.0, SP 800-53 Rev. 5, ISO/IEC 27001:2022, CIS Controls v8.1, OWASP Top 10:2025, and CyBOK v1.1:

| Engineering Control Domain | Book Chapter(s) | NIST CSF 2.0 | NIST SP 800-53 Rev. 5 | ISO/IEC 27001:2022 Annex A | OWASP 2025 / AI Alignment | Automated Evidence Artifact |
|---|---|---|---|---|---|---|
| **Threat Modeling & Risk Register** | Ch. 2, 4 | GV.RM, ID.RA | RA-3, PL-2, SA-15 | A.5.7, A.8.25 | A06:2025 | Git-versioned `pytm` / Threagile YAML + PR threat diff + FAIR simulation JSON |
| **Phishing-Resistant Workforce Auth (FIDO2)** | Ch. 9 | PR.AA-01, PR.AA-03 | IA-2(1), IA-2(6), IA-5 | A.5.17, A.8.5 | A07:2025, API2:2023 | IdP WebAuthn enrollment telemetry + AAL3 policy enforcement logs |
| **Sender-Constrained Tokens & Short-Lived Sessions** | Ch. 10, 11 | PR.AA-03, PR.DS-02 | IA-5, SC-23, AC-12 | A.8.5, A.8.24 | A07:2025, API2:2023 | OAuth 2.1 + PAR + DPoP (`cnf.jkt`) verification logs; refresh-reuse alerts |
| **Fine-Grained AuthZ & Tenant Isolation (ReBAC/RLS)** | Ch. 12, 23 | PR.AA-05, PR.DS-01 | AC-3, AC-4, AC-6 | A.5.15, A.8.3 | A01:2025, API1/5:2023 | Cedar/OPA policy decision logs + CI cross-tenant BOLA integration suite |
| **Workload Identity & Ephemeral Secrets (SPIFFE/OIDC)** | Ch. 13, 26 | PR.AA-01, PR.DS-01 | IA-3, IA-5, SC-12 | A.5.17, A.8.24 | A02:2025, A07:2025 | SPIRE SVID audit + CloudTrail OIDC `AssumeRoleWithWebIdentity` + Gitleaks zero-secret pass |
| **AEAD Encryption & Hybrid PQC Transport** | Ch. 5, 6, 7, 8 | PR.DS-01, PR.DS-02 | SC-8, SC-12, SC-13 | A.8.24 | A04:2025 | CBOM inventory + TLS 1.3 / `X25519MLKEM768` handshake probe + KMS rotation audit |
| **OS Sandboxing, Memory Safety & Fuzzing** | Ch. 14, 15 | PR.PS-01, PR.PS-04 | SI-7, SI-16, SA-11 | A.8.26, A.8.28 | A06:2025, ASI05 | Seccomp/Landlock profile + ASan/OSS-Fuzz continuous coverage + Rust crate audit |
| **Measured Boot & Hardware Attestation** | Ch. 16, 19 | PR.PS-05, ID.AM-01 | SI-7(1), IA-3, SA-12 | A.8.9, A.8.20 | A08:2025 | Verified TPM 2.0 / SEV-SNP / TDX RATS attestation quotes in KMS SKR log |
| **Network Segmentation & Encrypted Overlays** | Ch. 17, 18 | PR.IR-01, PR.IR-02 | SC-7, AC-4 | A.8.20, A.8.22 | A02:2025, A01:2025 | Cilium/K8s default-deny `NetworkPolicy` + RPKI ROA/ROV + WireGuard peer configs |
| **SSRF / Parser / Deserialization Hardening** | Ch. 20, 21, 22 | PR.PS-06, PR.DS | SI-10, SC-18 | A.8.26, A.8.28 | A01:2025, A05:2025, A08:2025 | Strict CSP + Semgrep taint gate + pinned-IP egress proxy logs |
| **SBOM, SLSA L3 & Signed Artifacts (Sigstore)** | Ch. 25, 26 | GV.SC-03, PR.DS-06 | SR-3, SR-4, SA-10 | A.5.19, A.5.21, A.8.32 | A03:2025, LLM03:2025, ASI04 | CycloneDX JSON + VEX attestations + Rekor inclusion proof + Kyverno admission logs |
| **LLM & Agentic Containment (Capability & RAG ACLs)** | Ch. 27, 28 | GV.RM, PR.AA, DE.CM | AC-3, SI-10, AU-12 | A.8.26, A.5.15 | LLM01–LLM10:2025, ASI01–ASI10 | Per-user RAG ACL filter tests + MCP pinned manifest + 40-case red-team regression |
| **Differential Privacy & Data Minimization** | Ch. 29 | PR.DS-05 | PM-25, PT-2, SI-12 | A.5.34, A.8.11 | LLM02:2025 | Privacy budget ledger ($\epsilon, \delta$) + schema TTL deletion proofs |
| **Detection-as-Code & Immutable Recovery** | Ch. 30, 31, 32 | DE.CM, RS.MA, RC.RP | AU-6, IR-4, CP-9, RA-5 | A.5.24–A.5.28, A.8.13, A.8.16 | A09:2025, A10:2025 | Sigma/YARA CI test logs + OCSF ingestion metrics + clean-room restore drill + KEV/EPSS SLA metrics |

---

## C.2 CyBOK v1.1 (21 Knowledge Areas) Complete Book Map

The table below verifies complete graduate-curriculum coverage of all five CyBOK v1.1 groupings and 21 Knowledge Areas:

| CyBOK Category | Knowledge Area (v1.1) | Primary Book Coverage | Key Technical Mechanisms Covered |
|---|---|---|---|
| **Human, Organisational & Regulatory** | Risk Management & Governance | Ch. 1, 2, 4, 33 | FAIR Monte Carlo, CSF 2.0, OSCAL, CCM, security economics, risk registers |
| Human, Organisational & Regulatory | Law & Regulation | Ch. 4, 29, 31, 33 | CFAA/Van Buren, EU CRA (2026/2027), NIS2, GDPR/CCPA, SEC 4-day disclosure, Menlo Report |
| Human, Organisational & Regulatory | Human Factors | Ch. 1, 9, 28, 31, 33 | Psychological acceptability, MFA fatigue, social engineering, ASI09 approval fatigue, blameless postmortems |
| Human, Organisational & Regulatory | Privacy & Online Rights | Ch. 2, 8, 29 | LINDDUN, re-identification attacks, $(\epsilon,\delta)$-DP, PSI, ZK selective disclosure (SD-JWT) |
| **Attacks & Defences** | Malware & Attack Technologies | Ch. 15, 16, 19, 30 | ROP/UAF/type confusion, Spectre/Rowhammer, TRITON/Mirai, static/dynamic Ghidra triage |
| Attacks & Defences | Adversarial Behaviours | Ch. 2, 27, 28, 30, 32 | STRIDE, PASTA, ATT&CK, MITRE ATLAS, PGD evasion, indirect prompt injection, red/purple teaming |
| Attacks & Defences | Security Operations & Incident Mgmt | Ch. 30, 31, 32 | OCSF logging, Sigma/YARA CI, SP 800-61r3, containment, EPSS/KEV triage, CVD/VDP |
| Attacks & Defences | Forensics | Ch. 31 | Order of volatility, chain of custody, Plaso timelines, Volatility RAM forensics, CloudTrail/SaaS |
| **Systems Security** | Cryptography | Ch. 5, 6, 8, App. A | PRPs/PRFs, sponge vs. MD, RSA/ECDH/ECDSA/Ed25519, ML-KEM/ML-DSA/SLH-DSA/HQC, ZK/MPC/FHE |
| Systems Security | Operating Systems & Virtualisation | Ch. 14, 15, 18 | Rings, SMEP/SMAP, privilege separation, seccomp-bpf, Landlock, eBPF, gVisor, Firecracker, IOMMU |
| Systems Security | Distributed Systems Security | Ch. 12, 13, 18 | Zanzibar Zookies, clock skew, Raft vs. PBFT/HotStuff ($3f+1$), Sybil/Eclipse/equivocation |
| Systems Security | Authentication, Authorisation & Accountability | Ch. 9, 10, 11, 12, 13, 23 | SP 800-63-4, Argon2id, WebAuthn, DPoP, OAuth 2.1, OIDC, SAML, RBAC/ABAC/ReBAC, Cedar/OPA, SPIFFE |
| Systems Security | Formal Methods for Security | Ch. 3, 7, 12 | HRU undecidability, BLP/Biba lattices, noninterference, ProVerif/Tamarin, Z3/Cedar SMT proofs |
| **Software & Platform Security** | Software Security | Ch. 15, 21, 22, 24, 27 | Memory corruption, ASan/libFuzzer, Rust ownership, Wasm SFI, taint analysis, deserialization |
| Software & Platform Security | Web & Mobile Security | Ch. 10, 19, 20, 21, 22, 23 | SOP/CORS/Fetch Metadata, CSRF, H2 smuggling, XSS/CSP/Trusted Types, SSRF, BOLA, iOS/Android IPC |
| Software & Platform Security | Secure Software Lifecycle | Ch. 24, 25, 26 | Paved roads, ASVS/SAMM, SLSA Build L3, Sigstore, reproducible builds, CycloneDX/VEX, OIDC CI/CD |
| **Infrastructure Security** | Physical Layer & Telecoms Security | Ch. 16, 17 | Physical fault injection/tamper, Wi-Fi WPA3-SAE, BLE pairing, 5G SUPI/SUCI & SBA security |
| Infrastructure Security | Cyber Physical Systems | Ch. 1, 19 | Purdue IT/OT model, Modbus/DNP3/OPC-UA, STPA-Sec, IEC 62443, automotive SecOC, medical devices |
| Infrastructure Security | Hardware Security | Ch. 16, 19 | TPM 2.0, measured/verified boot, UEFI/BMC, Intel TDX/AMD SEV-SNP/ARM CCA, Spectre, Rowhammer |
| Infrastructure Security | Network Security | Ch. 7, 17, 18 | ARP/TCP spoofing, WireGuard Noise, BGP/RPKI/ASPA, DNSSEC/DoH, DDoS, JA4+ encrypted analysis |
| Infrastructure Security | Applied Cryptography | Ch. 5, 6, 7, 8, 10, 11 | AEAD/HKDF, constant-time code, X.509/CT/ACME, envelope encryption/TSS, TLS 1.3/QUIC, X25519MLKEM768 |

---

## C.3 OWASP 2025/2026 Suites Crosswalk

### C.3.1 OWASP Top 10:2025 (Web & Application Security)

| ID | Category (2025) | Root CWEs | Primary Chapters | Key Engineering Remedies |
|---|---|---|---|---|
| **A01:2025** | Broken Access Control (incl. SSRF) | CWE-284, CWE-639, CWE-862, CWE-918 | Ch. 12, 20, 22, 23 | Default-deny PEPs, Postgres RLS, Zanzibar/Cedar, strict CORS, pinned-IP egress proxies, IMDSv2 |
| **A02:2025** | Security Misconfiguration | CWE-16, CWE-209, CWE-611 | Ch. 4, 13, 18, 24, 26 | Config-as-code, drift detection, disabled debug routes, K8s restricted PSA, hardened framework defaults |
| **A03:2025** | Software Supply Chain Failures | CWE-829, CWE-494, CWE-1357 | Ch. 25, 26 | Lockfile hash pinning, dependency quarantine, SLSA L3, Sigstore Cosign, CycloneDX + VEX, SHA-pinned CI |
| **A04:2025** | Cryptographic Failures | CWE-327, CWE-328, CWE-330, CWE-916 | Ch. 5, 6, 7, 8, 9 | AEAD (GCM-SIV/ChaCha20-Poly1305), HKDF, TLS 1.3, X25519MLKEM768, Argon2id, Tink/libsodium |
| **A05:2025** | Injection | CWE-79, CWE-89, CWE-78, CWE-1336 | Ch. 21 | Parameterized queries, `shell=False`, Strict CSP + Trusted Types, context-aware encoding, Semgrep taint gates |
| **A06:2025** | Insecure Design | CWE-209, CWE-256, CWE-602, CWE-840 | Ch. 1, 2, 15, 24 | Threat modeling as code, explicit trust boundaries, paved-road wrappers, memory-safe Rust modules |
| **A07:2025** | Authentication Failures | CWE-287, CWE-384, CWE-613, CWE-798 | Ch. 9, 10, 11 | FIDO2 passkeys, breached-password HIBP checks, `HttpOnly`/`__Host-` cookies, OAuth 2.1 + PKCE + DPoP |
| **A08:2025** | Software or Data Integrity Failures | CWE-345, CWE-494, CWE-502, CWE-829 | Ch. 6, 16, 19, 22, 26 | Data-only serialization (no Pickle/raw Java `readObject`), HMAC webhooks, SRI, TUF/Uptane OTA, measured boot |
| **A09:2025** | Security Logging and Alerting Failures | CWE-117, CWE-223, CWE-778 | Ch. 30, 31 | Structured OCSF telemetry, CRLF/injection-safe logging, PII scrubbing, Detection-as-Code CI unit tests |
| **A10:2025** | Mishandling of Exceptional Conditions | CWE-636, CWE-755, CWE-390 | Ch. 1, 23, 31 | Fail-closed auth middleware, atomic DB rollbacks, explicit idempotency keys, circuit breakers without fail-open |

### C.3.2 OWASP LLM Top 10:2025 & Agentic Top 10 (ASI01–ASI10)

| LLM / Agentic ID | Risk Title | Primary Chapters | Deterministic Control-Plane Defense |
|---|---|---|---|
| **LLM01:2025** | Prompt Injection | Ch. 28 (28.1) | Separate privileged planner from quarantined reader; taint-label untrusted context; never rely on system prompt alone |
| **LLM02:2025** | Sensitive Information Disclosure | Ch. 27, 29 | PII scrubbing before training/RAG ingestion; differential privacy; output DLP + secret scanning |
| **LLM03:2025** | Supply Chain | Ch. 25, 27, 28 | `safetensors` instead of `.pkl`, signed model weights via Sigstore, pinned MCP server manifests |
| **LLM04:2025** | Data & Model Poisoning | Ch. 27 (27.2), 28 (28.2) | Dataset provenance hashing, split-view/domain monitoring, RAG write-path ACL and provenance checks |
| **LLM05:2025** | Improper Output Handling | Ch. 21, 28 (28.1.3) | Strict schema validation, HTML sanitization/Trusted Types, parameterized SQL/subprocess downstream |
| **LLM06:2025** | Excessive Agency | Ch. 28 (28.3) | Narrow tool scopes, per-user OAuth delegation, HITL approval for irreversible side effects |
| **LLM07:2025** | System Prompt Leakage | Ch. 28 (28.1.2) | Zero secrets/policy gates in system prompts; enforce security at authorization layer |
| **LLM08:2025** | Vector & Embedding Weaknesses | Ch. 28 (28.2.1) | Document-level ACL predicates evaluated *inside* vector store pre-filtering per tenant/user |
| **LLM09:2025** | Misinformation | Ch. 29 (29.1) | Deterministic verification oracles (ASan, unit tests, SAST, compiler checks) before human/CI action |
| **LLM10:2025** | Unbounded Consumption | Ch. 23, 28 (28.3) | Per-principal token, tool-call, recursion-depth, and cost budgets with circuit breakers |
| **ASI01–ASI10** | Agentic Top 10 (Goal Hijack through Rogue Agents) | Ch. 28 (28.3–28.4), 11, 13, 14 | Distinct agent identities, continuous per-action PEP, capability/taint isolation, memory provenance/isolation, sandboxed RCE (`gVisor`/`Firecracker`), mutually authenticated A2A, kill-switches |

---

## C.4 NIST NICE Workforce Framework Role Pathways

Readers preparing for specialized engineering roles can navigate the book by NICE Work Role:
- **Security Architect (`DD-WRL-001`):** Focus on Ch. 1–4, 11–14, 16, 18, 24–26, 28, 33.
- **Software Security / AppSec Engineer (`DD-WRL-003` / Secure Software Development):** Focus on Ch. 1–2, 9–12, 15, 20–26, 28, 32.
- **Cryptographic / Identity Engineer (`IO-WRL` / `DD-WRL`):** Focus on Ch. 3, 5–13, 16, 25, 29, App. A.
- **Cyber Defense Analyst / Incident Responder (`PD-WRL-001` / `PD-WRL-003`):** Focus on Ch. 13–14, 17–18, 22, 25–26, 30–32.
- **AI / ML Security Engineer:** Focus on Ch. 2, 13–14, 16, 21–22, 25, 27–29, 33.
