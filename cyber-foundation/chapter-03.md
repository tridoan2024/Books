# Chapter 3: Formal Security Models & Verification

> **Part:** Part I — Foundations, Threat Modeling & Formal Security
> **Thesis:** Testing proves the presence of bugs; formal models and machine-checked verification prove the absence of entire classes of security violations under stated assumptions.
> **Target Depth:** Graduate Textbook + Senior Security Engineering Reference (~4,800 words)
> **Prerequisites:** Chapter 1 (Security Properties), Chapter 2 (Adversary Models) | **Sets Up:** Chapter 7 (TLS 1.3 Proofs), Chapter 12 (Cedar/Policy Reasoning), Chapters 14–15 (Capabilities & Isolation)

---

A unit test suite executes a finite number of traces chosen by a human developer; an adaptive adversary explores the complement of those traces. Even fuzzers that generate millions of inputs per hour only sample an astronomical state space randomly, leaving corner-case protocol interleavings, multi-step policy interactions, and subtle integer or state-machine flaws undetected. When a vulnerability class carries catastrophic blast radius—such as breaking TLS 1.3 forward secrecy, bypassing cloud IAM policy evaluation, or corrupting kernel isolation—empirical testing alone cannot justify high assurance.

Formal security models replace informal intuition with mathematical specifications of subjects, objects, information flows, and attacker capabilities. Automated verification tools—symbolic protocol provers, SMT solvers, bounded model checkers, and interactive proof assistants—then exhaustively check whether *any* execution trace under the stated assumptions violates the security invariant. Crucially, formal verification never eliminates assumptions (hardware integrity, cryptographic hardness, or specification accuracy still matter), but it forces every assumption out into the open where engineers and auditors can scrutinize it directly.

---

## 3.1 Classical Access & Integrity Models

Before modern cloud IAM, Linux Security Modules, or relational Row-Level Security existed, security researchers established the mathematical boundaries of what authorization systems can decide, enforce, and preserve. Every contemporary access-control bug—from S3 bucket leaks to confused-deputy privilege escalation—echoes a theorem proved in the 1970s and 1980s.

### 3.1.1 Access Matrix, HRU Safety Problem & Undecidability

**What.** Lampson's **Access Matrix** models protection state at an instant as a tuple $(\mathcal{S}, \mathcal{O}, \mathcal{R}, M)$, where $\mathcal{S}$ is the set of active subjects (processes, users, service accounts), $\mathcal{O}$ is the set of passive objects (files, sockets, database rows, plus subjects themselves when one process signals or debugs another), $\mathcal{R}$ is the finite set of rights (`read`, `write`, `execute`, `own`), and each matrix cell $M[s, o] \subseteq \mathcal{R}$ specifies the rights subject $s$ holds over object $o$. Because the matrix is sparse, systems store it either by **columns**—**Access Control Lists (ACLs)** attached to each object—or by **rows**—**Capabilities** held by each subject.

**Why (Formal & Adversarial Lens).** Static matrices are easy to audit; real systems mutate rights dynamically as subjects create objects, delegate privileges, or spawn child processes. In 1976, Harrison, Ruzzo, and Ullman (HRU) formalized matrix evolution using finite command rules (conditioned on testing matrix entries and executing primitive operations like `enter r into M[s,o]` or `create subject s`). The **HRU Safety Problem** asks: *given an initial access matrix $M_0$ and a set of transition commands, can any sequence of transitions ever leak right $r$ into a cell $M[s, o]$ that did not originally contain it?* HRU proved that for unrestricted command sets, **the general safety problem is undecidable** (reducible to the Halting Problem of a Turing machine simulated inside matrix growth). Even a tiny, innocent-looking set of delegation rules can interact across unbounded subject creation to leak admin rights through an unanticipated chain.

