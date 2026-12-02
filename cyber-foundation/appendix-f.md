# Appendix F: Glossary, Bibliography & Subject Index

> **Part:** Appendices
> **Purpose:** Consolidated terminology reference, authoritative standards/RFC/paper bibliography, and cross-chapter topic index covering Chapters 1–33 and Appendices A–E.

---

## F.1 Master Technical Glossary

- **AAL (Authenticator Assurance Level):** NIST SP 800-63-4 metric measuring authentication strength (`AAL1` single-factor; `AAL2` multi-factor/synced passkeys; `AAL3` hardware-bound non-exportable phishing-resistant MFA). (Ch. 9)
- **ABAC (Attribute-Based Access Control):** Policy evaluation over subject, resource, action, and environment attributes rather than static role names alone. (Ch. 12)
- **ACME (Automated Certificate Management Environment, RFC 8555):** Protocol automating domain validation and short-lived X.509 certificate issuance/renewal (`Let's Encrypt`, `step-ca`). (Ch. 6)
- **AEAD (Authenticated Encryption with Associated Data):** Symmetric construction (`AES-GCM`, `ChaCha20-Poly1305`, `AES-GCM-SIV`) jointly guaranteeing confidentiality and integrity over ciphertext and unencrypted Associated Data (`AAD`). (Ch. 5)
- **AiTM (Adversary-in-the-Middle) Phishing:** Real-time reverse-proxy phishing (`Evilginx`) capturing passwords, TOTP codes, and live session cookies simultaneously; defeated by origin-bound WebAuthn/FIDO2. (Ch. 9)
- **Ambient Authority:** Model where any code invoked by a process/user inherits all permissions held by that identity (`ACL` model), enabling Confused Deputy attacks. (Ch. 3, 12, 28)
- **ASan (AddressSanitizer):** Compiler instrumentation catching spatial out-of-bounds and temporal Use-After-Free memory errors immediately at runtime. (Ch. 15)
- **ASLR (Address Space Layout Randomization):** OS mitigation randomizing stack, heap, and library virtual base addresses per execution; bypassed by pointer info-leaks. (Ch. 15)
- **ASVS (OWASP Application Security Verification Standard):** Tiered (Levels 1–3) catalog of testable application security engineering controls. (Ch. 24)
- **Attack Surface:** Complete set of entry points, parsers, identities, APIs, and transitive dependencies exposed across trust boundaries. (Ch. 1)
- **Attack Tree:** Goal-directed AND/OR decomposition modeling attacker sub-goals, costs, and chokepoint mitigations. (Ch. 2)
- **Bell–LaPadula (BLP):** Confidentiality lattice model enforcing Simple Security ("no read up") and $\star$-Property ("no write down"). (Ch. 3)
- **BFF (Backend-for-Frontend):** Pattern keeping OAuth/JWT tokens server-side while issuing opaque `__Host-` `HttpOnly` cookies to browser SPAs. (Ch. 10)
- **BFLA (Broken Function-Level Authorization):** Allowing unauthorized roles to invoke privileged administrative endpoints (`OWASP API5`). (Ch. 23)
- **BFT (Byzantine Fault Tolerance):** Consensus tolerating up to $f$ arbitrary malicious/equivocating nodes using $n \ge 3f + 1$ replicas. (Ch. 18)
- **Biba Model:** Integrity lattice dual to BLP enforcing "no write up" and "no read down" without endorsement. (Ch. 3)
- **BOLA / IDOR (Broken Object-Level Authorization):** Accessing/mutating another tenant's or user's object via manipulated IDs (`OWASP A01:2025`). (Ch. 23)
- **BPDA (Backward Pass Differentiable Approximation):** Adaptive evasion technique substituting smooth surrogates across non-differentiable preprocessing to expose gradient masking. (Ch. 27)
- **CAEP (Continuous Access Evaluation Protocol):** OpenID Shared Signals standard streaming real-time session/device revocation events between IdPs and relying parties. (Ch. 11)
- **CaMeL / Dual-LLM Isolation:** Agentic architecture separating untrusted-data reading (quarantined zero-tool LLM) from privileged tool planning via deterministic taint/capability gates. (Ch. 28)
- **CBOM (Cryptographic Bill of Materials):** Machine-readable inventory of algorithms, keys, certificates, and PQC migration exposure (`CycloneDX 1.6`). (Ch. 8)
- **Cedar (AWS):** Decidable, SMT-verified authorization language (`permit` / `forbid`, default deny) backed by Lean 4 equivalence proofs. (Ch. 3, 12)
- **Certificate Transparency (CT, RFC 9162):** Append-only Merkle log auditing public TLS certificate issuance via Signed Certificate Timestamps (`SCTs`). (Ch. 6)
- **CFI (Control-Flow Integrity):** Compiler/hardware enforcement restricting indirect calls (`forward`) and returns (`backward` Shadow Stack / CET) to valid targets. (Ch. 15)
- **Clark–Wilson Model:** Commercial integrity model enforcing Constrained Data Items (`CDIs`), Transformation Procedures (`TPs`), and Separation of Duties (`SoD`). (Ch. 3)
- **Confidential Computing / TEE:** Hardware-encrypted, attested VM or enclave memory (`Intel TDX`, `AMD SEV-SNP`, `ARM CCA`, `Intel SGX`) protecting data in use from host hypervisors. (Ch. 16)
- **Confused Deputy:** Vulnerability where a privileged service is tricked by an unprivileged caller into misusing its own ambient authority (`SSRF`, `PassRole`, compiler path overwrite). (Ch. 3, 13, 22)
- **CORS (Cross-Origin Resource Sharing):** Browser policy governing controlled cross-origin reads via `Access-Control-Allow-Origin` and preflight checks. (Ch. 20)
- **CRQC (Cryptographically Relevant Quantum Computer):** Fault-tolerant quantum computer large enough to run Shor's algorithm against RSA/ECC. (Ch. 8)
- **Crypto-Shredding:** Provably rendering encrypted data and backups unrecoverable by destroying tenant-specific KMS wrapping keys (`KEKs`). (Ch. 6, 29)
- **CSPRNG:** Cryptographically Secure Pseudorandom Number Generator (`getrandom`, `os.urandom`, `SecRandomCopyBytes`). (Ch. 5)
- **CSWSH (Cross-Site WebSocket Hijacking):** Abusing missing `Origin` checks during cookie-authenticated WebSocket upgrades. (Ch. 23)
- **CVD (Coordinated Vulnerability Disclosure):** Structured intake, triage, 90-day embargo, and coordinated patching workflow anchored by `/.well-known/security.txt`. (Ch. 32)
- **Detection-as-Code (DaC):** Storing versioned Sigma/YARA/Suricata rules in Git with automated malicious + benign CI fixture verification. (Ch. 30)
- **Differential Privacy ($(\epsilon, \delta)$-DP):** Mathematical privacy guarantee bounding single-record influence across arbitrary auxiliary datasets via calibrated noise and sequential budget limits. (Ch. 29)
- **DNSSEC:** Cryptographic signatures (`RRSIG`, `DNSKEY`, `DS`) authenticating DNS records against cache poisoning. (Ch. 17)
- **Dolev–Yao Adversary:** Symbolic active network attacker capable of intercepting, dropping, replaying, and crafting messages while treating crypto primitives as black boxes. (Ch. 2, 3, 7)
- **DPoP (Demonstrating Proof-of-Possession, RFC 9449):** Sender-constraining OAuth/API tokens to ephemeral client private keys via signed per-request `DPoP` headers (`cnf.jkt`). (Ch. 10)
- **Dynamic Secrets:** Short-lived, per-workload credentials minted on demand (`Vault`) and revoked automatically at lease expiry. (Ch. 13)
- **ECH (Encrypted Client Hello, RFC 9849):** TLS 1.3 extension encrypting the `SNI` hostname under DNS-published HPKE keys. (Ch. 7, 17)
- **Envelope Encryption:** Two-tier encryption wrapping fast symmetric `DEKs` under HSM/KMS-held `KEKs`. (Ch. 6)
- **EPSS (Exploit Prediction Scoring System):** Empirical 30-day probability score estimating wild CVE exploitation likelihood. (Ch. 32)
- **EU Cyber Resilience Act (CRA):** EU regulation mandating 24h/72h vuln reporting (`Sep 11, 2026`) and SBOM/secure-by-default/update support (`Dec 11, 2027`). (Ch. 33)
- **EUF-CMA:** Existential Unforgeability under Chosen-Message Attack security game for MACs and digital signatures. (Ch. 3, 5, 6)
- **FAIR (Factor Analysis of Information Risk):** Quantitative risk model decomposing Annualized Loss Expectancy via `LEF = TEF * Vuln` and `LM = Primary + Secondary`. (Ch. 4)
- **FAPI 2.0:** High-assurance OAuth profile combining `OAuth 2.1 + PAR + PKCE (S256) + DPoP/mTLS + RFC 9207 iss`. (Ch. 11)
- **Fetch Metadata:** Browser headers (`Sec-Fetch-Site`, `Sec-Fetch-Mode`) enabling stateless server-side CSRF and cross-origin isolation checks. (Ch. 20)
- **FIDO2 / WebAuthn:** Phishing-resistant public-key authentication cryptographically bound by the browser to exact `rpId` / TLS origin. (Ch. 9)
- **FHE (Fully Homomorphic Encryption):** Lattice encryption allowing arbitrary circuit evaluation directly over ciphertexts without decryption keys. (Ch. 8)
- **Gradient Masking:** Flawed ML robustness illusion caused by obfuscated/zeroed gradients (`BPDA`-breakable). (Ch. 27)
- **HKDF (RFC 5869):** HMAC-based Extract-and-Expand Key Derivation Function with domain-separating context labels. (Ch. 5, 7)
- **HNDL (Harvest-Now, Decrypt-Later):** Adversary collecting encrypted classical `ECDHE` traffic today to decrypt retroactively once CRQCs arrive. (Ch. 8)
- **HRU Safety Problem:** Harrison–Ruzzo–Ullman theorem proving general right-leakage safety in unrestricted dynamic access matrices is undecidable. (Ch. 3)
- **HSTS (RFC 6797):** Response header pinning browsers strictly to HTTPS and preventing click-through certificate bypasses. (Ch. 7)
- **HTTP Request Smuggling (`CL.TE` / `H2.CL`):** Framing desynchronization between front-end proxies and back-end origin servers poisoning subsequent victim requests. (Ch. 20)
- **IMDSv2:** Session-token + hop-limit=1 hardened AWS Instance Metadata Service mitigating naive GET-only SSRF. (Ch. 22)
- **IND-CPA / IND-CCA2:** Formal cryptographic confidentiality games against passive chosen-plaintext and adaptive chosen-ciphertext adversaries. (Ch. 3, 5)
- **Indirect Prompt Injection (`OWASP LLM01`):** Adversarial instructions hidden inside external data (emails, web pages, RAG docs) hijacking an LLM agent's tool calls. (Ch. 28)
- **JA4 / JA4+:** Standardized metadata fingerprinting of encrypted TLS/HTTP2/QUIC handshakes for non-DPI threat hunting. (Ch. 17)
- **JIT (Just-in-Time) Elevation:** Eliminating standing admin rights via ticket-bound, short-TTL privilege grants. (Ch. 12)
- **KEV (CISA Known Exploited Vulnerabilities):** Authoritative catalog of CVEs actively exploited in the wild. (Ch. 32)
- **Landlock:** Unprivileged stackable Linux Security Module allowing processes to self-restrict filesystem/network rights irreversibly. (Ch. 14)
- **LINDDUN:** Systematic privacy threat-modeling taxonomy (Linkability, Identifiability, Non-repudiation, Detectability, Disclosure, Unawareness, Non-compliance). (Ch. 2, 29)
- **LiRA (Likelihood Ratio Attack):** Calibrated Membership Inference Attack detecting memorized training samples via loss distributions. (Ch. 27)
- **MCP (Model Context Protocol):** Standardized AI host-to-tool integration protocol; vulnerable to description poisoning, rug-pulls, and ambient credential abuse unless pinned and OAuth-scoped. (Ch. 28)
- **Measured Boot:** Hashing boot stages sequentially into tamper-evident TPM 2.0 `PCR` registers via `Extend`. (Ch. 16)
- **ML-KEM / ML-DSA / SLH-DSA (FIPS 203/204/205):** Finalized NIST Post-Quantum Cryptography standards for key encapsulation and stateless signatures. (Ch. 8)
- **mTLS (Mutual TLS):** TLS handshake authenticating both server and client via X.509 certificates (`SPIFFE SAN URI`). (Ch. 7, 13)
- **mXSS (Mutation XSS):** Bypassing HTML sanitizers when browser DOM parsers re-parse foreign namespaces (`<svg>`, `<math>`) into executable tags. (Ch. 21)
- **New-Enemy Problem:** ReBAC eventual-consistency race leaking post-revocation documents via stale pre-revocation group snapshots; fixed by Zanzibar **Zookies**. (Ch. 12)
- **Noninterference:** Formal information-flow hyperproperty requiring `Low` outputs to be indistinguishable across any variation in `High` secret inputs. (Ch. 3)
- **OAuth 2.1:** Consolidated OAuth baseline mandating `PKCE (S256)` for all clients, exact `redirect_uri` matching, and removing Implicit/ROPC grants. (Ch. 11)
- **OCAP (Object-Capability Model):** Unforgeable reference combining designation and attenuated authority with zero ambient permissions. (Ch. 3, 14, 28)
- **OCSF:** Open Cybersecurity Schema Framework standardizing structured security telemetry. (Ch. 30)
- **OSCAL:** NIST machine-readable compliance/assessment JSON/YAML schema language. (Ch. 4)
- **PAR (Pushed Authorization Requests, RFC 9126):** Pushing OAuth authorization parameters server-to-server before browser redirect. (Ch. 11)
- **Paved Road:** Blessed secure-by-default library/template making the secure path lower-friction than unsafe custom code. (Ch. 1, 24)
- **PGD (Projected Gradient Descent):** Multi-step $\ell_p$-bounded iterative adversarial evasion optimization. (Ch. 27)
- **PKCE (RFC 7636):** Proof Key for Code Exchange (`S256`) binding OAuth authorization codes to the initiating client's secret `code_verifier`. (Ch. 11)
- **PPE (Poisoned Pipeline Execution):** Executing attacker-controlled code inside privileged CI/CD jobs (`pull_request_target`, shell expression injection). (Ch. 26)
- **Prototype Pollution:** Mutating JavaScript `Object.prototype` via `__proto__` keys during unsafe object merges. (Ch. 22)
- **Purdue Model (PERA):** Hierarchical OT/ICS segmentation model isolating Level 0–1 safety PLCs from Level 4–5 corporate IT via a strict Level 3.5 DMZ. (Ch. 19)
- **QUIC (RFC 9000):** UDP-based encrypted multiplexed transport embedding TLS 1.3 with header protection and anti-amplification bounds. (Ch. 7)
- **RATS (Remote Attestation Procedures, RFC 9334):** Protocol architecture verifying signed hardware/TEE quotes (`Nonce + PCRs`) against appraisal policies. (Ch. 16)
- **ReBAC (Relationship-Based Access Control):** Graph-based authorization (`Google Zanzibar`, `OpenFGA`, `SpiceDB`) evaluating `object#relation@user` tuples. (Ch. 12)
- **RFC 9207 (`iss`):** OAuth callback issuer parameter preventing multi-IdP Mix-Up attacks. (Ch. 11)
- **RLS (Row-Level Security):** Database-enforced tenant/row isolation (`PostgreSQL`) guaranteeing scoped queries even if application ORM filters slip. (Ch. 23)
- **ROP (Return-Oriented Programming):** Bypassing NX/DEP by chaining existing executable `ret`-terminated instruction gadgets on a corrupted stack. (Ch. 15)
- **RPKI / ROV:** Cryptographic Route Origin Authorizations (`ROAs`) and router validation dropping unauthorized BGP origin announcements. (Ch. 17)
- **SafeCurves:** Criteria (`X25519`, `Ed25519`) eliminating invalid-curve, timing, and completeness traps in elliptic-curve implementations. (Ch. 6)
- **Safetensors:** Zero-code-execution binary tensor serialization format replacing dangerous `.pkl`/`.pt` checkpoints. (Ch. 27)
- **Same-Origin Policy (SOP):** Browser boundary isolating `(scheme, host, port)` cross-origin reads from cross-origin writes. (Ch. 20)
- **SBOM (Software Bill of Materials):** Machine-readable inventory (`CycloneDX`, `SPDX`) of build-time packages and hashes. (Ch. 25)
- **SCIM 2.0:** REST protocol automating enterprise user/group provisioning and immediate offboarding across SaaS SPs. (Ch. 11)
- **Seccomp-BPF:** Linux kernel filter restricting allowed syscalls and arguments for sandboxed processes. (Ch. 14)
- **Secret Zero:** Bootstrap problem of authenticating a workload to a secrets manager without hardcoded static keys; solved via `SPIFFE/SPIRE` and Cloud OIDC. (Ch. 13)
- **Sigstore (`Cosign`, `Fulcio`, `Rekor`):** Keyless artifact signing combining short-lived OIDC-issued certs with append-only Merkle transparency logs. (Ch. 25, 26)
- **SLSA:** Supply-chain Levels for Software Artifacts framework; Build L3 mandates isolated non-falsifiable ephemeral builders. (Ch. 25)
- **SMT Solver (`Z3`):** Automated satisfiability engine proving security invariants (`UNSAT`) or generating exploit witnesses (`SAT`). (Ch. 3, 12)
- **Spectre / Meltdown:** Transient microarchitectural execution attacks leaking unauthorized memory via CPU cache timing side channels. (Ch. 16)
- **SPIFFE / SPIRE:** Cryptographic workload identity framework issuing attested short-lived X.509/JWT SVIDs (`spiffe://...`). (Ch. 7, 13)
- **SSRF (Server-Side Request Forgery):** Coercing a server to issue requests to internal VPCs, loopback, or cloud metadata (`OWASP A01:2025`). (Ch. 22, 23)
- **Strict CSP / Trusted Types:** Nonce-based (`'strict-dynamic'`) script policies and typed DOM sink locks eliminating DOM XSS structurally. (Ch. 21)
- **STRIDE / STRIDE-per-Element:** System-centric threat classification (Spoofing, Tampering, Repudiation, Information Disclosure, DoS, Elevation of Privilege). (Ch. 2)
- **Terrapin (`CVE-2023-48795`):** SSH prefix-truncation attack stripping pre-auth extensions; mitigated via `strict-kex`. (Ch. 7)
- **TUF / Uptane:** Multi-role cryptographic update frameworks stopping rollback, freeze, endless-data, and mix-and-match OTA attacks. (Ch. 19)
- **UAF (Use-After-Free):** Temporal memory safety flaw dereferencing freed heap memory after attacker reallocation grooming. (Ch. 15)
- **VEX:** Machine-readable Vulnerability Exploitability eXchange filtering unreachable transitive CVEs from SBOM noise. (Ch. 25, 32)
- **WireGuard:** Minimalist kernel-native encrypted VPN built on Noise (`Curve25519`, `ChaCha20-Poly1305`) and strict Cryptokey Routing. (Ch. 17)
- **X25519MLKEM768:** Standardized hybrid post-quantum TLS 1.3 key exchange combining classical `X25519` and NIST `ML-KEM-768`. (Ch. 8)
- **XML Signature Wrapping (XSW):** SAML parser differential executing unsigned injected assertions alongside valid wrapped XML signatures. (Ch. 11)
- **Zookie:** Zanzibar causal consistency token preventing the New-Enemy stale-cache authorization leak. (Ch. 12)

