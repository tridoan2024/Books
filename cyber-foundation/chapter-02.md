# Chapter 2: Threat Modeling & Adversary Formalization

> **Part:** Part I — Foundations, Threat Modeling & Formal Security
> **Thesis:** Threat modeling is a repeatable engineering discipline that surfaces design flaws before code exists and stays alive as versioned, reviewable artifacts.
> **Target Depth:** Graduate Textbook + Senior Security Engineering Reference (~4,500 words)
> **Prerequisites:** Chapter 1 (Assets, Trust Boundaries, Attack Surface) | **Sets Up:** All Domain Chapters (Chapters 7–32), Chapter 33 (Research Threat Models)

---

Most organizations treat architecture diagrams as communication aids for onboarding new hires: clean boxes connected by unlabeled arrows over an implicit cloud background. When a security reviewer asks how a compromised webhook worker or an untrusted pull request reaches an administrative database, those boxes and arrows offer no answer because they omit privilege domains, identity bindings, and failure transitions. Teams then fall back on late-stage penetration tests and static scanners, discovering structural authorization gaps or missing trust boundaries only after months of implementation have ossified around flawed assumptions.

Threat modeling closes that gap by turning security design review into a deterministic engineering workflow. Rather than brainstorming scary scenarios at a whiteboard once a year, disciplined teams decompose systems into explicit data flows and trust boundaries, enumerate threats systematically against formal adversary models, link every finding to verifiable engineering controls, and encode the model in version control so architecture drift triggers automated review in pull requests.

---

## 2.1 System Decomposition & Trust Modeling

You cannot enumerate threats against a system whose components, state transitions, and external dependencies are undefined. Effective decomposition strips away marketing labels and isolates exactly where data crosses between domains of unequal authority.

### 2.1.1 Data-Flow Diagrams (DFDs) & Trust-Boundary Mapping

**What.** A security-oriented **Data-Flow Diagram (DFD)** models a system using five constrained primitives: **External Entities** (users, third-party APIs, attacker-controlled peers outside our control), **Processes** (running code, services, workers, browser scripts that transform or route data), **Data Stores** (databases, caches, object buckets, queues, configuration files at rest), **Data Flows** (directed, numbered channels carrying bytes between primitives), and **Trust Boundaries** (dashed contours separating regions with different privilege, tenant isolation, or adversarial control).

**Why (Formal & Adversarial Lens).** Threat enumeration is only as complete as the boundary crossings captured on the diagram. If two services run in the same Kubernetes namespace without mTLS or network policy, drawing a firewall box between them creates a false sense of segmentation; conversely, omitting an outbound HTTP client's reachability to cloud metadata (`169.254.169.254`) hides an SSRF pivot (Chapter 22). Numbering every flow (`DF-1`..`DF-N`) and every boundary (`TB-1`..`TB-M`) establishes traceability: a reviewer can verify mechanically that every numbered flow crossing a numbered boundary has been evaluated for spoofing, tampering, and unauthorized disclosure.

**How.** Construct DFDs hierarchically—starting with a Context Diagram (Level 0) showing the system as a single process interacting with external actors, then expanding into Level 1/Level 2 subsystems whenever a process parses complex untrusted input or holds elevated credentials. Label every arrow with the *protocol*, *authentication mechanism*, and *data sensitivity* rather than vague nouns.

```mermaid
flowchart LR
    subgraph Ext["External Untrusted Zone"]
        TenantUser["External Entity: Tenant Admin Browser"]
        WebhookDest["External Entity: Customer Webhook Endpoint"]
    end

    subgraph Edge["DMZ / Edge Trust Boundary (TB-1)"]
        GW["Process: API Gateway<br/>TLS 1.3 + JWT Verify"]
    end

    subgraph Core["Application Tier (TB-2)"]
        API["Process: Control-Plane API<br/>Tenant AuthZ + Enqueue"]
        Worker["Process: Async Webhook Worker<br/>Outbound HTTP Fetcher"]
        Queue[("Data Store: Job Queue<br/>Redis / SQS")]
    end

    subgraph Data["Privileged Data & Cloud Plane (TB-3)"]
        DB[("Data Store: Multi-Tenant Postgres<br/>RLS Enforced")]
        Vault[("Data Store: Secrets Vault<br/>HMAC Signing Keys")]
        IMDS["External/Platform: Cloud IMDS<br/>169.254.169.254"]
    end

    TenantUser -->|"DF-1: HTTPS POST /webhooks (Bearer JWT) [TB-1]"| GW
    GW -->|"DF-2: mTLS + Verified Claims [TB-2]"| API
    API -->|"DF-3: Parameterized SQL + tenant_id [TB-3]"| DB
    API -->|"DF-4: Enqueue Delivery Event"| Queue
    Queue -->|"DF-5: Dequeue Payload + target_url"| Worker
    Worker -->|"DF-6: Fetch Signing Secret [TB-3]"| Vault
    Worker -->|"DF-7: HTTPS POST + HMAC Signature [TB-2->Ext]"| WebhookDest
    Worker -.->|"DF-8: Unmediated Egress if No Proxy [TB-3 Bypass]"| IMDS
```

