# Chapter 12: Access Control Architectures & Policy Engines

> **Part:** Part III — Identity, Access Control & Zero Trust
> **Thesis:** Hardcoded `if user.is_admin` checks do not scale; modern authorization requires choosing the right model (RBAC/ABAC/ReBAC), externalizing policy into verifiable engines, and preserving consistency under concurrent updates.
> **Target Depth:** Graduate Textbook + Senior Security Engineering Reference (~4,500 words)
> **Prerequisites:** Chapter 3 (HRU Safety, Lattices, Capabilities, SMT Verification), Chapter 9 (AuthN vs. AuthZ) | **Sets Up:** Chapter 13 (Cloud IAM), Chapter 23 (IDOR/BOLA/BFLA)

---

Authentication establishes *who* is calling; **authorization** decides *whether that caller may perform a specific action on a specific resource right now*. In small prototypes, authorization starts as inline conditionals scattered across route handlers (`if current_user.role == "admin" or doc.owner_id == current_user.id`). As organizations add nested teams, shared folders, regional compliance rules, temporary contractor access, and dozens of microservices, those inline `if` statements fracture into inconsistent copies that leak cross-tenant objects (IDOR/BOLA, Chapter 23), suffer stale-cache revocations, and defy global auditing.

Modern authorization engineering solves these failures by separating **authorization models** (DAC, MAC, RBAC, ABAC, ReBAC), **externalized Policy Decision Points (OPA/Rego, AWS Cedar)**, and **consistency-aware distributed graphs (Google Zanzibar)**. Building directly on Chapter 3's formal foundations, this chapter teaches how to select the right model, prevent subtle distributed revocation races ("the new-enemy problem"), and prove policy safety before code ships.

---

## 12.1 Classical & Enterprise Access Control Models

Every access-control framework trades simplicity against expressive granularity. Choosing the wrong model either paralyzes teams with administrative role explosion or opens wide-open implicit privileges.

### 12.1.1 DAC, MAC & Role-Based Access Control (RBAC)

**What.** Three classical models frame enterprise permissions:
- **Discretionary Access Control (DAC):** Resource owners decide who may access their objects (`chmod 640`, Google Drive share links). Flexible, yet vulnerable to Trojan horses and unintentional over-sharing because users pass capabilities freely.
- **Mandatory Access Control (MAC):** System-wide non-discretionary labels (Bell–LaPadula / Biba, Chapter 3.1.2; SELinux, Chapter 14) enforced uniformly regardless of object ownership.
- **Role-Based Access Control (RBAC0–RBAC3):** Maps users to **Roles** (`billing_analyst`, `oncall_sre`) and Roles to **Permissions** (`invoices:read`, `pods:restart`). **RBAC1** adds role hierarchies (inheritance), **RBAC2** adds **Separation of Duties (SoD)** constraints, and **RBAC3** combines both.

**Why (Formal & Adversarial Lens).** RBAC eliminates per-user ACL churn, yet breaks down in two failure modes at scale:
1. **Role Explosion:** When permissions depend on *which* customer project, region, or document a user owns (`project_42_editor`, `project_42_viewer`), RBAC degenerates into $O(\text{Roles} \times \text{Resources})$ synthetic roles that defeat human review.
2. **Missing Separation of Duties:** Under **Static SoD (SSD)**, one user cannot hold mutually exclusive roles (`pr_author` and `prod_deployer`) simultaneously; under **Dynamic SoD (DSD)**, a user may hold both roles over time, but cannot activate both within the *same* session or transaction (`Clark–Wilson`, Chapter 3.1.3).

**How.** Use RBAC strictly for coarse, organization-wide functional roles (`support_tier1`, `security_auditor`), encode explicit SSD/DSD invariants in policy tests, and delegate per-resource sharing to **ABAC** or **ReBAC** (Section 12.2).

**Edge Cases & Failure Modes.** **Privilege creep across job transfers** silently violates Static Separation of Duties in long-lived enterprises: an engineer moves from `payments_dev` to `prod_release_ops`, retaining old group memberships indefinitely unless automated quarterly access reviews and HRIS-driven group syncs strip legacy roles deterministically.

