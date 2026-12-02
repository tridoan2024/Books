# Appendix E: MS Capstone Project Catalog & PhD Open Research Problems

> **Part:** Appendices
> **Purpose:** Curated semester-long MS engineering capstone projects and doctoral-level open research frontiers spanning all eight parts of *Cybersecurity Foundations*.

---

Graduate education in cybersecurity bridges two complementary goals: building systems whose defensive invariants hold under realistic adversarial testing (the **MS Engineering Track**) and discovering new primitives, proofs, or empirical bounds where existing defenses fail structurally (the **PhD Research Track**). This appendix organizes concrete capstones and dissertation-grade open problems drawn from across Chapters 1–33.

---

## E.1 MS Capstone Project Catalog (12–15 Week Team Deliverables)

Each capstone assumes a 2–4 student team working in an isolated local or cloud-sandbox environment (Appendix B). Every project requires four formal deliverables: (1) a versioned threat model as code (`pytm` or Threagile, Chapter 2); (2) an automated adversarial exploit test suite proving baseline failure; (3) the hardened implementation; and (4) CI verification and telemetry dashboards.

| Capstone ID | Project Title | Primary Chapters | Core Deliverable & Adversarial Acceptance Criteria |
|---|---|---|---|
| **MS-01** | **Zero-Trust Multi-Tenant Control Plane with ReBAC & Cedar** | Ch. 2, 10–13, 23 | Build a multi-tenant document/API platform using OAuth 2.1 + PAR + DPoP tokens, OpenFGA/SpiceDB Zookie-consistent ReBAC, AWS Cedar policies verified with Z3 equivalence checks, and PostgreSQL RLS. Acceptance: 0 cross-tenant leaks under concurrent revoke-and-read races and HTTP/2 single-packet bursts. |
| **MS-02** | **Fail-Closed Service Mesh & SPIFFE Workload Identity Lab** | Ch. 1, 7, 13, 18 | Deploy Kubernetes services authenticated solely via SPIRE X.509 SVIDs and Cilium eBPF L7 NetworkPolicies, enforcing Kyverno admission checks and Pod Security Admission `restricted`. Acceptance: eliminate all static secrets (`Gitleaks` clean) and block simulated pod-escape lateral movement and IMDS pivoting. |
| **MS-03** | **Post-Quantum Hybrid TLS & CBOM Migration Toolkit** | Ch. 5–8 | Implement a Cryptographic Bill of Materials (CBOM) scanner plus an OpenSSL 3.x / `oqsprovider` reverse proxy terminating `X25519MLKEM768` and issuing short-lived ACME certificates. Acceptance: benchmark handshake size/CPU latency across simulated packet loss and verify ClientHello middlebox handling. |
| **MS-04** | **Memory-Safe Parser Migration & Continuous Fuzzing Pipeline** | Ch. 14–15 | Isolate a vulnerable C/C++ network or media parser inside a seccomp-bpf + Landlock sandbox, uncover UAF/overflow bugs via libFuzzer + ASan/UBSan, then rewrite the parser in safe Rust wrapped behind an FFI boundary. Acceptance: zero ASan crashes after 24-hour corpus fuzzing and verified syscall denial (`SIGSYS`/`EPERM`) on escape attempts. |
| **MS-05** | **Confidential AI Inference Gateway with Hardware Attestation** | Ch. 6, 16, 27 | Prototype a Secure Key Release (SKR) service that validates simulated/hardware TPM 2.0 or AMD SEV-SNP/Intel TDX RATS attestation quotes (RFC 9334) before releasing DEKs to decrypt `safetensors` model weights. Acceptance: reject replayed nonces, stale PCR quotes, and tampered model manifests. |
| **MS-06** | **Hermetic SLSA Build L3 Software Factory** | Ch. 24–26 | Construct an end-to-end CI/CD pipeline using ephemeral runners, 40-char SHA-pinned actions, OIDC cloud federation, CycloneDX SBOM generation, VEX reachability filtering, and Sigstore Cosign keyless signing gated at admission. Acceptance: demonstrate automated rejection of a simulated `pull_request_target` injection and unsigned image deploy. |
| **MS-07** | **Capability-Isolated Agentic AI Workspace (ASI01–ASI10 Hardening)** | Ch. 21, 28, 29 | Build an enterprise email/document assistant with Dual-LLM / taint separation, per-user RAG vector ACL pre-filtering, pinned MCP manifests, gVisor/Firecracker code sandboxing, and egress allowlisting. Acceptance: pass a 50-case indirect prompt injection, memory poisoning, and exfiltration red-team benchmark with 0 unauthorized side effects. |
| **MS-08** | **Detection-as-Code, EPSS/KEV Triage & Cloud Forensics Pipeline** | Ch. 30–32 | Stand up an OCSF structured telemetry collector, Git-tested Sigma/YARA rule pipeline backed by Atomic Red Team fixtures, an EPSS+KEV+VEX vulnerability prioritizer, and a CloudTrail + Volatility RAM super-timeline reconstruction workbook. Acceptance: detect simulated IAM escalation and SSRF pivot within 60 seconds and achieve <2% false-positive rate on benign corpus. |

