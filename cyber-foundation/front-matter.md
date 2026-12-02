# Front Matter: Cybersecurity Foundations — Principles, Mechanisms, and Engineering Practice

> **Part:** Front Matter
> **Audience:** Graduate Students (MS/PhD), Practicing Security Engineers & Frontier AI Security Candidates
> **Manuscript Structure:** Front Matter · 33 Chapters across 8 Parts · 6 Technical Appendices

---

## Preface & Pedagogical Philosophy

Modern cybersecurity fails most catastrophically in the seam between formal theory and production systems engineering.

On one side sits academic rigor divorced from operational reality: cryptographic proofs that establish IND-CPA indistinguishability for a block-cipher mode while leaving nonce reuse, padding oracles, or side-channel cache timing outside the security model; lattice access-control theorems that ignore eventual-consistency windows in distributed permission caches; protocol models that assume trustworthy certificate validation while client libraries silently ship with `InsecureSkipVerify` enabled. On the other side sits checklist engineering divorced from first principles: security programs that bolt web application firewalls, static scanners, and compliance spreadsheets onto architectures lacking explicit trust boundaries, fail-closed defaults, or verifiable authorization invariants.

This textbook bridges that divide with a dual-track promise: **every chapter pairs provable or falsifiable security invariants with deployable engineering controls**.

That philosophy dictates four structural commitments across all 33 chapters:

1. **Progressive four-layer depth in every topic.** Each section moves deliberately from **What** (precise definitions and scope) to **Why** (formal models, adversarial incentives, and threat classes) to **How** (syntactically valid code, configuration, wire traces, and architecture patterns) and finally to **Edge Cases & Failure Modes** (parser differentials, partial failures, downgrade paths, and operational trade-offs).
2. **Adversary-centered reasoning.** Security is not a synonym for functional correctness. Functional testing asks whether valid inputs produce valid outputs; security engineering asks whether *all* inputs—including malformed, maliciously timed, replayed, or cross-tenant inputs chosen by an adaptive adversary—preserve the system's invariants.
3. **Production-faithful artifacts.** Rather than toy pseudocode, chapters present realistic Python, Rust, Go, SQL, Rego, Cedar, YAML, Sigma, YARA, ProVerif, Z3, and HTTP/TLS wire traces. Every chapter includes a reproducible architecture or flow diagram in Mermaid and at least one structured comparison or reference table.
4. **End-of-chapter capstone synthesis (`X.4`).** Every chapter closes with a real-world CVE or incident postmortem, a hands-on reproducible lab designed around local containers and CLI tooling, MS-level applied and analytical exercises, and PhD-level open research problems at the active frontier of the field.

The book deliberately spans classical systems foundations (Saltzer–Schroeder design axioms, Bell–LaPadula/Biba lattices, memory corruption, OS privilege separation, TCP/BGP/TLS), modern cloud-native and DevSecOps engineering (Zanzibar ReBAC, Cedar/OPA policy verification, SPIFFE/SPIRE workload identity, Kubernetes admission controls, SLSA/Sigstore provenance, CI/CD OIDC), and contemporary 2025–2026 standards and threats (NIST PQC standards FIPS 203/204/205 and Draft FIPS 206, NIST SP 800-63-4, NIST SP 800-61 Rev. 3, NIST CSF 2.0, OWASP Top 10:2025, OWASP LLM Top 10:2025, OWASP Agentic Applications Top 10 ASI01–ASI10, and the EU Cyber Resilience Act).

### Target Outcomes & Frontier AI Security Career Preparation

A central practical goal of this textbook is to prepare readers to compete for and excel in senior, staff, and research cybersecurity roles at frontier AI laboratories, GPU/compute infrastructure leaders, and hyperscalers—including **Anthropic, OpenAI, Google DeepMind, Meta, NVIDIA, and top AI companies**.

Technical interviews and day-one engineering expectations at frontier AI organizations converge on five high-bar competencies that this book builds systematically:

1. **Model-Weight & Training-Cluster Security:** Defending frontier model checkpoints, distributed GPU clusters, high-speed interconnects, and multi-tenant inference infrastructure using hardware roots of trust, confidential computing (`TEE`/`H100` CC), strict network microsegmentation, KMS envelope encryption, and insider-threat controls (Chapters 6, 13, 16, 18, 27).
2. **Agentic, LLM & Tool-Use Containment:** Designing deterministic security boundaries around autonomous coding agents, MCP tool servers, RAG pipelines, and computer-use sandboxes—stopping indirect prompt injection, cross-tenant retrieval leakage, and exfiltration through Firecracker/gVisor isolation, Dual-LLM taint gates, and capability tokens (Chapters 12, 14, 22, 28, 29).
3. **Systems, Memory, Firmware & GPU-Stack Hardening:** Reasoning fluently from C/C++/CUDA memory corruption and kernel privilege escalation to Rust migration, sanitizer-backed fuzzing, hardware side channels, and secure boot/firmware attestation (Chapters 14–16, 19, 24).
4. **Cloud-Native Identity, Zero Trust & Software Supply-Chain Integrity:** Architecting phishing-resistant FIDO2/OIDC authentication, Zanzibar/Cedar authorization, SPIFFE workload identity, ephemeral OIDC CI/CD, SLSA L3 provenance, and SBOM/VEX admission gates at global scale (Chapters 9–13, 18, 25–26).
5. **Adversarial Rigor, Detection Engineering & Incident Resilience:** Communicating crisp threat models under 45-minute Staff+ system-design interviews, building CI-tested Sigma/eBPF detection pipelines, leading NIST SP 800-61 Rev. 3 incident response, and publishing reproducible security research at `IEEE S&P`, `USENIX Security`, `ACM CCS`, and `NDSS` (Chapters 1–2, 30–33).

---

## How to Use This Book (Reading & Course Tracks)

Although the 33 chapters form a coherent narrative from first principles to law, research methodology, and technical leadership, readers rarely consume a 150,000-word reference linearly from cover to cover. Four explicit reading tracks match the primary audiences of this volume.

| Track | Target Audience | Scope & Cadence | Recommended Chapter Sequence | Capstone Focus |
|---|---|---|---|---|
| **MS Graduate Core** | Master's students in Cybersecurity or CS | 15-week semester (~22 chapters, 1.5 chapters/week) | Ch. 1–2, 5–7, 9–15, 17–18, 20–25, 28, 30–31 + App. B | Weekly Docker/CLI labs (`X.4.2`), applied MS exercises, team threat-modeling & hardening project (App. E) |
| **PhD Research Seminar** | Doctoral students & security researchers | 12–15 week seminar (~16 deep-dive chapters) | Ch. 2–3, 7–8, 12, 14–16, 18, 21, 25, 27–29, 33 + App. A | Formal proofs, paper replication, threat-model critique, dissertation proposal blueprint (Sec. 33.4.2) |
| **Practicing Engineer Reference** | Software, Cloud, AppSec, Detection & Staff+ Engineers | Modular self-study (~24 chapters by domain) | Ch. 1–2, 6–7, 9–13, 18, 20–26, 28, 30–33 + App. C–D | Production checklists (App. D), paved-road architecture patterns, 45-minute system-design rubric (Sec. 33.3.1) |
| **Frontier AI Security Career Prep** | Candidates targeting Anthropic, OpenAI, Google DeepMind, Meta, NVIDIA & top AI labs | 8–12 week intensive (~20 chapters) | Ch. 1–2, 6–7, 10–16, 18, 22–23, 25–31, 33 + App. D–E | Weight-exfiltration & agent-containment system design, GPU/TEE isolation, Staff+ rubric & company focus matrix (Sec. 33.3.1, 33.3.3) |

### Recommended 15-Week MS Graduate Syllabus