---

### 12.1.2 Attribute-Based Access Control (ABAC) & Policy-Based Access Control (PBAC)

**What.** **Attribute-Based Access Control (ABAC)** (often termed **PBAC** when managed centrally) evaluates boolean rules dynamically over four attribute bags: **Subject** (`user.dept`, `user.clearance`, `user.mfa_aal`), **Resource** (`doc.classification`, `doc.tenant_id`, `doc.owner`), **Action** (`read`, `export`, `delete`), and **Environment** (`request.ip_country`, `device.disk_encrypted`, `time_utc`).

**Why.** ABAC expresses rich multi-dimensional constraints (`allow if subject.tenant == resource.tenant && subject.aal >= 2 && device.compliant == true`) cleanly without creating thousands of Cartesian roles.

**How.** Keep attribute sources (**Policy Information Points — PIPs**, Section 12.3.1) strictly authenticated and immutable to the caller: `subject.tenant_id` comes from the verified OIDC/session context (never an HTTP header or JSON body field!), and `device.compliant` comes from MDM/attestation telemetry rather than user-agent strings.

**Edge Cases & Failure Modes.** Watch for **missing-attribute fail-open bugs**: if an ABAC policy tests `subject.country != "KP"` or `resource.sensitivity != "restricted"` and a legacy record returns `null`/`undefined` for `resource.sensitivity`, naive evaluators treat `null != "restricted"` as `true` and leak unlabeled sensitive records! Always require explicit positive defaults (`resource.sensitivity == "public"`).

---

### 12.1.3 Least Privilege, Just-in-Time (JIT) Elevation & Break-Glass Access

**What.** Standing administrative privileges turn any phished laptop or stolen session cookie into immediate Tier-0 catastrophe. **Just-in-Time (JIT) Privilege Elevation** strips users of standing `admin` or `prod-db-write` roles completely during normal work, requiring an explicit time-bounded request (linked to an incident/ticket ID, peer approval, and fresh WebAuthn step-up) that automatically revokes after 1–4 hours. **Break-Glass Accounts** provide strictly audited, out-of-band emergency recovery access when SSO/IdP or JIT brokers themselves fail during a crisis (Chapter 31).

**Why.** Shrinking standing privilege windows from $365 \times 24$ hours down to sporadic 2-hour ticket-linked grants collapses attacker dwell leverage and creates crisp anomaly telemetry: any JIT elevation outside business tickets triggers instant SOC review (Chapter 30).

**How.** Store break-glass credentials offline inside split-custody hardware safes / Vault unseal quorums (Chapter 6.3.3), wire high-priority out-of-band pager alerts (`P1`) to trigger the instant a break-glass account authenticates, and enforce maximum TTL caps on all JIT role assumptions.

| Model | Authority Basis | Best Fit | Principal Scaling Strength | Primary Failure Mode |
|---|---|---|---|---|
| **DAC** | Object owner discretion | Personal files, ad-hoc docs | Simple user sharing | Uncontrolled transitive sharing; Trojan horse abuse |
| **MAC** | Global central lattice labels | Classified gov, OS/container confinement | Strong noninterference bounds | Rigid collaboration; covert channels (Ch. 3) |
| **RBAC** | Named functional roles | Org-wide job duties (`sre`, `auditor`) | Clean human governance | Role explosion on per-object multi-tenancy |
| **ABAC / PBAC** | Subject/Resource/Action/Env attributes | Context-aware Zero Trust, compliance | Rich environmental conditions | Attribute staleness; null-attribute fail-open |
| **ReBAC** | Directed graph relationships (`Zanzibar`) | Hierarchical docs, teams, social, SaaS | Scales to billions of fine-grained ACLs | Eventual consistency ("new-enemy") & graph cycles |