**How.** Practical policy systems regain decidability—and thus verifiable security—by restricting expressive power intentionally:
- **Mono-operational systems** (each command executes a single primitive operation) have a decidable safety problem.
- **Typed access matrices** (Take-Grant protection models, or AWS Cedar's fixed-entity schema without arbitrary recursion, Chapter 12) allow linear-time or SMT-decidable reachability analysis.
- **Static IAM graph analysis** (Chapter 13) treats Cloud IAM permissions over a bounded account snapshot as a finite directed graph so shortest escalation paths become computable in milliseconds.

**Edge Cases & Failure Modes.** When cloud providers or policy engines add Turing-complete constructs—such as recursive Rego rules over unbounded JSON graphs, arbitrary database triggers modifying role tables, or self-modifying CI workflows—safety verification slips back toward undecidability. Engineers must bound recursion depth, forbid dynamic policy self-modification by non-root principals, and isolate policy semantics cleanly (Section 3.3.3).

---

### 3.1.2 Confidentiality & Integrity Lattices (Bell–LaPadula, Biba)

**What.** When rights cannot be analyzed arbitrarily, **lattice-based Mandatory Access Control (MAC)** imposes a fixed mathematical partial order $(\mathcal{L}, \preceq)$ over security labels (combinations of hierarchical sensitivity levels such as `Unclassified < Confidential < Secret < TopSecret` and non-hierarchical compartment sets such as `{CRYPTO, NUCLEAR}`). The **Bell–LaPadula (BLP)** model formalizes *confidentiality*, while the **Biba** model formalizes *integrity* as its mathematical dual.

```mermaid
flowchart TB
    subgraph BLP["Bell–LaPadula (Confidentiality Lattice)"]
        direction TB
        TS["TopSecret, {A, B}"]
        SA["Secret, {A}"]
        SB["Secret, {B}"]
        U["Unclassified, {}"]
        U -->|"Write UP allowed (*-Property)<br/>Read UP FORBIDDEN (Simple Security)"| SA
        U --> SB
        SA --> TS
        SB --> TS
    end

    subgraph Biba["Biba (Integrity Lattice)"]
        direction TB
        HI["High Integrity: Verified Kernel / Signed Binary"]
        MI["Medium Integrity: Authenticated App Tier"]
        LI["Low Integrity: Untrusted Network Input"]
        LI -->|"Read UP allowed<br/>Write UP FORBIDDEN (Simple Integrity)"| MI
        MI --> HI
        HI -->|"Read DOWN FORBIDDEN (*-Integrity)<br/>Prevents tainting trusted execution"| LI
    end
```

**Why (Formal & Adversarial Lens).** Bell–LaPadula enforces two invariants across all state transitions:
1. **Simple Security Property ("no read up"):** Subject $s$ may read object $o$ only if $\lambda(o) \preceq \lambda(s)$ (clearance dominates classification).
2. **$\star$-Property ("no write down"):** Subject $s$ may write object $o$ only if $\lambda(s) \preceq \lambda(o)$ (preventing a compromised `Secret` process from copying classified text into an `Unclassified` file).

Notice why the $\star$-Property is vital against Trojan horses: a malicious parser running with `Secret` clearance cannot exfiltrate data downward even though its human user owns an `Unclassified` file. **Biba** flips the inequality to protect integrity against untrusted input tainting trusted processes: **Simple Integrity ("no write up")** forbids a low-integrity network daemon from modifying high-integrity system binaries ($\lambda(o) \preceq \lambda(s)$), and the **$\star$-Integrity Property ("no read down")** forbids a high-integrity process from reading untrusted low-integrity data directly without explicit sanitization/endorsement ($\lambda(s) \preceq \lambda(o)$).

**How.** Although strict military multi-level security (MLS) rarely appears untouched in commercial SaaS apps, Biba's "no read down without endorsement" captures the exact core of **taint tracking** in AppSec (Chapter 21) and **Dual-LLM taint separation** in AI agents (Chapter 28): a privileged execution plane must never consume raw untrusted data directly unless a deterministic sanitizer or quarantined parser strips executable control channels first.

| Model | Primary Property | Read Rule | Write Rule | Modern Cloud / Systems Equivalent |
|---|---|---|---|---|
| **Bell–LaPadula (BLP)** | Confidentiality | $\lambda(o) \preceq \lambda(s)$ (no read up) | $\lambda(s) \preceq \lambda(o)$ (no write down) | Data-exfiltration isolation; SELinux MLS; clean-room analytics enclaves |
| **Biba (Strict Integrity)** | Integrity | $\lambda(s) \preceq \lambda(o)$ (no read down) | $\lambda(o) \preceq \lambda(s)$ (no write up) | Windows Integrity Levels (MIC); browser renderer vs. broker; static taint analysis (Ch. 21) |
| **Clark–Wilson** | Commercial Integrity | Unconstrained read of CDIs by authorized TPs | Only via certified Transformation Procedures (TPs) + IVPs | Database stored procedures / API DTOs + atomic audit logs (Ch. 23) |
| **Brewer–Nash** | Conflict of Interest | Dynamic per-subject access history | Cannot access conflicting dataset once peer accessed | Multi-tenant consulting/ad-tech walls; LLM tenant context isolation |

**Edge Cases & Failure Modes.** BLP's Basic Security Theorem proves only that transitions preserve the read/write rules—it says nothing about **covert channels** (modulating disk space, CPU cache timing, or file-existence errors to signal bits from `High` to `Low` without writing a file) or **trusted subjects** that require declassification privileges. Strict BLP without tranquil labels also paralyzes collaboration because a `TopSecret` user can never reply to an `Unclassified` email.

---

### 3.1.3 Commercial & Conflict-of-Interest Models (Clark–Wilson, Brewer–Nash)

**What.** Commercial software rarely classifies rows into `Secret` vs. `TopSecret`; instead, it cares that account balances reconcile, invoices cannot be forged, and Tenant A's proprietary weights never train Tenant B's model. **Clark–Wilson (1987)** formalizes commercial integrity using **Constrained Data Items (CDIs)** whose integrity is verified by **Integrity Verification Procedures (IVPs)** and modified exclusively through certified **Transformation Procedures (TPs)** alongside strict **Separation of Duties (SoD)** across users. **Brewer–Nash** (the Chinese Wall model) formalizes *dynamic* conflict-of-interest isolation: initially a subject can access any company in a conflict class, but once the subject reads Company A, all competing companies in that conflict class become dynamically inaccessible to that subject.

**Why.** In banking, CI/CD deployment pipelines, and multi-tenant AI platforms, integrity breaks when raw storage is directly writable or when one principal controls every phase of a transaction. Clark–Wilson captures why an engineer should never `UPDATE ledger SET balance = ...` directly on production storage (violating TP mediation), and why the author of a PR must not approve its production deployment (violating SoD, Chapter 26). Brewer–Nash captures why a shared support engineer or shared ML fine-tuning pipeline that touches Bank A's proprietary telemetry must be barred from simultaneously accessing or serving Bank B's context.

**How.** Enforce Clark–Wilson invariants cleanly in production architectures:
1. **Mediated CDIs:** Grant database `INSERT/UPDATE` privileges solely to typed service identities (TPs) enforcing business invariants and writing append-only audit logs, never to ad-hoc developer consoles.
2. **Separation of Duties:** Encode multi-party approvals in CI/CD (`required_approving_review_count >= 2`, code owners) and policy engines (`principal != pr_author`, Chapter 12).
3. **Dynamic Conflict Isolation:** Partition ephemeral build caches, LLM context windows, and support-session scopes strictly per tenant with zero cross-tenant reuse.

**Edge Cases & Failure Modes.** Brewer–Nash breaks silently across **covert shared state**: if an analyst reads Company A, updates a shared aggregate cache or trains a shared model adapter, and another user reads that aggregate for Company B, information crosses the Chinese Wall indirectly (Chapter 27, 29).

---

## 3.2 Information Flow, Noninterference & Capabilities

Access checks inspect *individual operations* ("can Alice open file $F$?"); information-flow and capability models inspect *end-to-end execution semantics* ("can anything Alice observes depend on Bob's secret?").

### 3.2.1 Noninterference & Observational Equivalence

**What.** Introduced by Goguen and Meseguer (1982), **Noninterference** formalizes confidentiality as a behavioral equivalence across system traces rather than a syntactic access check. Partition inputs and outputs into `High` (secret) and `Low` (public/observable). A deterministic system $M$ satisfies **noninterference** if for every pair of initial states or input traces $I_1, I_2$ that agree on all `Low` inputs ($\text{Low}(I_1) = \text{Low}(I_2)$), the resulting `Low`-level outputs are **indistinguishable**:

$$\forall I_1, I_2:\quad \text{Low}(I_1) = \text{Low}(I_2) \implies \text{Out}_{\text{Low}}(M(I_1)) = \text{Out}_{\text{Low}}(M(I_2))$$

**Why.** Access control alone permits glaring leaks through *implicit flows* and error channels. Consider a login check or multi-tenant lookup that denies unauthorized reads via ACLs yet returns `404 Not Found` when a secret record does not exist and `403 Forbidden` when it does. Even though the caller never reads the record's bytes, `Out_Low` distinguishes $I_1$ (record exists) from $I_2$ (record absent)—violating noninterference directly! In programming languages, implicit flows also leak via branching: `if secret_bit == 1: public_x = 1 else: public_x = 0` leaks `secret_bit` without ever assigning `secret_bit` to `public_x`.

**How.** Security-typed languages (Jif, FlowCamL) and static information-flow analyzers track both **explicit flows** (direct data assignment) and **implicit flows** (control-flow dependency via program-counter security labels `pc`). Whenever execution branches on a `High` predicate, `pc` rises to `High`, forbidding assignments to `Low` variables inside either branch. In distributed APIs, enforce uniform response codes and canonical constant-time error paths so unauthorized existence probes collapse to indistinguishable outputs.

**Edge Cases & Failure Modes.** Probabilistic systems (randomized algorithms, differential privacy, concurrent thread scheduling) require **probabilistic noninterference**—comparing output *distributions* rather than single deterministic traces. Furthermore, noninterference is a **hyperproperty** (a relation across *two* execution traces rather than a predicate on one trace), meaning standard single-trace runtime monitors cannot verify it dynamically; static analysis or relational verification is required.

---

### 3.2.2 Declassification, Endorsement & Timing Channels

**What.** Pure noninterference is too strict for almost every useful program: an authentication service *must* reveal one bit about a `High` stored password hash (`login_succeeded = true/false`), and an encrypted messaging app *must* emit `High` plaintext transformed into `Low` ciphertext. **Declassification** explicitly permits controlled release of specified functions of `High` data (for example, $f(\text{secret})$ rather than $\text{secret}$ itself), while its dual **Endorsement** permits sanitized `Low`-integrity input to be promoted into `High`-integrity trust after validation.

**Why.** Real vulnerabilities cluster around *what*, *where*, *who*, and *when* information is declassified—and around **side channels** excluded from naive functional traces. If a password verifier computes `hmac_check(candidate, stored)` using an early-exit byte loop, the functional return value declassifies only 1 bit (`equal?`), yet execution *time* leaks the matching prefix byte-by-byte (**timing channel**, Chapter 5). Similarly, in Spectre (Chapter 16), speculative CPU execution brings secret-indexed lines into cache before architectural rollback, turning microarchitectural latency into an unmodeled `Low` observation channel.

**How.** Constrain declassification and endorsement explicitly in architecture and code:
- **Minimize declassification scope:** Never declassify raw tokens or exception stack traces; emit boolean outcomes or bounded tokens (`hash_match`, `(epsilon, delta)`-DP noisy aggregates in Chapter 29).
- **Eliminate timing and termination channels on secrets:** Use constant-time equality (`hmac.compare_digest`), bit-sliced arithmetic, and uniform error-path execution.
- **Separate endorsement gates cleanly:** Centralize input parsing/validation at explicit trust boundaries (e.g., parameterized SQL builders or Pydantic schema boundaries) rather than scattering ad-hoc string escaping across business logic.

**Edge Cases & Failure Modes.** Repeated bounded declassification composes dangerously: revealing "password matches?" once per login leaks negligible information, whereas allowing 10 million unthrottled guesses leaks the password; answering one aggregate SQL count query leaks little, whereas issuing intersecting differential queries reconstructs individual rows (Chapter 29). Always analyze declassification under *composition* and *rate bounds*.

---

### 3.2.3 Capability-Based Security & Object-Capability (ocap) Models

**What.** In an **Access Control List (ACL)** system, authority and identity are separated: a process carries an ambient identity (`UID 1000` or an AWS IAM Role), names a resource by a string (`/etc/shadow` or `s3://bucket/key`), and the OS/service checks whether the ambient identity appears on the resource's ACL. In an **Object-Capability (ocap)** model, a **capability** is an unforgeable reference that simultaneously **designates** an object and **grants** specific attenuated rights over it—such as a pre-opened read-only file descriptor (`int fd`), an unforgeable cryptographic token scoped to one document, or an immutable language reference without ambient global scope.

```mermaid
flowchart LR
    subgraph ACL["ACL / Ambient Authority (Confused Deputy Risk)"]
        direction LR
        U1["Untrusted Caller"] -->|"Passes path '/var/billing/master.db'"| Comp["Privileged Compiler / Worker<br/>(Ambient write access to billing + temp)"]
        Comp -->|"open('/var/billing/master.db', W)<br/>OS checks Compiler's ACL -> ALLOWED!"| Bill[("Billing Ledger")]
    end

    subgraph OCAP["Object-Capability Model (No Ambient Authority)"]
        direction LR
        U2["Untrusted Caller"] -->|"Passes specific read-only src_cap + log_cap"| Comp2["Worker (Zero ambient filesystem access)"]
        Comp2 -->|"write(log_cap, trace)"| Log[("User Log File")]
        Comp2 -.-x|"No capability to Billing Ledger"| Bill2[("Billing Ledger")]
    end
```

**Why (Formal & Adversarial Lens).** Norm Hardy's classic **Confused Deputy** problem (1988) showed why ambient authority fails structurally: a Fortran compiler held legitimate write permission to a billing file and accepted an output debug-log filename from an unprivileged user. When the user supplied the billing file's path as the debug-log argument, the OS checked the *compiler's* ambient ACL and let the user overwrite billing records! Under ocap, the compiler holds zero ambient filesystem privileges; it can write *only* to the specific capability passed by the caller or the billing capability explicitly retained in its own closed lexical scope—completely eliminating confused-deputy path hijacking.

**How.** Ocap principles directly drive modern high-assurance designs throughout this book:
- **OS Sandboxing (Chapter 14):** Pre-open specific file descriptors before dropping ambient path resolution with Linux Landlock / Capsicum (`cap_enter`) and seccomp.
- **Cloud & API Delegation (Chapters 10–11):** Replace broad bearer tokens with narrowly scoped, audience-bound tokens (`RFC 8707`, `DPoP`), and use pre-signed object-storage URLs granting `GET` on one exact object key for 60 seconds.
- **Agentic AI Containment (Chapter 28):** Pass explicit, attenuated tool capabilities (e.g., `send_email_to(approved_recipient)` rather than `shell_exec(*)`) inside Dual-LLM/CaMeL architectures so an indirect prompt injection cannot conjure ambient authority.

**Edge Cases & Failure Modes.** Capabilities are only as strong as **attenuation and revocation**. Passing an unattenuated read-write directory descriptor leaks the entire subtree; likewise, bearer cryptographic capabilities (like pre-signed URLs) can be forwarded to third parties unless sender-constrained (Chapter 10) or mediated by an on-path proxy supporting revocation epochs.

---

## 3.3 Automated Verification & Cryptographic Security Games

Once security properties and adversary power are formalized, specialized verification engines check whether any execution breaks the specification. Industry relies on three complementary verification paradigms: **symbolic protocol provers**, **computational cryptographic reductions**, and **SMT/program verifiers**.

### 3.3.1 Symbolic Protocol Verification (Tamarin, ProVerif)

**What.** **ProVerif** (applied $\pi$-calculus / Horn clauses) and **Tamarin** (multiset rewriting / guarded trace logic) analyze security protocols under the **Dolev–Yao symbolic adversary** (Chapter 2). Cryptographic operations (`senc`, `aead`, `sign`, `hkdf`) are represented as abstract algebraic constructors and destructors governed by equational theories (for example, `sdec(senc(m, k), k) = m`, or Diffie–Hellman commutativity `exp(exp(g, x), y) = exp(exp(g, y), x)`). Given unbounded protocol sessions running concurrently, the prover searches automatically for trace counterexamples violating secrecy or injective authentication.

**Why.** Human minds struggle to enumerate concurrent interleavings across multiple protocol participants. In 1978, Needham and Schroeder published a landmark 3-message mutual-authentication protocol that stood unchallenged for **17 years** until Gavin Lowe used the FDR model checker (1995) to uncover a subtle 2-session man-in-the-middle attack: Alice initiates a session with an honest-looking malicious party Eve, who immediately replays Alice's encrypted challenge to Bob impersonating Alice! Symbolic provers catch these multi-session interleaving, replay, and key-confusion bugs automatically in seconds.

**How.** Model protocols cleanly as interacting processes over a public `net` channel, declaring secret atoms (`free secret_msg: bitstring [private].`) and correspondence assertions (`event A_finished(x) ==> event B_started(x)`). In Section 3.4.2, you will run ProVerif directly on Needham–Schroeder to watch it synthesize Lowe's attack trace automatically and verify Lowe's 1-field identity fix.

**Edge Cases & Failure Modes.** Symbolic provers assume **idealized ("black-box") cryptography**: they will certify a protocol as "secure" even if the implementation reuses an AES-GCM nonce, suffers a CBC padding oracle, or leaks secret bits via cache timing! Symbolic verification proves *structural protocol logic* under Dolev–Yao; computational security games (next section) and constant-time implementation checks (Chapters 5, 16) close the remaining gap.

---

### 3.3.2 Computational Security Games, Indistinguishability & Reductions

**What.** Real adversaries interact with finite bitstrings over probabilistic polynomial-time (PPT) algorithms rather than idealized black-box terms. **Computational security proofs** model security as a two-party game between a **Challenger** $\mathcal{C}$ and a PPT **Adversary** $\mathcal{A}$ parameterized by security parameter $\lambda$:
- **IND-CPA / IND-CCA2 (Confidentiality):** $\mathcal{A}$ submits two equal-length challenge messages $(m_0, m_1)$; $\mathcal{C}$ flips $b \xleftarrow{\$} \{0,1\}$ and returns $c^* = \text{Enc}_k(m_b)$. $\mathcal{A}$ wins if it guesses $b' = b$ with non-negligible **advantage** $\text{Adv}(\lambda) = |\Pr[b' = b] - \frac{1}{2}|$. Under IND-CCA2, $\mathcal{A}$ also receives a decryption oracle for any $c \neq c^*$.
- **EUF-CMA / SUF-CMA (Signatures & MACs):** $\mathcal{A}$ queries a signing oracle on chosen messages and wins if it outputs a valid $(m^*, \sigma^*)$ for a fresh $m^*$ (Existential Unforgeability) or a fresh signature $\sigma^*$ even on a previously queried message (Strong Unforgeability).