---

## F.2 Selected Bibliography & Authoritative Standards

### Foundational Papers & Textbooks
1. Saltzer, J. H., & Schroeder, M. D. (1975). *The Protection of Information in Computer Systems.* Proceedings of the IEEE, 63(9), 1278–1308.
2. Harrison, M. A., Ruzzo, W. L., & Ullman, J. D. (1976). *Protection in Operating Systems.* Communications of the ACM, 19(8), 461–471.
3. Bell, D. E., & LaPadula, L. J. (1973/1976). *Secure Computer System: Unified Exposition and Multics Interpretation.* MITRE MTR-2997.
4. Biba, K. J. (1977). *Integrity Considerations for Secure Computer Systems.* MITRE ESD-TR-76-372.
5. Goguen, J. A., & Meseguer, J. (1982). *Security Policies and Security Models.* IEEE Symposium on Security and Privacy.
6. Thompson, K. (1984). *Reflections on Trusting Trust.* Communications of the ACM, 27(8), 761–763.
7. Clark, D. D., & Wilson, D. R. (1987). *A Comparison of Commercial and Military Computer Security Policies.* IEEE S&P.
8. Hardy, N. (1988). *The Confused Deputy (or why capabilities might have been invented).* ACM SIGOPS Operating Systems Review.
9. Lowe, G. (1995). *An Attack on the Needham-Schroeder Public-Key Authentication Protocol.* Information Processing Letters.
10. Bleichenbacher, D. (1998). *Chosen Ciphertext Attacks Against Protocols Based on the RSA Encryption Standard PKCS #1.* CRYPTO '98.
11. Dwork, C., McSherry, F., Nissim, K., & Smith, A. (2006). *Calibrating Noise to Sensitivity in Private Data Analysis.* TCC 2006.
12. Narayanan, A., & Shmatikov, V. (2008). *Robust De-anonymization of Large Sparse Datasets.* IEEE S&P.
13. Fett, D., Küsters, R., & Schmitz, G. (2016). *A Comprehensive Formal Security Analysis of OAuth 2.0.* ACM CCS.
14. Kocher, P., et al. (2019). *Spectre Attacks: Exploiting Speculative Execution.* IEEE S&P. (and Lipp et al., *Meltdown*, USENIX Security 2018).
15. Pang, R., et al. (2019). *Zanzibar: Google's Consistent, Global Authorization System.* USENIX ATC.
16. Madry, A., et al. (2018). *Towards Deep Learning Models Resistant to Adversarial Attacks.* ICLR.
17. Carlini, N., et al. (2019). *On Evaluating Adversarial Robustness.* (and *LiRA*, IEEE S&P 2022).
18. Debenedetti, E., et al. (2025). *Defeating Prompt Injections by Design (CaMeL).* Google DeepMind.