**Edge Cases & Failure Modes.** **JIT auto-approval rubber-stamping** hollows out peer-review controls when engineers configure Slack bots or slack-channel buddy habits that approve every production elevation request in 3 seconds without reading the ticket scope. Enforce strict self-approval prohibitions (`requester != approver`), mandate a valid linked incident/change ticket, and audit JIT sessions weekly.

---

## 12.2 Relationship-Based Access Control (ReBAC) & Fine-Grained Authorization

Collaborative cloud apps (Google Docs, GitHub repos, Slack channels, multi-tenant SaaS workspaces) fail under pure RBAC and struggle under pure ABAC because permissions derive transitively through **graphs** of folders, nested groups, and teams.

### 12.2.1 Google Zanzibar Architecture & Tuple Graphs

**What.** Published by Google in 2019 (and implemented in open-source **OpenFGA**, **SpiceDB**, and **AuthZed**), **Zanzibar** models authorization as a centralized, globally distributed **Relationship-Based Access Control (ReBAC)** graph of typed **Relation Tuples**:

$$\text{object} \# \text{relation} @ \text{user} \qquad \text{(e.g., } \texttt{doc:q4\_plan\#viewer@group:eng\#member}\text{)}$$

A schema defines **Userset Rewrite Rules** explaining how permissions propagate across edges—for example, `doc#viewer` includes direct `viewer` tuples, *plus* anyone holding `doc#editor`, *plus* anyone who is a `viewer` of the document's `parent` folder (`folder:finance#viewer`)!

```mermaid
flowchart LR
    Alice["user:alice"] -->|"member"| Eng["group:eng"]
    Eng -->|"member (nested)"| Platform["group:platform"]
    Platform -->|"viewer"| Folder["folder:security_specs"]
    Folder -->|"parent"| Doc["doc:architecture_v2"]
    Doc -.->|"Userset Rewrite:<br/>owner -> editor -> viewer"| Check["Check(doc:architecture_v2, viewer, user:alice) == TRUE"]
```

**Why.** Storing and querying `folder -> subfolder -> team -> user` recursively inside every microservice's SQL database causes N+1 query meltdowns, inconsistent semantics across languages, and race conditions during permission revocation. Centralizing relation tuples into a dedicated ReBAC service turns authorization into one standardized `Check(object, relation, user)` / `ListObjects(user, relation, type)` contract across the entire company.

**How.** Design schemas cleanly with explicit acyclic parent relations (`parent: folder`) and separate direct grants (`viewer`) from computed permissions (`can_view: viewer or editor or parent->can_view`). Keep business payloads inside your app DB; store *only* IDs and relationship edges inside the ReBAC tuple store.

**Edge Cases & Failure Modes.** **Orphaned tuple drift ("ghost permissions")** occurs when an application deletes a document or removes a user from a workspace in PostgreSQL without atomically deleting the corresponding ReBAC tuples (or vice versa on partial failure)—allowing a later reused ID or stale tuple to grant unintended access. Use transactional outbox queues and periodic reconciliation sweeps between the application DB and tuple store.

---

### 12.2.2 Consistency, Zookies & the New-Enemy Problem

**What.** Replicating a global tuple graph across regions introduces a subtle, devastating distributed race condition dubbed the **New-Enemy Problem** in the Zanzibar paper:
1. At $t_1$, Alice removes Bob from `folder:secret` (`DeleteTuple`).
2. At $t_2 > t_1$, Alice uploads a brand-new sensitive document `doc:layoffs` inside `folder:secret` (`WriteTuple`), believing Bob was already evicted.
3. At $t_3 > t_2$, Bob queries `doc:layoffs`. If a stale read replica observes the new `doc:layoffs -> parent -> folder:secret` edge (or ignores causal ordering across shards) while reading a *pre-revocation* snapshot of `folder:secret#viewer@bob` from before $t_1$, Bob reads the brand-new secret created *after* he was removed!

**Why (Formal & Adversarial Lens).** Standard eventual consistency violates **causal snapshot monotonicity**: even if revocation propagates within 500 ms, an attacker polling or triggering downstream writes exploits that async window to breach post-revocation data!