**Edge Cases & Failure Modes.** Three decomposition mistakes recur in production reviews. First, teams treat message queues (`DF-4`/`DF-5`) and caches as trusted internal plumbing; if an upstream bug writes attacker-controlled JSON or deserialization gadgets into Redis, the downstream worker becomes a confused deputy (Chapter 22). Second, teams omit **administrative and CI/CD control planes** (deployment pipelines, feature-flag portals, support impersonation tools) from application DFDs, leaving Tier-0 compromise paths unmodeled (Chapters 13, 26). Third, serverless and event-driven systems hide implicit data stores (S3 buckets, dead-letter queues, telemetry sinks) that persist PII or bearer tokens outside primary databases.

---

### 2.1.2 Sequence, State-Machine & Dependency Views

**What.** DFDs capture *spatial* trust boundaries at a point in time, but they compress away **temporal ordering**, **protocol state transitions**, and **transitive build/runtime supply chains**. Complex security reviews pair DFDs with three complementary views: **Sequence Diagrams** (showing exact multi-party message exchanges, redirects, and token bindings), **State-Machine Diagrams** (capturing legal vs. illegal lifecycle transitions such as login, MFA step-up, checkout, and refund), and **Dependency Graphs** (mapping third-party packages, container base images, SaaS IdPs, and AI tool/MCP servers).

**Why.** Many high-severity vulnerabilities are structurally invisible on a DFD. Consider OAuth 2.0 Authorization Code redirection (Chapter 11) or HTTP/2 single-packet race conditions on coupon redemption (Chapter 23): every component and arrow on the DFD is correctly encrypted and authenticated, yet an attacker exploits an out-of-order state transition, a missing `state`/`nonce` binding across redirects, or two concurrent requests hitting a check-then-act window simultaneously. Similarly, a DFD of a Python service rarely shows that `pip install` pulled a typosquatted dependency whose `setup.py` executed arbitrary code inside the CI runner (Chapter 25).

**How.** Use the diagram type matched to the risk class:

- **Sequence diagrams** whenever a workflow spans $\ge 3$ parties (browser + client backend + IdP; or user + LLM planner + external RAG + MCP server) to expose mix-up, CSRF, and indirect prompt injection paths.
- **State machines** whenever money, privilege, cryptographic keys, or multi-step approvals mutate state, explicitly documenting invalid transitions (`PAID -> REFUNDED -> REFUNDED` or `UNVERIFIED -> ADMIN`).
- **Software & Identity Dependency Graphs** tracing every transitive package, external webhook, and IAM role chain (`iam:PassRole`, Chapter 13) capable of executing code or minting credentials.

**Edge Cases & Failure Modes.** Over-diagramming kills adoption: maintaining four hand-drawn diagrams per microservice causes documentation rot within a sprint. Keep one lightweight DFD per service boundary, reserve sequence/state diagrams for authentication, payment, and agentic tool flows, and generate dependency graphs automatically from lockfiles and SBOMs (Chapter 25).

---

### 2.1.3 Scoping Assumptions & Out-of-Scope Risks

**What.** Every threat model covers a bounded system under stated **trust assumptions**—premises taken as axioms during that review (for example, *"Host Linux kernels are patched and uncompromised"* or *"PostgreSQL enforces Row-Level Security policies as configured"*). Explicitly recording assumptions, out-of-scope components, and prerequisite dependencies prevents silent security blind spots across teams.

**Why.** A threat model without explicit assumptions mixes verified guarantees with wishful thinking. Worse, assumptions expire silently when infrastructure changes: assuming *"all services run in an isolated private subnet"* holds until someone attaches a public Application Load Balancer or enables multi-region peering. Explicit assumptions transform implicit bets into testable triggers for re-review.

**How.** Maintain a concise structured header block in every versioned threat model file (`THREAT_MODEL.md` or YAML):

```yaml
scope:
  system: "webhook-delivery-control-plane"
  owner: "platform-security@example.internal"
  review_commit: "a41c9f2"
assumptions:
  - id: ASM-1
    statement: "Edge API Gateway validates RS256 JWTs against pinned IdP JWKS before forwarding."
    revisit_if: "Any service is exposed directly without API Gateway or JWT issuer changes."
    linked_chapter: "Ch. 10"
  - id: ASM-2
    statement: "Webhook Worker runs in an egress-isolated subnet blocking RFC1918 and 169.254.0.0/16."
    revisit_if: "Worker moves to shared VPC or gains direct internet routing."
    linked_chapter: "Ch. 22"
out_of_scope:
  - "Physical compromise of cloud provider hypervisors (addressed by provider attestation / Ch. 16)."
  - "End-user workstation malware stealing browser session cookies (mitigated separately via DPoP / Ch. 10)."
```

**Edge Cases & Failure Modes.** Teams routinely abuse "out of scope" as a dumping ground for hard problems—for instance, declaring *"compromised tenant credentials"* or *"malicious retrieved documents"* out of scope in a multi-tenant SaaS or RAG application. An assumption is legitimate only when a specific upstream owner or orthogonal control explicitly owns that boundary; otherwise it is an unmitigated gap disguised as scope hygiene.

---

## 2.2 Threat Identification Methodologies