| Week | Module | Chapters | Lab & Assessment Milestone |
|---|---|---|---|
| 1 | Foundations & Threat Modeling | Ch. 1, Ch. 2 | Lab 1.4.2 (Fail-Closed Auth) + Lab 2.4.2 (Threat Model as Code) |
| 2 | Applied Symmetric Cryptography | Ch. 5 | Lab 5.4.2 (Padding Oracle Exploit & AEAD Migration) |
| 3 | Public-Key Crypto & PKI | Ch. 6 | Lab 6.4.2 (Internal ACME CA & Envelope Encryption) |
| 4 | Transport Protocols (TLS 1.3 / QUIC) | Ch. 7 | Lab 7.4.2 (TLS 1.3 Wire Dissection & mTLS) |
| 5 | AuthN, Passkeys & Sessions | Ch. 9, Ch. 10 | Lab 9.4.2 (Argon2id/WebAuthn) + Lab 10.4.2 (JWT & DPoP) |
| 6 | Federation & Authorization Engines | Ch. 11, Ch. 12 | Lab 11.4.2 (OAuth 2.1 + PAR) + Lab 12.4.2 (Cedar/OpenFGA) |
| 7 | Zero Trust & Cloud IAM | Ch. 13 | Lab 13.4.2 (IAM Escalation Graph & Vault Dynamic Secrets) |
| 8 | OS Isolation & Memory Safety | Ch. 14, Ch. 15 | Lab 14.4.2 (Seccomp/Landlock) + Lab 15.4.2 (ASan/Fuzz/Rust) |
| 9 | Networks & Cloud/K8s Security | Ch. 17, Ch. 18 | Lab 17.4.2 (WireGuard/DNSSEC) + Lab 18.4.2 (K8s PSA & Cilium) |
| 10 | Browser Boundaries & Injection | Ch. 20, Ch. 21 | Lab 20.4.2 (CORS/CSRF/Cache) + Lab 21.4.2 (mXSS/CSP/Semgrep) |
| 11 | SSRF, Deserialization & API AuthZ | Ch. 22, Ch. 23 | Lab 22.4.2 (DNS-Pinned Fetcher) + Lab 23.4.2 (BOLA & Race Lab) |
| 12 | Secure SDLC & Supply Chain | Ch. 24, Ch. 25 | Lab 24.4.2 (PR Guardrails) + Lab 25.4.2 (CycloneDX/SLSA/Cosign) |
| 13 | LLM & Agentic AI Security | Ch. 28 | Lab 28.4.2 (Prompt Injection, RAG ACLs & Agent Hardening) |
| 14 | Detection & Incident Response | Ch. 30, Ch. 31 | Lab 30.4.2 (Sigma/YARA CI) + Lab 31.4.2 (Cloud/RAM Forensics) |
| 15 | Capstone Synthesis | Ch. 33 (33.4.1) & App. E | End-to-End Platform Architecture Review & Oral Defense |

---

## Notation, Adversary Conventions & Lab Environment

Consistent notation eliminates ambiguity across chapters that span formal methods, cryptography, systems programming, and differential privacy.

### Mathematical & Cryptographic Notation

| Symbol | Meaning | Context / Notes |
|---|---|---|
| $\{0,1\}^n$, $\{0,1\}^*$ | Bitstrings of length $n$; finite arbitrary-length bitstrings | Cryptographic primitives, message spaces (Ch. 5–8) |
| $x \xleftarrow{\$} S$ | Sample $x$ uniformly at random from finite set $S$ | CSPRNGs, keys, nonces, random challenges (Ch. 3, 5, 6) |
| $a \parallel b$ | Unambiguous concatenation (length-prefixed where required) | KDF transcripts, MAC inputs, Merkle nodes (Ch. 5–7) |
| $x \oplus y$ | Bitwise exclusive-OR (XOR) | Stream ciphers, OTP, masking countermeasures (Ch. 5) |
| $E_k(m)$, $D_k(c)$ | Symmetric encryption and decryption under key $k$ | Block ciphers, PRPs, stream ciphers (Ch. 5) |
| $\text{AEAD}_k(N, A, m)$ | Authenticated Encryption with Associated Data | Nonce $N$, additional authenticated data $A$, plaintext $m$ (Ch. 5, 7) |
| $\text{MAC}_k(m)$, $H(m)$ | Message Authentication Code; cryptographic hash function | HMAC-SHA256, Poly1305, SHA-2/SHA-3/BLAKE3 (Ch. 5–6) |
| $(pk, sk)$, $\text{Sign}_{sk}(m)$, $\text{Verify}_{pk}(m, \sigma)$ | Asymmetric key pair, signing, and verification | RSA-PSS, ECDSA, Ed25519, ML-DSA, SLH-DSA (Ch. 6, 8) |
| $\text{Encaps}(pk) \to (ct, ss)$ | Key Encapsulation Mechanism (KEM) encapsulation | ML-KEM (FIPS 203), hybrid X25519MLKEM768 (Ch. 8) |
| $\Pr[E]$, $\mathbb{E}[X]$ | Probability of event $E$; expectation of random variable $X$ | Security games, FAIR Monte Carlo, DP guarantees (Ch. 3, 4, 29) |
| $\text{Adv}^{\text{game}}_{\mathcal{A}}(\lambda)$ | Advantage of adversary $\mathcal{A}$ in security game at parameter $\lambda$ | IND-CPA, IND-CCA2, EUF-CMA, SUF-CMA (Ch. 3, 5, 6) |
| $\text{negl}(\lambda)$ | Negligible function: vanishes faster than $\lambda^{-c}$ for every $c > 0$ | Asymptotic computational security bounds (Ch. 3, 5, 8) |
| $\mathcal{S}, \mathcal{O}, \mathcal{R}, M[s, o]$ | Subjects, Objects, Rights, Access Matrix entry | Formal access-control models, HRU, BLP, Biba (Ch. 3, 12) |
| $\preceq$, $\sqcup$, $\sqcap$ | Security lattice partial order, join (least upper bound), meet | Information flow, Bell–LaPadula, Biba (Ch. 3) |
| $(\epsilon, \delta)\text{-DP}$ | Differential privacy parameters (privacy loss $\epsilon$, failure $\delta$) | Privacy-preserving telemetry and queries (Ch. 29) |