**How.** Zanzibar solves the New-Enemy Problem using causal consistency tokens called **Zookies** (opaque server-issued timestamps/revisions). Whenever a resource changes or a tuple mutates (`WriteTuple`), the ReBAC engine returns a fresh `Zookie` stored alongside the resource metadata (e.g., `doc.zookie`). Every subsequent `Check(doc, viewer, bob, at_least_as_fresh=doc.zookie)` forces the ReBAC replica to serve from a snapshot **at least as recent as `doc.zookie`**—mathematically guaranteeing it cannot combine post-$t_2$ document creation with pre-$t_1$ group membership!

**Edge Cases & Failure Modes.** Passing a static cached Zookie forever defeats freshness (causing stale reads on later revocations); conversely, forcing `fully_consistent` linearizable reads on *every* request sacrifices multi-region latency. Follow Zanzibar's exact design: pass `doc.zookie` stored on the resource update (or a bounded 5-second freshness window for non-critical UIs) and force `minimize_latency=false` / full consistency on high-risk admin mutations.

---

### 12.2.3 Performance, Caching & Graph-Traversal DoS Resistance

**What.** Deeply nested teams (`group_1 -> group_2 -> ... -> group_200`) or accidental cyclic group memberships (`team_A#member@team_B#member` and `team_B#member@team_A#member`) can stall recursive graph traversal or crash authorization engines via infinite loops.

**Why.** If an unprivileged team owner can add another team as a member, an attacker constructs a 10,000-fanout graph or cycle to trigger **algorithmic complexity DoS** across shared PDP workers—denying login/API access across all tenants!

**How.** Enforce strict graph depth bounds (e.g., `max_depth = 25`, failing closed on exceedance), detect cycles on tuple write or maintain visited-node sets during traversal, use Zanzibar-style **Leopard** flattened index caches for deep static group hierarchies, and use **partial evaluation / reverse-index expansion** (`ListObjects`) instead of fetching 50,000 database rows and running $50{,}000$ individual `Check()` RPCs for paginated dashboards!

**Edge Cases & Failure Modes.** **Unbounded `ListObjects` cardinality blowups** happen when an administrator holds transitive access to 2 million documents and calls a paginated UI backed by naive `ListObjects` enumeration: serializing 2 million IDs into an SQL `WHERE id IN (...)` clause crashes the query planner! Combine ReBAC `ListObjects` with coarse tenant/folder scoping or reverse-lookup filters (`Check` on page-sized candidate batches) for high-fanout admin views.

---

## 12.3 Externalized Policy Engines & Automated Reasoning

Even with clean models, policy rules should live as testable, versioned artifacts decoupled from application business logic.

### 12.3.1 Policy Decision Points (PDP), Enforcement Points (PEP) & PIPs

**What.** NIST / XACML standardizes three authorization roles:
- **Policy Enforcement Point (PEP):** Sits directly on the request path (API Gateway, service middleware, database RLS layer), intercepts every request, queries the PDP, and **fails closed** (`403`/`503`) on deny or timeout.
- **Policy Decision Point (PDP):** Evaluates declarative rules against request context and returns `Allow` / `Deny` + obligations (such as redacting columns).
- **Policy Information Point (PIP):** Supplies authoritative attributes/tuples (ReBAC store, HR group directory, device posture feed) to the PDP.

**Why.** Embedding policy evaluation in an external gateway *only* leaves services exposed if internal callers bypass the gateway (**PEP bypass**, Chapter 1); conversely, embedding raw policy rules inside every service repo causes rule drift across polyglot microservices.

**How.** Deploy a lightweight sidecar or in-process library PDP (`OPA` or `Cedar` SDK) evaluated at the service PEP near route resolution, backed by signed policy bundles pushed continuously from Git.

**Edge Cases & Failure Modes.** **PIP attribute spoofing and staleness** breaks PDP correctness even when policy code is formally verified: if a PEP populates `input.resource.tenant_id` from an untrusted HTTP query parameter rather than querying the authoritative database record, the PDP faithfully approves cross-tenant access! Always source resource ownership attributes strictly from authoritative server-side PIPs.