---

## E.2 PhD Open Research Problems (Dissertation Frontiers)

Whereas MS capstones integrate known best-practice defenses cleanly, the open problems below reflect genuine scientific gaps where current theory, tooling, or hardware-software contracts remain incomplete.

### Part I & II: Threat Modeling, Verification & Post-Quantum Systems
1. **Soundness and Drift Detection in Continuous Threat-Model-as-Code (Ch. 2, 18):** Can static analysis over Infrastructure-as-Code (Terraform, Kubernetes manifests, IAM graphs) and application call graphs automatically infer an up-to-date Data-Flow Diagram and prove *absence* of unmediated trust-boundary crossings across microservice PR diffs?
2. **Compositional Verification Across Hardware, Kernel, and Application Boundaries (Ch. 3, 14, 16):** Formal proofs exist separately for TLS 1.3 (ProVerif), Cedar policies (Lean/SMT), and microkernels (seL4). How do we compose machine-checked security guarantees across speculative-execution hardware contracts, Linux/eBPF isolation, and distributed application state without intractable proof explosion?
3. **Post-Quantum PKI & Verifiable Lattice Side-Channel Resistance (Ch. 6, 8):** Given ML-DSA/SLH-DSA signature sizes (kilobytes rather than 64 bytes) and Certificate Transparency log amplification, how can web PKI and constrained IoT/BGPsec protocols adopt post-quantum authentication without breaking MTU limits or latency budgets? Simultaneously, how can verified compilers (like Jasmin/Fiat-Crypto) guarantee constant-time, fault-resistant polynomial arithmetic and rejection sampling for lattice schemes?

### Part III & IV: Identity, Isolation & Hardware Foundations
4. **Global Sub-Second Token Revocation Without Central Bottlenecks (Ch. 10, 12):** Can distributed authorization and sender-constrained token architectures achieve bounded sub-second revocation propagation across edge POPs while preserving offline availability during control-plane partitions?
5. **Automated C-to-Idiomatic-Rust Transpilation & CHERI Adoption Economics (Ch. 15):** Large-scale memory-safety transitions remain bottlenecked by legacy C/C++ codebases. How can program synthesis paired with formal equivalence checking (and LLM-assisted refactoring guarded by differential fuzzing) convert unsafe pointer-heavy C into minimal-`unsafe` idiomatic Rust while preserving ABI and performance contracts?
6. **Speculation-Safe Hardware-Software Contracts & Rollback-Proof TEEs (Ch. 16):** Current CPU ISAs hide speculative execution behind microarchitectural abstractions that repeatedly leak secrets across enclave and VM boundaries. What minimal ISA extensions and verified compiler passes eliminate transient-execution leakage cleanly without 30%+ performance penalties?

### Part V & VI: Web Parsers, Program Analysis & Supply Chain
7. **Automated Differential Fuzzing & Equivalence Checking of Polyglot Parsers (Ch. 20, 22):** HTTP smuggling, URL SSRF bypasses, SAML XML signature wrapping, and mXSS all arise because two parsers interpret identical bytes differently. Can grammar-guided differential fuzzing and symbolic transducer analysis automatically discover and patch parser discrepancies across heterogeneous proxy/backend stacks?
8. **Sound Call-Graph Reachability in Dynamic & Polyglot Ecosystems (Ch. 24, 25):** VEX reachability fails when dynamic dispatch, reflection, eval, or monkey-patching in Python/JS/Java hides true call paths. How do we combine lightweight static summaries with runtime coverage/eBPF attestations to establish *statistically bounded* non-reachability guarantees for transitive CVEs?

### Part VII & VIII: AI Security, Privacy & Cyber Resilience
9. **Formal Information-Flow Control (IFC) for Autonomous LLM Agents (Ch. 28):** Because natural-language tokens lack an unambiguous context-free grammar boundary between instructions and data, prompt injection cannot be patched at the prompt layer. Can capability-based Dual-LLM / IFC architectures (such as CaMeL and FIDES) be generalized to multi-turn planning, multimodal inputs, and stateful memory without crippling agent utility on open-ended tasks?
10. **Auditing Differential Privacy & Unlearning Implementations for Floating-Point & Timing Leakage (Ch. 27, 29):** Theoretical $(\epsilon, \delta)$-DP proofs assume exact real arithmetic, yet IEEE-754 floating-point rounding and non-constant-time noise sampling routinely leak bits about single records. Similarly, how can organizations verify cryptographically that a specific training sample's influence has been removed (verifiable machine unlearning) in large foundation models?
11. **Provenance-Graph Intrusion Detection Against Adaptive Living-off-the-Land Adversaries (Ch. 30, 31):** Enterprise EDR/audit telemetry forms massive causal provenance graphs, yet ML graph anomaly detectors struggle against adaptive adversaries who mimic benign admin workflows (`Volt Typhoon`). How can detection models bound false alarms under severe class imbalance while maintaining provable evasion resistance and automated clean-state recovery verification?