### Adversary Models Used Throughout This Book

Whenever a chapter proves a property or evaluates a control, it explicitly names the adversary class assumed:

1. **Passive Network Eavesdropper.** Reads all ciphertext and metadata crossing untrusted network links without modifying packets. Motivates confidentiality, forward secrecy, HNDL resistance, and traffic-analysis awareness (Ch. 5, 7, 8, 17).
2. **Dolev–Yao Symbolic Adversary.** Controls the network completely (intercepts, drops, delays, replays, reorders, and injects messages constructed from known terms) while treating cryptographic primitives as idealized black boxes. Used in ProVerif/Tamarin protocol verification (Ch. 2, 3, 7, 11).
3. **Probabilistic Polynomial-Time (PPT) Computational Adversary.** Bound by polynomial runtime in security parameter $\lambda$, interacts via formal game oracles (encryption, decryption, signing, random oracle) to distinguish ciphertexts or forge signatures with non-negligible advantage (Ch. 3, 5, 6, 8).
4. **Unprivileged Local / Compromised Tenant Adversary.** Holds legitimate user-level or single-tenant credentials (API tokens, K8s pod execution, browser origin, or shared microarchitectural cache access) and attempts lateral movement, privilege escalation, BOLA/IDOR, or side-channel leakage (Ch. 12–16, 18, 20–23).
5. **Malicious Insider & Supply-Chain Adversary.** Controls an upstream OSS dependency, CI runner, build plugin, MCP tool server, or compromised maintainer account, or abuses legitimate administrative workflows (Ch. 2, 13, 25–28).
6. **Adaptive Machine Learning / Agentic Adversary.** Crafts bounded evasion perturbations, poisoning samples, or indirect prompt injections embedded inside untrusted retrieved documents, web pages, images, or tool outputs (Ch. 27–28).

### Companion Lab Environment Structure

Every Section `X.4.2` Engineering Lab is designed to run locally on macOS or Linux inside isolated containers or Python virtual environments without requiring live internet exploitation or production credentials. Appendix B specifies the full reproducible repository layout (`cyber-foundations-labs/`), summarized below:

```text
cyber-foundations-labs/
├── docker-compose.base.yml          # Shared isolated internal bridge networks (no public egress)
├── Makefile                         # Targets: make ch01, make test-ch05, make clean
├── env/
│   ├── python-sec/Dockerfile        # Python 3.12, cryptography, argon2-cffi, z3-solver, pytest
│   ├── systems-sec/Dockerfile       # GCC/Clang (ASan/UBSan), Rust/Cargo, AFL++, seccomp, libcap
│   ├── protocol-sec/Dockerfile      # OpenSSL 3.3 + oqsprovider, ProVerif, step-ca, tcpdump
│   └── cloud-appsec/Dockerfile      # FastAPI, Postgres, Redis, OPA, Cedar CLI, Semgrep, Cosign
└── labs/
    ├── ch01-trust-boundaries/       # Vulnerable vs. fail-closed FastAPI microservice
    ├── ch02-threat-model-code/      # pytm / Threagile CI pipeline lab
    ...
    └── ch32-epss-kev-purple/        # EPSS/KEV prioritizer + Sigma validation
```