---

### 12.3.2 OPA/Rego, AWS Cedar & Formal Policy Analysis

**What.** Two open-source policy engines dominate cloud-native authorization:
- **Open Policy Agent (OPA / Rego):** A general-purpose declarative Datalog-inspired engine widely used across Kubernetes admission (`Gatekeeper`), Terraform plan checks (`Conftest`), and microservice APIs. Rego handles arbitrary nested JSON cleanly.
- **AWS Cedar:** Purpose-built authorization language (`permit` / `forbid` statements over `Principal`, `Action`, `Resource`, `Context`) designed jointly with formal-methods researchers for **decidability and SMT equivalence verification** (Chapter 3.4.1).

Below are equivalent tenant-isolation + separation-of-duties rules written side by side in **OPA/Rego** and **AWS Cedar**:

```rego
# policy.rego — OPA/Rego (default deny, explicit tenant isolation & SoD)
package authz

default allow := false

# Allow read/export only within same tenant, never for suspended principals
allow if {
    input.principal.active == true
    input.principal.tenant_id == input.resource.tenant_id
    input.action in {"read", "export"}
    "billing_analyst" in input.principal.roles
}

# Approve release strictly requires release_manager AND requester != principal (SoD)
allow if {
    input.principal.active == true
    input.principal.tenant_id == input.resource.tenant_id
    input.action == "approve_release"
    "release_manager" in input.principal.roles
    input.principal.id != input.resource.author_id
}
```

```cedar
// policy.cedar — AWS Cedar (explicit forbid always overrides permit!)
permit(
    principal in Role::"billing_analyst",
    action in [Action::"read", Action::"export"],
    resource
) when {
    principal.active &&
    principal.tenant_id == resource.tenant_id
};

permit(
    principal in Role::"release_manager",
    action == Action::"approve_release",
    resource
) when {
    principal.active &&
    principal.tenant_id == resource.tenant_id
};

// Explicit Separation-of-Duties guardrail: author can NEVER self-approve!
forbid(
    principal,
    action == Action::"approve_release",
    resource
) when {
    principal.id == resource.author_id
};
```

**Why (Formal & Adversarial Lens).** Notice Cedar's crucial semantic invariants: **default deny** + **`forbid` always wins over `permit`** + **no unbounded loops or arbitrary recursion**. Because Cedar policies stay strictly decidable, engineers can use Cedar's built-in validator and SMT analyzer (Chapter 3.3.3) to prove mathematically before deployment that *"no policy set in this repository ever allows `principal.tenant_id != resource.tenant_id`"*—a guarantee much harder to prove automatically over unrestricted Rego scripts. Conversely, OPA/Rego shines when evaluating arbitrary deeply nested Kubernetes/Terraform JSON documents where schema flexibility matters more than SMT decidability.

**How.** Use **AWS Cedar** for application-level authorization (`Principal`, `Action`, `Resource`, `Context`) paired with strict schema validation and SMT invariant checks in CI; use **OPA/Rego** for infrastructure, CI/CD, Terraform plan, and Kubernetes admission guardrails (`Conftest`/`Gatekeeper`) where arbitrary JSON traversal is required.

**Edge Cases & Failure Modes.** **Schema-validation omission in Cedar / undefined-variable semantics in Rego** can produce silent logic inversions: in Rego, a typo in an attribute name (`input.prinicipal.active`) simply evaluates to `undefined` (failing closed on `allow`, *yet silently failing open inside a negation rule like `not is_suspended`!*). Always run strict Cedar schema validation and Rego `strict-builtin-errors` + negative unit tests covering missing/null attributes.

---

### 12.3.3 Policy Testing, Shadow Mode & Drift Detection

**What.** Changing a single `forbid` or `permit` clause in production can accidentally lock out all customers (outage) or expose every private invoice (breach).