**Why (Formal & Adversarial Lens).** We cannot unconditionally prove `P != NP` or that AES is a true pseudorandom permutation. Instead, **reduction proofs** establish conditional assurance: *"If an adversary $\mathcal{A}$ breaks scheme $\Pi$ with advantage $\epsilon$, we can wrap $\mathcal{A}$ inside a polynomial-time simulator $\mathcal{B}$ to break the underlying hard primitive (e.g., AES PRP or Module-LWE) with advantage $\ge \epsilon / q$."* Conversely, when a reduction fails—such as trying to reduce ECDSA EUF-CMA without random-oracle assumptions or omitting nonce uniqueness in AES-GCM—the broken proof step pinpoints the exact real-world vulnerability.

**How.** Read cryptographic proofs as **engineering contracts**: inspect the **Exact Concrete Security Bounds** (how many queries $q$ and blocks $\ell$ before birthday collision $\frac{q^2}{2^{128}}$ forces key rotation, Chapter 5) and **Oracle Assumptions** (does the game allow key-compromise queries, related-key queries, or post-quantum superposition queries?).

**Edge Cases & Failure Modes.** A scheme proven IND-CPA is *not* secure against chosen-ciphertext attacks (CBC padding oracles defeat IND-CPA modes immediately!), and an EUF-CMA signature scheme may still allow **signature malleability** (producing an alternate valid signature $\sigma'$ for the same message $m$, breaking transaction-ID uniqueness in blockchains unless SUF-CMA holds, Chapter 6).

---

### 3.3.3 Program Verification, SMT Solvers & Model Checking (Z3, Lean, CBMC)

**What.** While ProVerif reasons about network protocols and cryptographic games bound bitstring primitives, **SMT (Satisfiability Modulo Theories) solvers** like **Z3** and **CVC5**, **bounded model checkers** like **CBMC**, and **interactive theorem provers** like **Lean 4**, **Coq/Rocq**, and **Isabelle/HOL** verify concrete *code, memory layouts, and authorization policies*. An SMT solver takes a logical formula over integers, bitvectors, arrays, and strings—such as *"Does there exist ANY request $r$ and resource $o$ such that `policy_allows(r, o) == true` while `r.tenant_id != o.tenant_id`?"*—and either outputs `UNSAT` (a mathematical proof across the entire input domain that no such counterexample exists) or `SAT` with a concrete exploit witness!

**Why.** Authorization bugs and integer overflows thrive in corner cases (`UINT32_MAX + 1`, conflicting Deny/Allow rules, overlapping group memberships) where human review and random tests miss edge combinations. SMT solvers check *every* combination symbolically at once.

**How.** Below is a self-contained **Z3 Python proof** demonstrating policy verification: we encode an authorization rule and prove whether any non-admin principal can ever reach `Action == "delete_tenant"`, catching a subtle bug where a permissive `allow_read_or_export` wildcard inadvertently permits deletion, then proving `UNSAT` once fixed:

```python
# z3_policy_verify.py — requires z3-solver>=4.13
from z3 import Solver, String, Bool, StringVal, Or, And, Not, sat, unsat

def verify_policy(buggy: bool = True):
    s = Solver()
    role = String("role")          # e.g., "viewer", "billing", "admin"
    action = String("action")      # e.g., "read", "export", "delete_tenant"
    same_tenant = Bool("same_tenant")

    # Constrain valid domain values
    s.add(Or(role == StringVal("viewer"), role == StringVal("billing"), role == StringVal("admin")))
    s.add(Or(action == StringVal("read"), action == StringVal("export"), action == StringVal("delete_tenant")))

    if buggy:
        # BUG: forgot to exclude delete_tenant on billing/same_tenant branch!
        allowed = Or(
            role == StringVal("admin"),
            And(same_tenant, Or(role == StringVal("billing"), action == StringVal("read")))
        )
    else:
        # FIXED: explicit action enumeration per non-admin role
        allowed = Or(
            And(role == StringVal("admin"), same_tenant),
            And(same_tenant, role == StringVal("billing"), Or(action == StringVal("read"), action == StringVal("export"))),
            And(same_tenant, role == StringVal("viewer"), action == StringVal("read"))
        )

    # Negate the desired security invariant: non-admin OR cross-tenant CANNOT delete_tenant
    violation = And(allowed, action == StringVal("delete_tenant"), Or(role != StringVal("admin"), Not(same_tenant)))
    s.add(violation)

    res = s.check()
    if res == sat:
        print(f"[COUNTEREXAMPLE FOUND] Policy violated by model: {s.model()}")
    elif res == unsat:
        print("[VERIFIED UNSAT] No non-admin or cross-tenant request can delete_tenant.")

if __name__ == "__main__":
    verify_policy(buggy=True)
    verify_policy(buggy=False)
```

**Edge Cases & Failure Modes.** Bounded model checkers (`CBMC`) unroll loops up to a finite bound $k$; an invariant holding for $k=10$ iterations can still fail at $k=11$ unless inductive invariants are proved. Likewise, SMT verification over a *simplified policy model* proves nothing if the actual runtime engine parses strings or regexes differently from the SMT encoding—the **specification-to-implementation gap**.

---

## 3.4 Case Study, Lab & Research Frontier

Formal methods transformed over the past decade from niche academic prototypes into core production infrastructure at hyperscalers and internet standards bodies.

### 3.4.1 Case Study: Formally Verifying AWS Authorization (Zelkova/Cedar) & TLS 1.3

**AWS Zelkova & Cedar (SMT + Lean 4).** Amazon Web Services evaluates billions of IAM and S3 bucket policy requests per second. Because human engineers struggle to verify whether an S3 bucket policy inadvertently allows public anonymous reads across conditional keys (`aws:SourceVpce`, `StringNotEquals`), AWS built **Zelkova**, translating IAM policies into SMT formulas solved by Z3/CVC4 to prove equivalence, subsumption, and absence of public exposure across all possible requests. Building directly on Zelkova's lessons, AWS designed the open-source **Cedar** authorization language (Chapter 12) specifically to be *verification-friendly*: Cedar excludes unbounded loops and arbitrary recursion so its evaluator can be verified in **Lean 4** (proving soundness and completeness between the formal specification and executable Rust engine) and compiled into fast SMT queries for automated policy auditing.

**TLS 1.3 Standardization (ProVerif & Tamarin).** Historically, internet transport protocols (SSL 3.0, TLS 1.0–1.2) shipped first and endured decades of reactive patching against downgrade, renegotiation, and cross-protocol attacks (Chapter 7). During the IETF standardization of **TLS 1.3 (RFC 8446)** between 2014 and 2018, academic researchers ran symbolic proofs (ProVerif, Tamarin) and computational reductions concurrently against every working-group draft. Those formal checks caught subtle draft vulnerabilities—including identity misbinding in early 0-RTT pre-shared-key modes and cross-ciphersuite key-schedule ambiguities—fixing the protocol mathematically *before* billions of browsers and servers deployed it.

---

### 3.4.2 Engineering Lab: Proving a Protocol & Policy with ProVerif and Z3

**Objective.** Inside `labs/ch03-formal-proverif-z3/`, (1) model the classic **Needham–Schroeder Public-Key protocol** in ProVerif to discover Lowe's 1995 MITM attack automatically, apply Lowe's responder-identity fix, and re-verify secrecy/authentication; and (2) extend the Z3 policy verifier from Section 3.3.3 to verify separation of duties (`author != approver`) and tenant isolation.

**Setup.** Install `proverif` (or run inside `env/protocol-sec.Dockerfile` from Appendix B) and `z3-solver==4.13.4.0`. Save `ns_broken.pv`:

```proverif
(* ns_broken.pv — Classical Needham-Schroeder Public-Key Protocol *)
free c: channel.
type host. type pkey. type skey. type nonce.

fun pk(skey): pkey.
fun aenc(bitstring, pkey): bitstring.
reduc forall m: bitstring, k: skey; adec(aenc(m, pk(k)), k) = m.

free A, B, E: host.
free secretB: bitstring [private].

event beginA(host, host, nonce).
event endB(host, host, nonce).
query attacker(secretB).
query x: host, y: host, n: nonce; inj-event(endB(x, y, n)) ==> inj-event(beginA(x, y, n)).

let processA(skA: skey, pkB: pkey, pkE: pkey) =
    in(c, xB: host);
    let pkX = if xB = B then pkB else pkE in
    new Na: nonce;
    event beginA(A, xB, Na);
    out(c, aenc((Na, A), pkX));
    in(c, m2: bitstring);
    let (=Na, Nb: nonce) = adec(m2, skA) in
    out(c, aenc((Nb, secretB), pkX)).

let processB(skB: skey, pkA: pkey, pkE: pkey) =
    in(c, m1: bitstring);
    let (Na: nonce, xA: host) = adec(m1, skB) in
    let pkX = if xA = A then pkA else pkE in
    new Nb: nonce;
    out(c, aenc((Na, Nb), pkX));
    in(c, m3: bitstring);
    let (=Nb, s: bitstring) = adec(m3, skB) in
    if xA = A then event endB(A, B, Na).

process
    new skA: skey; new skB: skey; new skE: skey;
    out(c, (pk(skA), pk(skB), skE));
    ( (!processA(skA, pk(skB), pk(skE))) | (!processB(skB, pk(skA), pk(skE))) )
```

To fix Lowe's attack in `ns_fixed.pv`, change message 2 from `aenc((Na, Nb), pkX)` to `aenc((Na, Nb, B), pkX)` and require Alice to verify `(=Na, Nb: nonce, =xB) = adec(m2, skA)`.

**Verification.** Run both models and the Z3 policy script:

```bash
proverif ns_broken.pv
# Observe: RESULT not attacker(secretB[]) is false (Lowe's MITM trace printed!)
# Observe: RESULT inj-event(endB(x,y,n)) ==> inj-event(beginA(x,y,n)) is false.

proverif ns_fixed.pv
# Observe: RESULT not attacker(secretB[]) is true.
# Observe: RESULT inj-event(endB(x,y,n)) ==> inj-event(beginA(x,y,n)) is true.

.venv/bin/python z3_policy_verify.py
```

**Edge Cases & Failure Modes.** Notice why `skE` is published on `out(c, ...)` in the ProVerif model: modeling a dishonest participant (`E`) who holds valid keys in the ecosystem is essential! If you omit dishonest insiders from a protocol model, ProVerif often misses reflection and mix-up attacks (like OAuth 2.0 mix-up in Chapter 11). Also verify that ProVerif terminates without `cannot be proved` warnings caused by unbounded state loops.

---

### 3.4.3 MS Exercises & PhD Open Problems

#### MS Applied & Analytical Exercises

1. **Lattice Preservation & Covert Channel Design:** Given a Bell–LaPadula lattice with levels `L < M < H` and compartments `{ENG, FIN}`, determine whether a subject cleared to `(M, {ENG})` can read or write `(L, {ENG})`, `(M, {ENG, FIN})`, and `(H, {})`. Then construct a concrete 1-bit-per-request timing or existence covert channel that leaks data from `(H, {ENG})` to `(L, {})` without violating either BLP rule.
2. **Noninterference Counterexample:** Write a 10-line Python function implementing a multi-tenant key-value lookup that enforces strict owner checks before returning values yet violates Goguen–Meseguer noninterference via either an implicit branch or error-code discrepancy. Fix the function and justify why observational equivalence now holds.
3. **Z3 Separation-of-Duties Proof:** Extend `z3_policy_verify.py` with two additional fields: `requester` and `approver` (strings) plus `env` (`"staging"` or `"prod"`). Encode a CI/CD deployment rule requiring that for `"prod"`, `requester != approver` and `role == "release_manager"`. Use Z3 to catch an intentionally buggy self-approval edge case, then prove `UNSAT` after fixing it.

#### PhD Open Research Problems

1. **Compositional Verification Across Hardware, Kernel, and Application Layers:** Existing verification efforts isolate layers cleanly—ProVerif checks TLS 1.3, Lean checks Cedar, and Isabelle/HOL checks seL4—yet real breaches exploit cross-layer seams (such as speculative hardware state leaking keys used inside a verified protocol). How can assumption-guarantee interfaces compose machine-checked proofs across microarchitectural execution, OS isolation, and distributed application state without exponential proof burden?
2. **Scalable Formal Proofs for Distributed Consensus & ReBAC Engines:** Verifying safety and liveness of Byzantine-fault-tolerant consensus (Chapter 18) and causal Zookie consistency in distributed authorization graphs (Chapter 12) under asynchronous network partitions and dynamic membership remains painstakingly manual. What automated inductive-invariant synthesis techniques scale SMT/TLA+ proofs to production-grade distributed security planes?
3. **Bridging Cryptographic Models and Constant-Time Compilers:** Even when a cryptographic scheme has a tight computational reduction and a ProVerif protocol proof, mainstream optimizing compilers (`clang -O3`, `rustc`) frequently break constant-time guarantees by introducing secret-dependent branches during instruction selection. How can verified compilation pipelines (extending Fiat-Crypto and Jasmin) preserve both computational security invariants and microarchitectural side-channel freedom end-to-end?

---

## Key Takeaways

- **Restrict policy expressiveness to stay decidable:** The HRU theorem shows general dynamic access matrices are undecidable; intentionally bounded languages like Cedar enable automated SMT proofs over every possible request.
- **Separate confidentiality and integrity lattices:** Bell–LaPadula ("no read up, no write down") protects secrecy, while Biba ("no write up, no read down") underpins taint tracking and untrusted-data isolation.
- **Reason with observational equivalence:** Noninterference captures implicit flows, error side channels, and timing leaks missed by point-in-time ACL checks; bound every declassification and endorsement gate explicitly.
- **Prefer capabilities over ambient authority:** Object-capability designs bind designation and authority together, eliminating confused-deputy bugs across filesystems, cloud APIs, and AI tools.
- **Match verification engines to the layer:** Use ProVerif/Tamarin for concurrent Dolev–Yao protocol interleavings, computational reductions for cryptographic hardness bounds, and Z3/Lean/CBMC for concrete policies and code invariants.
- **Audit the specification gap:** Formal proofs guarantee invariants *only under their modeled assumptions*—always test dishonest insiders, parser differentials, and timing channels outside the model.