All Python examples across chapters target Python 3.11+ standard library or well-established packages (`cryptography`, `argon2-cffi`, `pyjwt`, `z3-solver`, `torch`, `fastapi`, `pydantic`) clearly named at the top of each snippet.

---

## Curriculum & Standards Crosswalk

The master matrix below maps all 33 chapters across the five canonical competency and compliance taxonomies referenced in graduate curricula and enterprise security programs: **CyBOK v1.1** (all 21 Knowledge Areas), **NIST CSF 2.0**, **NIST NICE Workforce Framework**, **MITRE ATT&CK / ATLAS / CWE**, and the **OWASP 2025/2026 Suites** (Web Top 10:2025, API Top 10:2023, LLM Top 10:2025, and Agentic Top 10 ASI01–ASI10).

### Master Chapter-to-Standards Crosswalk Matrix

| Ch. | Title | CyBOK v1.1 Knowledge Area(s) | NIST CSF 2.0 | NIST NICE Role / Specialty | MITRE ATT&CK / ATLAS / CWE | OWASP Alignment (2025 / API / LLM / ASI) |
|---|---|---|---|---|---|---|
| **1** | Security Engineering Mindset & First Principles | Human Factors; Risk Mgmt & Governance | GV.OC, PR.AA, PR.PS | Security Architect (DD-WRL-001) | CWE-693, CWE-755, CWE-636 | A06:2025, A10:2025 |
| **2** | Threat Modeling & Adversary Formalization | Adversarial Behaviours; Risk Mgmt & Governance | ID.RA, GV.RM | Security Architect; Cyber Threat Analyst | ATT&CK TTPs; ATLAS; CWE mapping | A06:2025 |
| **3** | Formal Security Models & Verification | Formal Methods for Security | ID.RA, PR.AA | R&D / Formal Assurance Engineer | Formal protocol/policy invariants | A01:2025, A06:2025 |
| **4** | Risk Management, Governance & Compliance Engineering | Risk Management & Governance | GV.OV, GV.RM, GV.SC | Risk / Compliance Manager | Controls linked to CWE/ATT&CK | A02:2025, A06:2025 |
| **5** | Symmetric Cryptography, Hashes & Side-Channel Resistance | Cryptography; Applied Cryptography | PR.DS-01, PR.DS-02 | Cryptographic Engineer | CWE-327, CWE-328, CWE-330, CWE-208 | A04:2025 |
| **6** | Public-Key Cryptography, PKI & Key Management | Cryptography; Applied Cryptography | PR.AA-01, PR.DS-02 | PKI / Cryptographic Engineer | CWE-295, CWE-321, CWE-347 | A04:2025, A08:2025 |
| **7** | Transport Security & Cryptographic Protocols | Applied Cryptography; Network Security; Formal Methods | PR.DS-02, PR.IR | Network & Protocol Security Engineer | T1557; CWE-295, CWE-326, CWE-757 | A04:2025, A02:2025 |
| **8** | Post-Quantum & Advanced Cryptography | Cryptography; Applied Cryptography; Privacy | GV.OC, PR.DS, ID.AM | Cryptographic Migration Lead | HNDL threat model; CWE-327 | A04:2025 |
| **9** | Authentication, Password Storage & Digital Identity | Authentication, Authorisation & Accountability; Human Factors | PR.AA-01, PR.AA-02, PR.AA-03 | Identity & Access Engineer | T1110, T1556, T1621; CWE-287, CWE-916 | A07:2025, API2:2023 |
| **10** | Session Management, Tokens & JWT Design | Authentication, Authorisation & Accountability; Web & Mobile | PR.AA-03, PR.DS | Application Security Engineer | T1539, T1528; CWE-384, CWE-613, CWE-347 | A07:2025, API2:2023 |
| **11** | Federation & Delegation: OAuth 2.0/2.1, OIDC, SSO & SAML | Authentication, Authorisation & Accountability | PR.AA-01, PR.AA-05 | IAM Federation Architect | T1550.001, T1606; CWE-290, CWE-601 | A01:2025, A07:2025 |
| **12** | Access Control Architectures & Policy Engines | Authentication, Authorisation & Accountability; Formal Methods | PR.AA-05 | Authorization / Platform Architect | T1078; CWE-284, CWE-285, CWE-862 | A01:2025, API1:2023, API5:2023 |
| **13** | Zero Trust, Cloud IAM & Secrets Management | Authentication, Authorisation & Accountability; Distributed Systems | PR.AA, PR.DS, PR.IR | Cloud Security Architect | T1098, T1552; CWE-798, CWE-269 | A01:2025, A02:2025, A07:2025 |
| **14** | Operating System, Kernel & Sandboxing Security | Operating Systems & Virtualisation Security | PR.PS-01, PR.IR | Systems / Kernel Security Engineer | T1068, T1611; CWE-250, CWE-269 | A02:2025, ASI05 |
| **15** | Memory Safety, Low-Level Exploitation & Language Security | Software Security; Malware & Attack Technologies | PR.PS-04, ID.RA | Vulnerability / Systems Researcher | T1203; CWE-119, CWE-120, CWE-416, CWE-787 | A06:2025, ASI05 |
| **16** | Hardware, Platform & Confidential Computing Security | Hardware Security | PR.PS-05, PR.IR | Hardware / Platform Security Engineer | T1542; CWE-1254, CWE-1303, CWE-1260 | A08:2025 |
| **17** | Network & Telecommunications Security | Network Security; Physical Layer & Telecoms Security | PR.IR, DE.CM-01 | Network Security Engineer | T1557, T1599, T1498; CWE-290, CWE-350 | A02:2025, A04:2025 |
| **18** | Cloud, Container, Kubernetes & Distributed Systems Security | Distributed Systems Security; OS & Virtualisation | PR.PS, PR.IR, DE.CM | Cloud / K8s Security Engineer | T1610, T1609; CWE-250, CWE-732 | A02:2025, A01:2025 |
| **19** | Mobile, IoT & Cyber-Physical (OT/ICS) Security | Cyber Physical Systems; Web & Mobile Security; Hardware | PR.PS, PR.IR, RC.RP | Embedded / OT Security Engineer | ATT&CK for ICS & Mobile; CWE-798, CWE-494 | A08:2025, OWASP Mobile/IoT |
| **20** | Web Security Model & Browser Boundary Attacks | Web & Mobile Security | PR.PS, PR.DS | Web / AppSec Engineer | T1185, T1189; CWE-352, CWE-444, CWE-942 | A01:2025, A02:2025 |
| **21** | Injection & Client-Side Code Execution | Web & Mobile Security; Software Security | PR.PS-06 | AppSec / Program Analysis Engineer | T1190, T1059; CWE-79, CWE-89, CWE-78, CWE-1336 | A05:2025 |
| **22** | Server-Side Trust Boundaries, SSRF & Integrity Failures | Web & Mobile Security; Software Security | PR.DS, PR.IR | AppSec / Backend Engineer | T1190, T1552.005; CWE-918, CWE-502, CWE-611 | A01:2025 (SSRF), A08:2025, API7:2023 |
| **23** | Broken Access Control, API Security & Business Logic | Web & Mobile Security; AAA | PR.AA-05, PR.PS | API Security Engineer | T1190; CWE-639, CWE-362, CWE-840, CWE-755 | A01:2025, A10:2025, API1/3/4/5:2023 |
| **24** | Secure SDLC, Misconfiguration & Application Security Testing | Secure Software Lifecycle; Software Security | ID.RA, PR.PS, GV.OC | AppSec Lead / Secure SDLC Engineer | CWE Root-Cause Clusters; ASVS | A02:2025, A06:2025, All A01–A10 |
| **25** | Software Supply Chain Attacks & Provenance Defenses | Secure Software Lifecycle | GV.SC, PR.DS-06 | Supply Chain Security Engineer | T1195; CWE-494, CWE-829, CWE-1357 | A03:2025, LLM03:2025, ASI04 |
| **26** | CI/CD Pipeline & DevSecOps Security | Secure Software Lifecycle | PR.PS, PR.AA, GV.SC | DevSecOps Engineer | T1552, T1195.002; OWASP CI/CD Top 10 | A03:2025, A02:2025, A08:2025 |
| **27** | Security of Machine Learning Systems | Adversarial Behaviours; Software Security | ID.RA, PR.DS, DE.CM | AI/ML Security Engineer | MITRE ATLAS (AML.T0015, T0020, T0043); CWE-502 | LLM03:2025, LLM04:2025, LLM02:2025 |
| **28** | LLM & Agentic AI Security | Adversarial Behaviours; AAA; Software Security | PR.AA, PR.IR, DE.CM | Agentic AI Security Architect | ATLAS; ASI01–ASI10 | LLM01–LLM10:2025, ASI01–ASI10 |
| **29** | AI for Security & Privacy Engineering | Privacy & Online Rights; Security Operations | PR.DS-05, DE.AE | Privacy Engineer / Security Data Scientist | Auxiliary Re-ID; AI Copilot Prompt Injection | LLM02:2025, LLM09:2025 |
| **30** | Security Monitoring, Detection Engineering & Threat Intel | Security Operations & Incident Management; Malware | DE.CM, DE.AE | Detection Engineer / Threat Hunter | ATT&CK Matrix; STIX/TAXII; CWE-117, CWE-778 | A09:2025 |
| **31** | Incident Response, Digital Forensics & Cyber Resilience | Forensics; Security Operations & Incident Mgmt | RS.MA, RS.MI, RC.RP | Incident Responder / Forensics Lead | ATT&CK Impact (T1486, T1490); SP 800-61r3 | A09:2025, A10:2025 |
| **32** | Vulnerability Mgmt, Offensive Security & CVD | Adversarial Behaviours; Security Operations | ID.RA, RS.MI | Offensive Security / Vuln Mgmt Lead | ATT&CK Emulation; EPSS/KEV/CVSS v4 | All A01–A10 |
| **33** | Law, Ethics, Research Methods & Engineering Careers | Law & Regulation; Human Factors; Risk Mgmt | GV.OC, GV.RR | Principal Security Architect / Researcher | CRA, NIS2, CFAA, Menlo Report | Program & System-Design Synthesis |