**Why (Formal & Adversarial Lens).** Authorization policy changes carry asymmetric operational risk: unlike a UI CSS bug caught immediately by visual QA, an overly permissive policy diff (`permit` missing a `tenant_id` guard) produces zero error alerts and zero user complaints while silently opening cross-tenant data access across the entire fleet.

**How.** Treat policies strictly as tested software:
1. **Unit & Property Tests in Git:** Write comprehensive allow + deny test fixtures (`opa test`, `cedar authorize` CLI suites) covering cross-tenant probes, null attributes, and separation-of-duties boundaries on every PR.
2. **Shadow / Dual-Evaluation Rollout:** Before flipping traffic to a refactored policy engine, evaluate the *new* PDP asynchronously against live production decision logs in shadow mode, alerting on *any* divergence (`old=DENY, new=ALLOW` triggers immediate investigation before cutover!).
3. **Bundle Signing:** Sign policy bundles with Cosign/Ed25519 (Chapter 25) so an attacker who compromises a storage bucket cannot inject a permissive `allow = true` bundle into PEP sidecars.

**Edge Cases & Failure Modes.** **Shadow-mode log volume and PII exposure** can overwhelm telemetry pipelines if every `Allow`/`Deny` evaluation dumps full entity payloads at 100k QPS. Log compact `(policy_rev, decision_old, decision_new, principal_id_hash, resource_type, action)` diffs, sampling matching `Allow/Allow` pairs while alerting at 100% fidelity on any `old=DENY, new=ALLOW` divergence.

---

## 12.4 Case Study, Lab & Research Frontier

### 12.4.1 Case Study: Scaling ReBAC in Collaborative SaaS & Stale-Cache Leaks

**Context.** A fast-growing B2B document collaboration platform built a custom in-memory Redis cache in front of its PostgreSQL ACL tables to cut permission-check latency from 25 ms to 1 ms. Each node cached `user_can_view:{user_id}:{folder_id} = true` with a 10-minute TTL, invalidating the folder key whenever a manager clicked "Remove Member." However, nested team memberships (`Org -> Dept -> Team -> Folder`) meant removing a contractor from `Dept` invalidated `Dept`, *not* the pre-computed leaf cache entries for `Folder`, and newly created sensitive files inside `Folder` immediately read the contractor's stale `true` entry (**New-Enemy Problem**). During an external audit, researchers discovered departed contractors retaining read access to newly uploaded M&A documents for up to 10 minutes—or indefinitely across stale cache replicas during regional failovers.

**Remediation.** The engineering team replaced ad-hoc Redis permission caches with a Zanzibar-style ReBAC service (`SpiceDB` / `OpenFGA`) issuing monotonic **Zookie** tokens stored on document writes and forcing causal freshness (`at_least_as_fresh`) on folder/document checks—eliminating the 10-minute stale window completely while preserving sub-5 ms p99 latency via bounded local Leopard indexing.

---

### 12.4.2 Engineering Lab: Cedar/OPA + ReBAC Authorization Service

**Objective.** Inside `labs/ch12-cedar-openfga/`, build an authorization test harness in Python simulating (1) an ABAC/SoD policy evaluator matching Cedar's `forbid`-overrides-`permit` semantics, and (2) a causal-snapshot ReBAC engine demonstrating the **New-Enemy race condition** when eventual consistency reads stale replicas without a Zookie, and verifying zero leaks once Zookies enforce `snapshot >= resource.zookie`.

**Setup.** Run `test_ch12_authz.py` with Python 3.12 (`pytest==8.3.4`):