Structured frameworks prevent threat modeling from degenerating into ad-hoc memory recall. Each methodology answers a slightly different question: STRIDE asks *"what can go wrong on this diagram?"*, Attack Trees ask *"how does an attacker reach a goal?"*, LINDDUN asks *"how does this leak personal privacy?"*, and ATT&CK/CWE bind abstract threats to real-world adversary behavior and code weaknesses.

### 2.2.1 STRIDE & STRIDE-per-Element

**What.** **STRIDE**—developed at Microsoft—categorizes six foundational threat classes aligned with the security properties from Chapter 1: **S**poofing (violating authenticity), **T**ampering (violating integrity), **R**epudiation (violating accountability/non-repudiation), **I**nformation Disclosure (violating confidentiality), **D**enial of Service (violating availability), and **E**levation of Privilege (violating authorization). **STRIDE-per-Element** sharpens brainstorming by mapping each DFD primitive type to the specific STRIDE categories that empirically apply to it.

**Why.** Applying all six STRIDE letters blindly to every arrow and box produces repetitive checklists (`O(N * 6)` noise) that exhaust engineering teams. STRIDE-per-Element focuses attention on high-signal failure modes—for example, a passive data store cannot itself *spoof* an identity or *elevate* privileges, whereas a *process* executing untrusted data faces all six threats.

**How.** Walk each numbered element on your DFD systematically using the mapping table below, citing concrete failure mechanisms from this textbook:

| DFD Element Type | Applicable STRIDE Threats | Concrete Engineering Failure Examples | Primary Book Cross-Reference |
|---|---|---|---|
| **External Entity** | **S**, **R** | Spoofed client IP/header (`X-Forwarded-For`); user denies initiating wire transfer without signed receipt | Ch. 6 (Signatures), Ch. 9–11 (AuthN/OIDC) |
| **Process** | **S, T, R, I, D, E** | Process impersonation (missing mTLS); memory corruption/RCE; unlogged admin mutation; stack-trace leak; ReDoS/unbounded parsing; `sudo`/IAM role escalation | Ch. 14–15 (OS/Memory), Ch. 21–24 (AppSec) |
| **Data Flow** | **T, I, D** | Active MITM packet modification; plaintext/unauthenticated TLS downgrade; UDP amplification or slowloris connection exhaustion | Ch. 5 (AEAD), Ch. 7 (TLS 1.3), Ch. 17 (Network) |
| **Data Store** | **T, I, D** (plus **R** for audit logs) | SQLi/BOLA altering another tenant's rows; unencrypted backups/S3 bucket exposure; connection-pool/disk exhaustion; mutable log tampering | Ch. 18 (Cloud), Ch. 21–23 (SQLi/BOLA), Ch. 30 (Logs) |

**Edge Cases & Failure Modes.** Two caveats govern STRIDE-per-Element. First, **Trust Boundaries** themselves do not appear in the four-row table above, yet boundary omissions (missing PEP enforcement on an internal health port, or an LLM mixing system prompts with retrieved text) are the #1 real-world architectural bug. Always review every `TB-i` boundary transition explicitly. Second, STRIDE predates statistical AI threats (model inversion, training poisoning, indirect prompt injection); treat AI/agentic components using MITRE ATLAS and OWASP ASI01–ASI10 alongside STRIDE (Chapters 27–28).

---

### 2.2.2 PASTA, Attack Trees & Kill Chains

**What.** While STRIDE is **system-centric** (starting from architecture elements), **Attack Trees** and **PASTA** (Process for Attack Simulation and Threat Analysis) are **attacker- and risk-centric**. An attack tree places an adversary's concrete objective at the root (for instance, *"Exfiltrate Tenant Customer Database"*) and decomposes sub-goals downward using logical `AND` (all sub-steps required) and `OR` (any single sub-step suffices) nodes annotated with estimated cost, required skill, and detection probability. PASTA organizes threat modeling into seven progressive stages connecting business objectives and compliance requirements down to technical architecture, threat intelligence, vulnerability mapping, attack trees, and residual risk scoring.

**Why.** A flat list of 40 STRIDE findings fails to tell engineering leadership which single control blocks an entire multi-step breach chain. Attack trees reveal **chokepoints**—`AND` subtrees or shared intermediate nodes where one structural mitigation (such as enforcing IMDSv2 + egress proxy, or phishing-resistant FIDO2) neutralizes multiple upstream attack branches simultaneously.

**How.** Construct attack trees for your crown-jewel assets rather than minor utilities. Propagate attributes bottom-up: for an `OR` node, attacker cost equals $\min_i C_i$; for an `AND` node, attacker cost equals $\sum_i C_i$ (assuming independent sub-steps).

```mermaid
flowchart TD
    Root["Goal: Exfiltrate Multi-Tenant Customer Records"]
    Root -->|OR| B1["Branch 1: Pivot via Webhook SSRF"]
    Root -->|OR| B2["Branch 2: Exploit API BOLA / SQLi"]
    Root -->|OR| B3["Branch 3: Compromise CI/CD Pipeline"]

    B1 -->|"AND"| B1a["Submit internal webhook URL<br/>(Low cost: $0, Unauthenticated)"]
    B1 -->|"AND"| B1b["Read IMDSv1 IAM Creds<br/>(Blocked by IMDSv2 + Egress Proxy)"]

    B2 -->|"OR"| B2a["Missing tenant predicate on /export<br/>(Blocked by Postgres RLS + Tests)"]
    B2 -->|"OR"| B2b["Raw SQL string concatenation<br/>(Blocked by Parameterized Queries)"]

    B3 -->|"AND"| B3a["Inject via pull_request_target<br/>(Blocked by PR isolation)"]
    B3 -->|"AND"| B3b["Steal long-lived Cloud Deploy Key<br/>(Eliminated by short-lived OIDC)"]
```