### Verification of All 21 CyBOK v1.1 Knowledge Areas

Every one of the 21 Knowledge Areas in CyBOK v1.1 is covered with engineering depth:
1. *Risk Management & Governance* → Ch. 1, 2, 4, 33
2. *Law & Regulation* → Ch. 4, 29, 33
3. *Human Factors* → Ch. 1, 9, 31, 33
4. *Privacy & Online Rights* → Ch. 2, 8, 29
5. *Forensics* → Ch. 31
6. *Security Operations & Incident Management* → Ch. 30, 31, 32
7. *Adversarial Behaviours* → Ch. 2, 27, 28, 30, 32
8. *Malware & Attack Technologies* → Ch. 15, 30
9. *Authentication, Authorisation & Accountability* → Ch. 9, 10, 11, 12, 13, 23, 28
10. *Formal Methods for Security* → Ch. 3, 7, 12
11. *Distributed Systems Security* → Ch. 13, 18
12. *Operating Systems & Virtualisation Security* → Ch. 14, 18
13. *Cryptography* → Ch. 5, 6, 8
14. *Secure Software Lifecycle* → Ch. 24, 25, 26
15. *Web & Mobile Security* → Ch. 10, 19, 20, 21, 22, 23
16. *Software Security* → Ch. 15, 21, 22, 24, 27, 28
17. *Physical Layer and Telecommunications Security* → Ch. 17
18. *Cyber Physical Systems* → Ch. 19
19. *Hardware Security* → Ch. 16, 19
20. *Network Security* → Ch. 7, 17
21. *Applied Cryptography* → Ch. 5, 6, 7, 8