```python
# ch12_authz_lab.py
from dataclasses import dataclass

# --- Part A: Cedar-style Default-Deny & Forbid-Wins Evaluator ---
@dataclass(frozen=True)
class Principal:
    id: str
    tenant_id: str
    roles: frozenset[str]
    active: bool = True

@dataclass(frozen=True)
class Resource:
    id: str
    tenant_id: str
    author_id: str

def evaluate_release_policy(p: Principal, action: str, r: Resource) -> bool:
    permits = []
    forbids = []
    # Permit 1: billing analyst read/export within tenant
    if "billing_analyst" in p.roles and action in ("read", "export"):
        if p.active and p.tenant_id == r.tenant_id:
            permits.append("billing_read")
    # Permit 2: release_manager can approve within tenant
    if "release_manager" in p.roles and action == "approve_release":
        if p.active and p.tenant_id == r.tenant_id:
            permits.append("release_approve")
    # Explicit Forbid: Separation of Duties (author CANNOT self-approve!)
    if action == "approve_release" and p.id == r.author_id:
        forbids.append("no_self_approval")
    # Explicit Forbid: Inactive principal never allowed
    if not p.active:
        forbids.append("inactive_principal")

    return bool(permits) and not bool(forbids)

# --- Part B: ReBAC Zookie Causal-Consistency Simulator (New-Enemy Lab) ---
class ReplicatedReBACEngine:
    def __init__(self):
        self.epoch = 1
        # Snapshots keyed by epoch -> set of (obj, rel, user) tuples
        self.history: dict[int, set[tuple[str, str, str]]] = {
            1: {("folder:sec", "viewer", "bob")}
        }
        self.doc_zookies: dict[str, int] = {}

    def delete_tuple(self, obj: str, rel: str, user: str) -> int:
        self.epoch += 1
        nxt = set(self.history[self.epoch - 1])
        nxt.discard((obj, rel, user))
        self.history[self.epoch] = nxt
        return self.epoch

    def add_doc_to_folder(self, doc: str, folder: str) -> int:
        self.epoch += 1
        nxt = set(self.history[self.epoch - 1])
        nxt.add((doc, "parent", folder))
        self.history[self.epoch] = nxt
        self.doc_zookies[doc] = self.epoch  # Store causal Zookie with document!
        return self.epoch

    def check_doc_view(self, doc: str, user: str, replica_epoch: int, enforce_zookie: bool) -> bool:
        min_epoch = self.doc_zookies[doc] if enforce_zookie else 1
        if enforce_zookie and replica_epoch < min_epoch:
            # Replica lags behind doc's Zookie -> wait/route to leader at min_epoch!
            effective_epoch = min_epoch
        else:
            effective_epoch = replica_epoch

        tuples = self.history[effective_epoch]
        # Does doc exist at effective_epoch? Check parent folder membership at SAME snapshot!
        parents = [t[2] for t in tuples if t[0] == doc and t[1] == "parent"]
        if not parents:
            return False
        # Simulate split-brain bug when enforce_zookie=False: doc parent exists in latest,
        # while folder membership read from stale replica_epoch=1!
        if not enforce_zookie:
            latest_parents = [t[2] for t in self.history[self.epoch] if t[0] == doc and t[1] == "parent"]
            return any((p, "viewer", user) in self.history[replica_epoch] for p in latest_parents)
        return any((p, "viewer", user) in tuples for p in parents)
```

Now write `test_ch12_authz.py`:

```python
# test_ch12_authz.py
from ch12_authz_lab import Principal, Resource, evaluate_release_policy, ReplicatedReBACEngine

def test_cedar_tenant_isolation_and_sod():
    alice = Principal("u_alice", "t_acme", frozenset({"release_manager", "billing_analyst"}))
    bob_other = Principal("u_bob", "t_evil", frozenset({"release_manager"}))
    res = Resource("rel_99", "t_acme", author_id="u_alice")

    assert evaluate_release_policy(alice, "read", res) is True
    # Forbid wins: Alice wrote rel_99 so she CANNOT self-approve despite holding release_manager!
    assert evaluate_release_policy(alice, "approve_release", res) is False
    # Cross-tenant release manager blocked
    assert evaluate_release_policy(bob_other, "approve_release", res) is False

def test_zookie_prevents_new_enemy_leak():
    rebac = ReplicatedReBACEngine()
    # t=2: Bob is removed from folder:sec
    rebac.delete_tuple("folder:sec", "viewer", "bob")
    # t=3: Alice creates brand new doc:layoffs inside folder:sec
    rebac.add_doc_to_folder("doc:layoffs", "folder:sec")

    # Without Zookie, querying lagging replica (epoch=1) leaks new doc:layoffs to evicted Bob!
    assert rebac.check_doc_view("doc:layoffs", "bob", replica_epoch=1, enforce_zookie=False) is True

    # With Zookie enforcement, Bob is deterministically denied!
    assert rebac.check_doc_view("doc:layoffs", "bob", replica_epoch=1, enforce_zookie=True) is False
```