**Edge Cases & Failure Modes.** Attack trees easily overfit to known exploits while missing novel combinations. Additionally, summing costs at `AND` nodes underestimates attackers when one exploited primitive (such as arbitrary file read) simultaneously leaks credentials needed for the next step. Revisit attack trees whenever new capabilities (like autonomous AI tool access) add fresh `OR` branches to the root goal.

---

### 2.2.3 LINDDUN Privacy Threat Modeling

**What.** **LINDDUN** is a systematic privacy threat-modeling methodology structured identically to STRIDE over DFDs, covering seven privacy threat categories: **L**inking (correlating two records/actions to one individual without knowing their name), **I**dentifying (determining a user's real identity from pseudonymous data), **N**on-repudiation (inability to plausibly deny an action—desirable for financial audits, *harmful* for whistleblowers or confidential voting), **D**etecting (learning whether a subject exists in a dataset, such as membership inference), **D**isclosing (unauthorized exposure of personal data), **U**nawareness (collecting/sharing data without transparent user control), and **N**on-compliance (violating statutory purpose, retention, or deletion guarantees).

**Why.** Security encryption and strict authentication do not automatically satisfy privacy. An application can encrypt all traffic with TLS 1.3 and enforce perfect JWT authorization while still logging raw IP addresses alongside user query vectors, allowing third-party analytics SDKs to link sessions across contexts, or retaining deleted users' PII inside vector embeddings and SIEM archives indefinitely (Chapter 29).

**How.** Pair LINDDUN selectively with STRIDE on every DFD data store and external flow carrying personal data, telemetry, or ML training inputs. Where STRIDE asks *"can an unauthorized party alter or read `DF-3`?"*, LINDDUN asks *"even if `DF-3` is authorized, is every field strictly necessary for the stated purpose, how long is it retained, and can an analyst join `Data Store A` with `Log Lake B` to re-identify users?"*

**Edge Cases & Failure Modes.** Security and privacy requirements directly collide around **Non-repudiation** and **Audit Logging**. Threat models must explicitly arbitrate that tension: retain tamper-evident, pseudonymized or retention-bounded security telemetry for intrusion detection (Chapter 30), while avoiding raw PII/credentials in logs and supporting cryptographic erasure (`crypto-shredding`, Chapter 6) or differential privacy (Chapter 29) for analytics.

---

### 2.2.4 Operationalizing MITRE ATT&CK & CWE

**What.** **STRIDE** and **LINDDUN** identify architectural failure categories, whereas **MITRE ATT&CK** (tactics and real-world adversary techniques), **MITRE ATLAS** (adversarial ML/LLM techniques), and **CWE** (Common Weakness Enumeration, software/design defect identifiers) anchor abstract threats to concrete adversary telemetry and engineering remediation patterns.

**Why.** Telling an engineering squad *"mitigate Information Disclosure on `DF-2`"* leaves implementation ambiguous. Mapping that threat to **CWE-639** (*Authorization Bypass Through User-Controlled Key / IDOR*) and **ATT&CK T1552.005** (*Cloud Instance Metadata API*) ties the threat directly to an exact Semgrep lint rule, a specific regression unit test, and a CloudTrail/Falco detection rule (Chapter 30).

**How.** Annotate every threat-model finding with three cross-reference fields:
1. **Architectural Threat Category** (STRIDE/LINDDUN class for completeness checking).
2. **Weakness ID (CWE / OWASP 2025)** pointing engineers to structural code patterns (e.g., `CWE-918` SSRF, `CWE-89` SQLi, `CWE-347` Improper Verification of Cryptographic Signature).
3. **Adversary Technique (ATT&CK / ATLAS)** linking preventive controls to defensive detection rules so purple-team validation can verify whether an unprevented threat still fires an alert.

**Edge Cases & Failure Modes.** Never invert the workflow by treating an ATT&CK technique matrix as a substitute for a system-specific threat model. ATT&CK catalogs *how* attackers operate across enterprise environments; without a DFD of your own application's trust boundaries, teams over-index on sensational endpoint techniques while missing domain-specific business-logic and multi-tenant authorization flaws.

---

## 2.3 Adversary Capability Formalization & Threat Modeling as Code

Informal prose like *"a hacker might intercept the request"* makes it impossible to test whether a defense works. To reason rigorously across protocols, cloud architectures, and software factories, engineers formalize *who* the adversary is and *what* primitives they control—then automate threat-model verification inside Git workflows.

### 2.3.1 Adversary Models: Dolev–Yao, Insider, Supply-Chain & Nation-State

**What.** An **adversary model** specifies the computational power, network position, initial credentials, physical access, and collusion limits granted to the attacker. Rather than designing against a magical omniscient opponent—or conversely a naive script kiddie—engineers evaluate controls against explicit adversary classes calibrated to system criticality.

**Why.** A defense validated only against a passive eavesdropper collapses instantly against an active MITM or a malicious tenant. Conversely, assuming a nation-state attacker with physical DRAM probing (Chapter 16) for a public marketing blog wastes engineering budget on hardware tamper meshes when basic TLS and patching solve the real risk.

**How.** Use the standardized six-tier adversary taxonomy established in the Front Matter across every architectural review:

| Adversary Class | Capabilities & Access Surface | Out-of-Scope / Bounded Limits | Representative Defenses |
|---|---|---|---|
| **Passive Eavesdropper** | Reads all packets on untrusted LAN/WAN links; collects ciphertexts and metadata (size, timing, SNI) | Cannot drop, modify, or inject packets; cannot break standard AES-256/SHA-256 | TLS 1.3, hybrid PQC KEM (`X25519MLKEM768`), WireGuard, DoH/ECH (Ch. 7–8, 17) |
| **Dolev–Yao Active Network Attacker** | Full network control: intercepts, drops, delays, replays, reorders, and injects constructed terms | Idealized cryptography (no brute-force of keys without key leakage) | AEAD, nonces/timestamps, TLS 1.3 downgrade sentinels, RFC 9207 `iss` (Ch. 5, 7, 11) |
| **PPT Computational Adversary** | Polynomial-time queries to encryption, decryption, signing, and random oracles | Super-polynomial brute force; quantum attacks unless post-quantum model specified | IND-CCA2 AEAD, EUF-CMA signatures, ML-KEM/ML-DSA (Ch. 3, 5, 6, 8) |
| **Compromised Tenant / Unprivileged User** | Valid account/JWT in Tenant A, browser tab in evil origin, or unprivileged local/pod shell | Cannot access Tenant B secrets directly unless authZ, sandbox, or CPU isolation fails | ReBAC/Cedar/RLS, seccomp/Landlock, K8s restricted PSA, CSP/SOP (Ch. 12, 14, 18, 20–23) |
| **Malicious Insider & Supply-Chain** | Controls a third-party OSS package, CI plugin/runner, MCP server, or holds scoped admin privileges | Bounded by two-person review, hardware attestation, and separation of duties | SLSA L3, Sigstore, SHA-pinned CI, OIDC, JIT elevation, Vault leases (Ch. 12–13, 25–26) |
| **Adaptive ML / Agentic Adversary** | Crafts $\ell_p$-bounded adversarial inputs, poisoned RAG docs, or indirect prompt injections in external data | Cannot alter model weights or deterministic policy code at runtime | Capability/Dual-LLM isolation, RAG ACL pre-filters, adversarial training (Ch. 27–29) |

**Edge Cases & Failure Modes.** Watch for **adversary escalation via composition**: an unprivileged external user (Tier 4) who exploits an open `pull_request_target` workflow (Chapter 26) or an unisolated MCP tool (Chapter 28) promotes themselves into a Supply-Chain or Privileged Insider adversary within seconds. Threat models must check whether compromising a lower-tier boundary grants capabilities belonging to a higher-tier adversary.

---

### 2.3.2 Threat Modeling as Code (Threagile, pytm, CI Gates)

**What.** **Threat Modeling as Code (TMaC)** represents components, data flows, trust boundaries, data classifications, and risk exceptions in declarative YAML or Python files committed directly beside application source and Terraform manifests. Static generators such as **`pytm`** (OWASP Python framework) and **Threagile** (YAML-driven agile threat modeling) compile those declarations into DFD visualizations, structured threat matrices, and machine-readable JSON diffs inside CI pipelines.

**Why.** Whiteboard diagrams stored in stale wiki pages fail two engineering tests: they cannot participate in code review (`git diff`), and they never alert security teams when a developer adds a new public endpoint, removes TLS on an internal queue, or integrates an unvetted external LLM API. Placing the threat model in the repository turns architectural changes into reviewable, testable diffs.

**How.** Below is a compact **Threagile-style YAML** declaration alongside a **`pytm` Python model** snippet demonstrating how trust boundaries and unencrypted flows fail automated CI checks:

```yaml
# threagile-model.yaml (excerpt for webhook control plane)
threagile_version: 1.0.0
title: Webhook Delivery Control Plane
trust_boundaries:
  dmz-boundary:
    id: tb-dmz
    type: network-dedicated-hoster
    technical_assets_inside: [api-gateway]
  app-boundary:
    id: tb-app
    type: execution-environment
    technical_assets_inside: [control-plane-api, webhook-worker]
technical_assets:
  control-plane-api:
    id: control-plane-api
    type: process
    technology: web-service-rest
    encryption: transparent
    data_assets_processed: [tenant-webhooks]
    communication_links:
      to-postgres:
        target: tenant-postgres
        protocol: sql-over-tls
        authentication: client-certificate
        authorization: enduser-identity-propagation
  webhook-worker:
    id: webhook-worker
    type: process
    technology: worker
    communication_links:
      to-customer-endpoint:
        target: customer-webhook
        protocol: https
        usage: business
```

And an equivalent **`pytm` Python script** that enforces automated policy assertions in CI (failing the build if any flow crosses a trust boundary unencrypted or handles `RESTRICTED` data without approved transport protocols):

```python
# threat_model_gate.py — requires pytm>=1.3.1
import sys
from pytm import TM, Boundary, Actor, Server, Datastore, Dataflow, Classification

def build_model() -> TM:
    tm = TM("Webhook Control Plane")
    tm.isOrdered = True

    ext_zone = Boundary("Public Internet")
    app_zone = Boundary("Application VPC")
    data_zone = Boundary("Privileged Data Plane")

    user = Actor("Tenant Admin", inBoundary=ext_zone)
    gw = Server("API Gateway", inBoundary=app_zone, OS="Linux", controls={"sanitizesInput": True})
    api = Server("Control Plane API", inBoundary=app_zone, OS="Linux")
    db = Datastore("Multi-Tenant Postgres", inBoundary=data_zone, isEncrypted=True, storesPII=True)

    Dataflow(user, gw, "DF-1: Create Webhook", protocol="HTTPS", isEncrypted=True,
             data=Classification.RESTRICTED)
    Dataflow(gw, api, "DF-2: Forward Verified Request", protocol="mTLS", isEncrypted=True,
             authenticatedWith=True, data=Classification.RESTRICTED)
    Dataflow(api, db, "DF-3: Scoped Tenant Write", protocol="PostgreSQL-TLS", isEncrypted=True,
             isSQL=True, data=Classification.SENSITIVE)
    return tm

def verify_boundary_invariants(tm: TM) -> list[str]:
    violations: list[str] = []
    for element in tm._flows:
        src_b = getattr(element.source, "inBoundary", None)
        dst_b = getattr(element.sink, "inBoundary", None)
        crosses_boundary = src_b is not dst_b
        if crosses_boundary and not element.isEncrypted:
            violations.append(f"UNENCRYPTED_BOUNDARY_FLOW: {element.name} ({src_b} -> {dst_b})")
        if crosses_boundary and element.data in (Classification.SENSITIVE, Classification.RESTRICTED):
            if element.protocol.upper() not in ("HTTPS", "MTLS", "POSTGRESQL-TLS"):
                violations.append(f"WEAK_PROTOCOL_ON_SENSITIVE_FLOW: {element.name} uses {element.protocol}")
    return violations

if __name__ == "__main__":
    model = build_model()
    errors = verify_boundary_invariants(model)
    if errors:
        for err in errors:
            print(f"[FAIL] {err}", file=sys.stderr)
        sys.exit(1)
    model.process()
```

**Edge Cases & Failure Modes.** TMaC solves drift only if the declared model stays coupled to real infrastructure. If a developer adds a Redis queue in Terraform (`terraform/redis.tf`) without updating `threat_model.py`, `pytm` still passes happily. Counter this in CI by running a lightweight structural reconciliation script checking that every Terraform/Kubernetes ingress, datastore, and IAM egress resource ID appears in the threat model registry (Chapter 4 and Appendix E.2 problem #1).

---

### 2.3.3 Prioritization, Risk Acceptance & Mitigation Verification

**What.** Enumerating fifty threats without prioritizing or resolving them breeds alert fatigue. Every identified threat in a model must resolve to exactly one auditable state: **Mitigated** (linked to a concrete code control, config baseline, and automated test), **Eliminated** (removed by simplifying architecture or deleting the feature), **Transferred** (explicitly delegated under contract), or **Accepted** (time-bound waiver signed by an accountable risk owner with an expiration date and compensating control, Chapter 4).

**Why.** Unverified mitigations create dangerous paper security. A threat table claiming *"SSRF mitigated by URL allowlist"* offers false comfort if the engineering team wrote a naive regex check bypassed by `http://127.0.0.1` or DNS rebinding (Chapter 22). Linking each threat ID (`TH-01`) directly to a negative adversarial test (`pytest test_ssrf_blocks_imds`) turns the threat model into a living specification.

**How.** Score threats using two orthogonal axes rather than vague "High/Medium/Low" intuition: **Exploitability / Exposure** (unauthenticated internet vs. insider-only, complexity, known public primitives) and **Blast Radius** (single user vs. cross-tenant control-plane compromise). Require blocking CI or launch-gate sign-off for any unmitigated threat enabling cross-tenant disclosure, RCE, or unauthenticated privilege escalation, and emit a structured threat ledger linking `threat_id -> control -> test_path -> owner -> expiry`.

**Edge Cases & Failure Modes.** Beware of **stale mitigations**: an engineering refactor removes an authorization decorator or changes an Nginx proxy header, silently breaking a control marked "Mitigated" six months earlier. Never mark a threat permanently closed based solely on a human comment; bind closure to passing automated regression tests on every CI run.

---

## 2.4 Case Study, Lab & Research Frontier

Theory only earns trust when applied to an architectural design under realistic pressure and verified empirically.

### 2.4.1 Case Study: Multi-Tenant SaaS Control-Plane Threat Model

**Context.** Consider an enterprise SaaS notification platform (**NotifyHub**) allowing organizations (`Tenant A`, `Tenant B`) to register HTTPS webhook endpoints triggered by billing and identity events. Version 1 launched cleanly with TLS at the load balancer, JWT authentication at the API gateway, and separate tenant IDs in PostgreSQL. During a sprint to support "custom integration templates," engineers added two seemingly minor features: (1) an optional user-supplied `preview_fetch_url` endpoint to test webhook payload formatting live in the browser, and (2) a shared Redis cluster caching organization metadata keyed solely by `org_slug` rather than `(tenant_uuid, org_slug)`.

**Failure Chain Across Unmodeled Trust Boundaries.** Neither addition triggered existing unit tests or SAST rules, yet a structured threat model over the updated DFD immediately surfaces three severe chained risks:

1. **Missing Egress Boundary (`STRIDE: I / E`, `CWE-918`, `ATT&CK T1552.005`):** The `preview_fetch_url` worker runs in the same flat VPC subnet as production services and queries `http://169.254.169.254/latest/meta-data/iam/security-credentials/` when an attacker submits a cloud metadata URL (or redirects `302 Found` from an attacker-owned domain to `169.254.169.254`). Because the worker's IAM role shares broad `s3:GetObject` permissions for webhook dead-letter archives across tenants, one SSRF leak compromises multi-tenant payloads.
2. **Shared Cache Key Confusion (`STRIDE: I / T`, `CWE-639`):** Because Redis keys only on `org_slug` and ignores `tenant_uuid` from the verified JWT, a newly created attacker org claiming a colliding or normalized slug overwrites or reads another tenant's cached routing policy—causing Tenant B's billing webhooks (including PII) to stream to Tenant A's endpoint.
3. **Missing Webhook HMAC Replay Protection (`STRIDE: S / T`, `CWE-294`):** Outbound webhooks sign the JSON body with `HMAC-SHA256(secret, body)` but omit a timestamp header, enabling an intermediary or compromised receiver from one endpoint to replay stale billing-confirmed events indefinitely.

**Architectural Remediation.** Updating the threat model forces structural invariants rather than fragile point patches: isolate the webhook fetcher inside a dedicated egress-only VPC enforcing DNS-pinned IP validation against RFC 1918/link-local ranges plus IMDSv2 hop-limit=1 (Chapter 22); scope all Redis keys strictly by immutable cryptographic `tenant_uuid` alongside PostgreSQL RLS (Chapter 23); and include `timestamp.body` inside the webhook HMAC signature with a 5-minute replay window (Chapter 5, Chapter 22).

---

### 2.4.2 Engineering Lab: Automated Threat-Model-as-Code Pipeline

**Objective.** Encode a service architecture in Python (`pytm`) inside `labs/ch02-threat-model-code/`, run an automated boundary-invariant CI gate, introduce an unencrypted/unauthenticated third-party integration simulating a developer PR, and verify the pipeline blocks the regression until remediated.

**Setup.** Inside the Chapter 1–2 Python virtual environment (Appendix B, `python3 -m venv .venv && .venv/bin/pip install pytm==1.3.1 pytest==8.3.4`), create `ch02_model.py` and `test_ch02_gate.py`:

```python
# ch02_model.py
from dataclasses import dataclass, field

@dataclass(frozen=True)
class TrustZone:
    name: str
    trust_level: int  # 0=Untrusted Internet, 1=DMZ, 2=App Tier, 3=Privileged Data

@dataclass(frozen=True)
class Component:
    id: str
    zone: TrustZone
    kind: str  # "actor" | "process" | "datastore"

@dataclass(frozen=True)
class Flow:
    id: str
    source: Component
    target: Component
    protocol: str
    encrypted: bool
    authenticated: bool
    data_class: str  # "public" | "internal" | "restricted"
    mitigations: tuple[str, ...] = field(default_factory=tuple)

def audit_architecture(flows: list[Flow]) -> list[str]:
    findings: list[str] = []
    for f in flows:
        crosses = f.source.zone != f.target.zone
        if crosses and f.data_class in ("internal", "restricted") and not f.encrypted:
            findings.append(f"{f.id}: unencrypted cross-zone flow ({f.source.id} -> {f.target.id})")
        if crosses and f.target.zone.trust_level > f.source.zone.trust_level and not f.authenticated:
            findings.append(f"{f.id}: unauthenticated inbound boundary crossing into {f.target.zone.name}")
        if f.source.id == "webhook-worker" and f.target.zone.trust_level >= 3:
            if "egress-ip-pinning" not in f.mitigations:
                findings.append(f"{f.id}: worker reaches high-trust zone without egress-ip-pinning")
    return findings
```

Now write `test_ch02_gate.py` comparing a baseline hardened model against a simulated PR that introduces an unauthenticated HTTP webhook-to-analytics flow and an unguarded metadata path:

```python
# test_ch02_gate.py
from ch02_model import TrustZone, Component, Flow, audit_architecture

Z_EXT = TrustZone("Internet", 0)
Z_APP = TrustZone("AppTier", 2)
Z_DATA = TrustZone("PrivilegedData", 3)

USER = Component("tenant-user", Z_EXT, "actor")
API = Component("control-api", Z_APP, "process")
WORKER = Component("webhook-worker", Z_APP, "process")
DB = Component("tenant-db", Z_DATA, "datastore")
IMDS = Component("cloud-imds", Z_DATA, "datastore")

def test_baseline_passes_security_gate():
    flows = [
        Flow("DF-1", USER, API, "HTTPS", encrypted=True, authenticated=True, data_class="restricted"),
        Flow("DF-2", API, DB, "PostgreSQL-TLS", encrypted=True, authenticated=True, data_class="restricted"),
    ]
    assert audit_architecture(flows) == []

def test_pr_diff_catches_regression():
    pr_flows = [
        Flow("DF-1", USER, API, "HTTPS", encrypted=True, authenticated=True, data_class="restricted"),
        Flow("DF-3", USER, WORKER, "HTTP", encrypted=False, authenticated=False, data_class="restricted"),
        Flow("DF-4", WORKER, IMDS, "HTTP", encrypted=False, authenticated=False, data_class="restricted"),
    ]
    findings = audit_architecture(pr_flows)
    assert len(findings) >= 4
    assert any("DF-3" in item and "unencrypted" in item for item in findings)
    assert any("egress-ip-pinning" in item for item in findings)
```

**Verification.** Execute `.venv/bin/pytest -q test_ch02_gate.py` and confirm `2 passed`. Extend the lab by wiring `threat_model_gate.py` (`pytm`) to output a Graphviz/DOT DFD (`python3 threat_model_gate.py --dfd | dot -Tsvg > dfd.svg`) and adding a check verifying that every Terraform/Docker service name in `docker-compose.yml` is registered in the Python component list.

**Edge Cases & Failure Modes.** Automated gates validate *declared invariants*, not unmodeled backdoors. If an engineer configures a local `0.0.0.0` debug port or bypasses the API gateway via direct container DNS without updating `flows`, the gate stays green. Pair TMaC gates with runtime network policies (Chapter 18) and IaC drift checks (Chapter 24).

---

### 2.4.3 MS Exercises & PhD Open Problems

#### MS Applied & Analytical Exercises

1. **STRIDE + LINDDUN Dual Assessment:** Draw a numbered Level-1 DFD (at least 5 processes/stores and 3 trust boundaries) for a university telehealth portal supporting patient video intake, prescription history, and AI consultation summarization. Produce a combined STRIDE-per-Element and LINDDUN matrix identifying at least 12 distinct threats mapped to specific `CWE` IDs and concrete mitigations.
2. **Quantitative Attack Tree:** Build an AND/OR attack tree for the root goal *"Forge an Administrative Action in a Cloud SaaS Platform"*. Assign realistic attacker monetary/time costs and detection probabilities to leaf nodes, compute minimum-cost attack paths before and after enabling FIDO2 passkeys + OIDC CI/CD federation, and identify the single highest-leverage chokepoint control.
3. **Adversary Escalation Audit:** Identify three mechanisms by which a Tier-4 adversary (*Compromised Single-Tenant User*) can escalate into a Tier-5 adversary (*Privileged Insider / Supply-Chain Attacker*) inside a shared Kubernetes + CI/CD development cluster, and specify the assumption-violation trigger for each.

#### PhD Open Research Problems

1. **Automated Soundness & Drift Detection Between IaC and Threat Models:** Current Threat-Modeling-as-Code tools require developers to maintain declarative models manually alongside Terraform, Kubernetes YAML, and application source code. How can static cross-language program analysis and IaC graph extraction automatically synthesize an accurate DFD on every commit and flag *newly introduced, undeclared trust-boundary crossings* with low false-positive rates?
2. **Completeness & Hallucination Bounds for LLM-Assisted Threat Modeling:** Large language models are increasingly deployed to draft STRIDE threat lists from design docs and codebases, yet they routinely hallucinate nonexistent controls or overlook subtle state-machine/parser-differential bugs. What formal evaluation benchmarks and neuro-symbolic verification loops (combining LLM hypothesis generation with deterministic graph/SMT checks) guarantee bounded recall on structural flaws?
3. **Compositional Threat Modeling Across Agentic & Cyber-Physical Boundaries:** Classical DFD boundaries assume deterministic components transform discrete messages. When an autonomous LLM agent (Chapter 28) or physical PLC feedback loop (Chapter 19) acts on probabilistic inferences derived from untrusted environments, how must threat-modeling formalisms evolve to capture continuous semantic and safety-coupling attacks?

---

## Key Takeaways

- **Decompose for privilege, not presentation:** Every DFD must number all flows and mark explicit trust boundaries where privilege, tenant identity, or adversarial exposure changes.
- **Use the right diagram for the bug class:** Pair spatial DFDs with sequence diagrams (federation, agentic tool calls), state machines (multi-step workflows), and dependency graphs (supply chain, IAM).
- **Make trust assumptions explicit and falsifiable:** Record what your threat model assumes (gateway JWT checks, kernel integrity, egress isolation) and specify exact architectural triggers that force re-review.
- **Combine complementary threat lenses:** Use STRIDE-per-Element for structural coverage, Attack Trees for chokepoint ROI, LINDDUN for privacy leaks, and CWE/ATT&CK/ATLAS to tie abstract risks to code tests and detections.
- **Specify the adversary explicitly:** Match defenses to concrete adversary models (passive eavesdropper, Dolev–Yao, PPT, compromised tenant, supply chain, adaptive ML) and watch for boundary-jumping escalation chains.
- **Treat threat models as tested code:** Keep TMaC artifacts in Git alongside source and IaC, enforce boundary invariants in CI, and bind every "mitigated" threat to automated regression tests.