### OWASP Top 10:2025, LLM Top 10:2025 & Agentic ASI01–ASI10 Reference Index

- **OWASP Top 10:2025:** A01 Broken Access Control (including SSRF, Ch. 12, 20, 22, 23) · A02 Security Misconfiguration (Ch. 4, 7, 13, 17, 18, 20, 24, 26) · A03 Software Supply Chain Failures (Ch. 25, 26) · A04 Cryptographic Failures (Ch. 5, 6, 7, 8) · A05 Injection (Ch. 21) · A06 Insecure Design (Ch. 1, 2, 24) · A07 Authentication Failures (Ch. 9, 10, 11) · A08 Software or Data Integrity Failures (Ch. 6, 16, 19, 22, 26) · A09 Security Logging and Alerting Failures (Ch. 30, 31) · A10 Mishandling of Exceptional Conditions (Ch. 1, 23, 31).
- **OWASP Top 10 for LLM Applications 2025:** LLM01 Prompt Injection (Ch. 28) · LLM02 Sensitive Information Disclosure (Ch. 27, 29) · LLM03 Supply Chain (Ch. 25, 27) · LLM04 Data and Model Poisoning (Ch. 27, 28) · LLM05 Improper Output Handling (Ch. 28) · LLM06 Excessive Agency (Ch. 28) · LLM07 System Prompt Leakage (Ch. 28) · LLM08 Vector and Embedding Weaknesses (Ch. 28) · LLM09 Misinformation (Ch. 29) · LLM10 Unbounded Consumption (Ch. 23, 28).
- **OWASP Top 10 for Agentic Applications (ASI01–ASI10):** ASI01 Agent Goal Hijack · ASI02 Tool Misuse & Exploitation · ASI03 Identity and Privilege Abuse · ASI04 Agentic Supply Chain Vulnerabilities · ASI05 Unexpected Code Execution (RCE) · ASI06 Memory and Context Poisoning · ASI07 Insecure Inter-Agent Communication · ASI08 Cascading Failures · ASI09 Human-Agent Trust Exploitation · ASI10 Rogue Agents (all systematically covered in Ch. 28, with cross-links to Ch. 11–14 and Ch. 25–26).