**Verification.** Run `.venv/bin/pytest -q test_ch12_authz.py` and confirm `2 passed`. Optionally install the open-source `cedar` CLI or `opa` binary (`env/cloud-appsec.Dockerfile`, Appendix B) and validate `policy.cedar` + `policy.rego` directly against JSON fixtures.

**Edge Cases & Failure Modes.** Notice that Zookies protect *new* resources created after revocation (`doc:layoffs`). For *existing* documents whose content wasn't updated (`doc:old_plan` created at $t_0$), if Bob is removed at $t_2$, `doc:old_plan`'s stored Zookie is still $t_0$: to bound revocation latency on existing docs as well, combine Zookies with a small bounded staleness floor (`max(doc.zookie, now - 5s)`) or emit fresh Zookies on sensitive group revocations!

---

### 12.4.3 MS Exercises & PhD Open Problems

#### MS Applied & Analytical Exercises

1. **Zanzibar Schema & Cycle Freedom:** Write an OpenFGA / Zanzibar schema modeling `organization -> department -> team -> repository` with roles `owner`, `maintainer`, `writer`, and `reader`. Add a `blocked` relation that revokes access even if inherited through a team, and prove why bounding nested group depth stops cyclic DoS.
2. **Cedar vs. Rego Trade-Off Analysis:** Express a multi-tenant healthcare record policy (doctors can read assigned patients in their hospital *unless* flagged VIP `break_glass_required`, in which case explicit audit justification + active shift is mandatory) in both Cedar and Rego. Compare how an SMT analyzer verifies tenant isolation in each.
3. **Shadow-Mode Rollout Plan:** Design a zero-downtime migration from legacy inline Django/FastAPI permission decorators to an externalized PDP sidecar, including decision-log diffing metrics and fail-closed circuit-breaker behavior.

#### PhD Open Research Problems

1. **Synthesizing Minimal Least-Privilege Policies from Runtime Traces:** Enterprises carry years of over-permissive RBAC/ABAC grants. How can program synthesis and static-plus-dynamic privilege mining infer minimal, human-readable Cedar/ReBAC policies from historical audit logs without breaking rare legitimate quarterly workflows?
2. **Formally Verified Distributed ReBAC Engines:** Zanzibar implementations rely on complex distributed caching (Leopard trees, consistent hashing, MVCC snapshots). How can we build a machine-checked distributed ReBAC core proving causal New-Enemy freedom and bounded revocation propagation under crash faults?
3. **Semantic Policy Conflicts Across Federated Microservices:** When Service A uses RBAC, Service B uses PostgreSQL RLS, and an AI Agent gateway uses capability scopes (Chapter 28), subtle policy impedance mismatches create cross-service confused deputies. How can cross-layer policy compilers compile one unified specification cleanly across gateway, ReBAC, and database layers?

---

## Key Takeaways

- **Choose the right model for the structure:** Use RBAC for coarse org roles, ABAC/PBAC for environmental/context conditions, and Zanzibar ReBAC for nested collaborative hierarchies.
- **Eliminate standing privileges:** Replace permanent admin access with ticket-linked, time-bounded JIT elevation and heavily monitored offline break-glass accounts.
- **Close the New-Enemy window in ReBAC:** Pair relationship graphs with Zanzibar **Zookies** (plus bounded staleness floors) so lagging replicas never combine post-revocation writes with pre-revocation permissions.
- **Externalize and verify policies as code:** Separate PEP enforcement from PDP evaluation; prefer decidable languages like **AWS Cedar** (`forbid` always wins) for SMT invariant proofs, and test/shadow-deploy every policy change via signed bundles.