### Standards, RFCs & Regulatory Texts
- **NIST:** CSF 2.0 (2024); SP 800-53 Rev. 5; SP 800-63-4 (July 2025); SP 800-61 Rev. 3 (April 2025); SP 800-207 (Zero Trust); AI RMF 1.0; FIPS 197 (AES), 202 (SHA-3), 203 (ML-KEM), 204 (ML-DSA), 205 (SLH-DSA), Draft FIPS 206 (FN-DSA), NIST IR 8547.
- **IETF RFCs:** RFC 5280 (X.509), RFC 5869 (HKDF), RFC 6979 (Deterministic ECDSA), RFC 7636 (PKCE), RFC 7748 (X25519), RFC 8032 (Ed25519), RFC 8439 (ChaCha20-Poly1305), RFC 8446 (TLS 1.3), RFC 8555 (ACME), RFC 8693 (Token Exchange), RFC 8705 (mTLS Tokens), RFC 8707 (Resource Indicators), RFC 9000–9001 (QUIC), RFC 9106 (Argon2), RFC 9116 (`security.txt`), RFC 9126 (PAR), RFC 9162 (CT v2), RFC 9207 (`iss`), RFC 9334 (RATS), RFC 9449 (DPoP), RFC 9700 (OAuth 2.0 Security BCP), RFC 9849 (ECH).
- **OWASP & Ecosystem:** OWASP Top 10:2025; OWASP API Security Top 10; OWASP Top 10 for LLM Applications (2025); OWASP Top 10 for Agentic Applications (`ASI01–ASI10`); OWASP ASVS; OWASP Top 10 CI/CD Risks; MITRE ATT&CK & ATLAS; SLSA Framework; CycloneDX 1.6 / SPDX; EU Cyber Resilience Act (Regulation (EU) 2024/2847).