### Core Security Engineering Interview Coverage Map (24 Essential Topics)

Every core concept tested across senior and Staff+ security engineering interviews maps directly to deep engineering treatment:

| # | Core Concept | Primary Chapter & Section | # | Core Concept | Primary Chapter & Section |
|---|---|---|---|---|---|
| 1 | Authentication vs. Authorization | Ch. 9 (9.1), Ch. 12 | 13 | Secrets Management | Ch. 13 (13.3) |
| 2 | Multi-Factor Authentication (MFA) | Ch. 9 (9.3) | 14 | TLS | Ch. 7 (7.1–7.4) |
| 3 | Password Storage | Ch. 9 (9.2) | 15 | Public-Key Encryption | Ch. 6 (6.1) |
| 4 | Session Management | Ch. 10 (10.1, 10.3) | 16 | SQL Injection | Ch. 21 (21.1) |
| 5 | OAuth 2.0 / 2.1 | Ch. 11 (11.1) | 17 | Cross-Site Scripting (XSS) | Ch. 21 (21.2) |
| 6 | OpenID Connect (OIDC) | Ch. 11 (11.2) | 18 | Cross-Site Request Forgery (CSRF) | Ch. 20 (20.2) |
| 7 | JSON Web Tokens (JWT) | Ch. 10 (10.2) | 19 | Server-Side Request Forgery (SSRF) | Ch. 22 (22.1), Ch. 23 (23.1) |
| 8 | Single Sign-On (SSO) | Ch. 11 (11.2) | 20 | Insecure Direct Object Reference (IDOR) | Ch. 23 (23.1) |
| 9 | Role-Based Access Control (RBAC) | Ch. 12 (12.1) | 21 | Cross-Origin Resource Sharing (CORS) | Ch. 20 (20.1) |
| 10 | Least Privilege | Ch. 1 (1.2), Ch. 12 (12.1), Ch. 13 (13.2) | 22 | Supply Chain Attacks | Ch. 25 (25.1–25.4) |
| 11 | Zero Trust | Ch. 13 (13.1) | 23 | Prompt Injection | Ch. 28 (28.1) |
| 12 | Cloud IAM Best Practices | Ch. 13 (13.2) | 24 | Threat Modeling | Ch. 2 (2.1–2.4) |