---

## F.3 Master Subject Index

- **Access Matrix & HRU:** Ch. 3 (`3.1.1`)
- **ACME & `step-ca`:** Ch. 6 (`6.2.2`, `6.4.2`)
- **Adversarial ML (FGSM, PGD, C&W, Randomized Smoothing):** Ch. 27 (`27.1`)
- **AEAD (AES-GCM, ChaCha20-Poly1305, AES-GCM-SIV):** Ch. 5 (`5.1.2`)
- **Agentic AI (`ASI01–ASI10`, CaMeL, Dual-LLM, MCP):** Ch. 28 (`28.3`, `28.4`)
- **Argon2id & Password Storage:** Ch. 9 (`9.2`), App. D
- **ASLR, NX, Stack Canaries, CFI, PAC, MTE:** Ch. 15 (`15.2`)
- **Attack Trees & PASTA:** Ch. 2 (`2.2.2`)
- **Authentication vs. Authorization:** Ch. 1, Ch. 9 (`9.1.1`), Ch. 23 (`23.1`)
- **Bell–LaPadula & Biba Lattices:** Ch. 3 (`3.1.2`)
- **BGP Hijacking & RPKI/ROV:** Ch. 17 (`17.2.1`, `17.4.1`)
- **Bleichenbacher / ROBOT Oracle:** Ch. 6 (`6.1.1`), Ch. 7 (`7.3.1`)
- **Broken Access Control (BOLA/IDOR, BFLA, Mass Assignment):** Ch. 23 (`23.1`)
- **Byzantine Fault Tolerance ($3f+1$) vs. Crash-Fault ($2f+1$):** Ch. 18 (`18.3.1`)
- **Capabilities & Object-Capability (ocap) Model:** Ch. 3 (`3.2.3`), Ch. 14 (`14.1.2`), Ch. 28 (`28.3.3`)
- **Cedar (AWS) & OPA/Rego:** Ch. 3 (`3.4.1`), Ch. 12 (`12.3.2`)
- **Certificate Transparency (CT):** Ch. 6 (`6.2.2`, `6.4.1`)
- **CFAA, *Van Buren*, DOJ Policy & Menlo Report:** Ch. 33 (`33.1`)
- **CI/CD Security (`pull_request_target`, OIDC, SHA Pinning):** Ch. 26 (`26.1–26.4`)
- **CIS Controls v8.1, ISO 27001, SOC 2, PCI DSS v4.0.1, CMMC:** Ch. 4 (`4.2`), App. C
- **Clark–Wilson & Brewer–Nash:** Ch. 3 (`3.1.3`)
- **Cloud IAM Escalation Graphs (`PassRole`, `AssumeRole`):** Ch. 13 (`13.2`, `13.4`)
- **Confidential Computing (`SGX`, `TDX`, `SEV-SNP`, `ARM CCA`):** Ch. 16 (`16.2`)
- **Content Security Policy (`Strict CSP`) & Trusted Types:** Ch. 21 (`21.2.3`)
- **CORS, Same-Origin Policy & Fetch Metadata:** Ch. 20 (`20.1`)
- **CSRF & `SameSite` Cookies:** Ch. 10 (`10.1.2`), Ch. 20 (`20.2.1`)
- **Crypto-Shredding & Envelope Encryption:** Ch. 6 (`6.3.1`), Ch. 29 (`29.3`)
- **CVSS v4.0, EPSS & CISA KEV:** Ch. 32 (`32.1`)
- **DDoS & HTTP/2 Rapid Reset (`CVE-2023-44487`):** Ch. 17 (`17.2.3`, `17.4.1`)
- **Deserialization (`pickle`, `ObjectInputStream`, XXE, Prototype Pollution):** Ch. 22 (`22.2`), Ch. 27 (`27.2.3`)
- **Detection-as-Code (`Sigma`, `YARA`, `OCSF`):** Ch. 30 (`30.1–30.2`)
- **Differential Privacy ($(\epsilon, \delta)$-DP) & Composition:** Ch. 29 (`29.2.2`, `29.4.2`)
- **DNSSEC, DoH/DoT & Kaminsky Attack:** Ch. 17 (`17.2.2`)
- **DPoP (RFC 9449) & mTLS Tokens:** Ch. 10 (`10.3.2`)
- **ECDSA Nonce Reuse & RFC 6979 / Ed25519:** Ch. 6 (`6.1.3`, `6.4.1`)
- **EU Cyber Resilience Act (CRA), NIS2, GDPR, SEC:** Ch. 33 (`33.1.2`)
- **Fail-Safe Defaults & OWASP A10:2025:** Ch. 1 (`1.2.2`), Ch. 23 (`23.3.3`)
- **FAIR & Monte Carlo Risk Modeling:** Ch. 4 (`4.1`)
- **FIDO2 / WebAuthn & Passkeys:** Ch. 9 (`9.3.2`, `9.4.2`)
- **FHE, MPC & Zero-Knowledge Proofs (`zk-SNARKs`, `zk-STARKs`):** Ch. 8 (`8.3`)
- **Forensics (`Order of Volatility`, `Volatility 3`, `Plaso`, Cloud):** Ch. 31 (`31.2`)
- **GraphQL Security & gRPC/WebSockets:** Ch. 23 (`23.2.2–23.2.3`)
- **HKDF & Domain Separation:** Ch. 5 (`5.2.3`)
- **HTTP Request Smuggling & Cache Poisoning/Deception:** Ch. 20 (`20.3`)
- **Incident Response (NIST SP 800-61 Rev. 3) & WORM Recovery:** Ch. 31 (`31.1`, `31.3`)
- **Injection (SQLi, NoSQL, CMDi, SSTI, XSS, mXSS):** Ch. 21 (`21.1–21.2`)
- **JWT Attacks (`alg: none`, RS256/HS256, `kid`/`jku`):** Ch. 10 (`10.2`)
- **Kubernetes Hardening (`PSA restricted`, RBAC, Cilium, `etcd`):** Ch. 18 (`18.2`)
- **LINDDUN Privacy Threat Modeling:** Ch. 2 (`2.2.3`), Ch. 29
- **Linux Capabilities, Seccomp-BPF, Landlock & MicroVMs:** Ch. 14 (`14.1–14.2`)
- **Malware Analysis & STIX/TAXII CTI:** Ch. 30 (`30.3`)
- **Memory Corruption (Stack/Heap/UAF/ROP/Data-Only) & Rust:** Ch. 15 (`15.1–15.3`)
- **Mobile, IoT & OT/ICS (`Purdue Model`, `STPA-Sec`, `TUF/Uptane`):** Ch. 19 (`19.1–19.3`)
- **NIST CSF 2.0 & SP 800-53r5 / OSCAL:** Ch. 4 (`4.2–4.3`)
- **NIST SP 800-63-4 (IAL/AAL/FAL, mDL, SD-JWT):** Ch. 9 (`9.1.2–9.1.3`)
- **Noninterference & Declassification:** Ch. 3 (`3.2.1–3.2.2`)
- **OAuth 2.1, OIDC, PAR, Mix-Up (`RFC 9207`), SAML XSW & SCIM:** Ch. 11 (`11.1–11.4`)
- **OWASP Top 10:2025 Complete Crosswalk:** Ch. 24 (`24.3.3`), App. C
- **Post-Quantum Cryptography (`ML-KEM`, `ML-DSA`, `SLH-DSA`, `FN-DSA`, `HQC`, `X25519MLKEM768`):** Ch. 8 (`8.1–8.2`)
- **Prompt Injection, RAG ACLs, Memory Poisoning & MCP Security:** Ch. 28 (`28.1–28.3`)
- **ProVerif, Tamarin & Z3 SMT Verification:** Ch. 3 (`3.3–3.4`), Ch. 7 (`7.3.3`)
- **Purple Teaming, BAS & Bug Bounties / `security.txt`:** Ch. 32 (`32.2–32.3`)
- **QUIC & HTTP/3:** Ch. 7 (`7.2.1`)
- **Race Conditions (`TOCTOU`, HTTP/2 Single-Packet Attack):** Ch. 23 (`23.3.1`)
- **ReBAC (`Zanzibar`, `OpenFGA`, `Zookies`):** Ch. 12 (`12.2`)
- **Risk-Based Vulnerability Triage (KEV/EPSS/VEX):** Ch. 32 (`32.1`, `32.4.2`)
- **Rowhammer & Fault Injection:** Ch. 16 (`16.3.2`)
- **Saltzer–Schroeder Principles & Security Economics:** Ch. 1 (`1.2–1.3`)
- **SAST (`Semgrep`), DAST, IAST & Paved Roads:** Ch. 24 (`24.1`, `24.3`)
- **SBOM (`CycloneDX`/`SPDX`), SLSA L3, Sigstore & `xz Utils`:** Ch. 25 (`25.1–25.4`)
- **Session Management (`__Host-` Cookies, Rotation, DBSC):** Ch. 10 (`10.1`, `10.3.3`)
- **Side Channels (Timing, Cache, Spectre/Meltdown):** Ch. 5 (`5.3`), Ch. 16 (`16.3.1`)
- **SPIFFE/SPIRE, Workload Identity & Vault Dynamic Secrets:** Ch. 13 (`13.3`)
- **SSRF, DNS Rebinding & Webhook HMACs:** Ch. 22 (`22.1`, `22.3.2`, `22.4.2`)
- **STRIDE, DFDs & Threat Modeling as Code (`pytm`, Threagile):** Ch. 2 (`2.1–2.3`)
- **TLS 1.3 Key Schedule, 0-RTT, mTLS & Terrapin:** Ch. 7 (`7.1–7.4`)
- **TPM 2.0, Measured Boot & RATS Remote Attestation:** Ch. 16 (`16.1`)
- **WireGuard, Wi-Fi WPA3-SAE & 5G SUCI:** Ch. 17 (`17.1.3`, `17.3.2–17.3.3`)
- **Zero Trust (NIST SP 800-207, CISA ZTMM v2.0, BeyondCorp):** Ch. 13 (`13.1`)
