# Chapter 13: Zero Trust, Cloud IAM & Secrets Management

> **Part:** Part III — Identity, Access Control & Zero Trust
> **Thesis:** In cloud-native environments, identity *is* the network perimeter; security depends on continuous verification, eliminating privilege-escalation graphs in Cloud IAM, and eradicating static secrets via cryptographic workload identity.
> **Target Depth:** Graduate Textbook + Senior Security Engineering Reference (~4,800 words)
> **Prerequisites:** Chapter 6 (PKI/KMS), Chapter 7 (mTLS), Chapters 11–12 (OIDC, Policy Engines) | **Sets Up:** Chapter 18 (Cloud/K8s), Chapter 22 (SSRF/IMDS), Chapter 26 (CI/CD OIDC)

---

For decades, enterprise networks operated on a "castle-and-moat" model: once a user connected over a VPN or a microservice booted inside `10.0.0.0/8`, internal firewalls trusted packets based primarily on source IP address. Cloud elasticity, SaaS adoption, remote workforces, and automated CI/CD pipelines shattered that perimeter. Inside modern VPCs and multi-cloud estates, an attacker who phishes one employee laptop, exploits one SSRF endpoint (Chapter 22), or steals one CI deploy key from a public repository immediately inherits broad internal network reachability—pivoting silently across IAM roles and static database credentials to take over entire cloud accounts.

**Zero Trust Architecture (ZTA)** replaces implicit network-location trust with explicit, continuous cryptographic verification on every request. Operationalizing Zero Trust in the cloud rests on three concrete engineering pillars covered in this chapter: (1) NIST SP 800-207 continuous control/data-plane separation; (2) auditing **Cloud IAM evaluation semantics and privilege-escalation graphs** across AWS, Azure, and GCP; and (3) solving **"Secret Zero"** completely via **cryptographic workload identity (`SPIFFE/SPIRE`, OIDC federation)** and **dynamic short-lived secrets**.

---

## 13.1 Zero Trust Architecture (ZTA) Principles & Maturity

Zero Trust is frequently sold as a single vendor box; in reality, it is an architectural discipline shifting trust decisions from *where* a packet originates to *who* is calling, *how* healthy the endpoint/workload is, and *which* minimal resource is requested.

### 13.1.1 NIST SP 800-207 Tenets & Logical Components (Policy Engine, Admin, PEP)

**What.** **NIST SP 800-207** defines Zero Trust around one core axiom: **never grant implicit trust based solely on physical or network location (LAN, VPC, corporate VPN) or asset ownership**. Its logical architecture separates the **Control Plane**—comprising the **Policy Engine (PE)** and **Policy Administrator (PA)** fed by continuous telemetry (CDM/IAM, EDR, threat intelligence, SIEM)—from the **Data Plane**, where distributed **Policy Enforcement Points (PEPs)** dynamically establish, monitor, and terminate per-session connections between subjects and enterprise resources.

```mermaid
flowchart LR
    subgraph Subject["Subject & Workload"]
        UserDev["User + Managed Device /<br/>Attested Workload (SVID)"]
    end

    subgraph ControlPlane["Zero Trust Control Plane"]
        Signals["Continuous Signals:<br/>IdP (AAL3), Device Posture (EDR),<br/>SIEM Risk, Threat Intel"]
        PE["Policy Engine (PE)<br/>Evaluate Risk & AuthZ"]
        PA["Policy Administrator (PA)<br/>Mint Short-Lived Session Creds / Commands"]
        Signals --> PE
        PE <--> PA
    end

    subgraph DataPlane["Zero Trust Data Plane"]
        PEP["Policy Enforcement Point (PEP)<br/>Identity-Aware Proxy / Envoy mTLS"]
        Res["Enterprise Resource<br/>(Microservice / DB / SaaS)"]
        PEP -->|"Authorized mTLS / Scoped Token"| Res
    end

    UserDev -->|"1. AuthN + Device Attestation"| PA
    UserDev -->|"2. Request Session"| PEP
    PA -.->|"3. Configure Allow/Revoke Session"| PEP
```

**Why (Formal & Adversarial Lens).** Traditional VPNs bridge an attacker's compromised endpoint directly onto Layer-3 internal subnets, exposing every internal admin port, legacy Redis instance, and unauthenticated service to lateral scanning. Under SP 800-207, even a compromised machine on the office Wi-Fi or a breached pod in `us-east-1` cannot open a TCP connection past the PEP unless the PE verifies identity, device posture, and least-privilege policy—and the PA tears that session down dynamically the moment EDR flags suspicious behavior!

**How.** Enforce the three core architectural rules of SP 800-207:
1. All communication is secured regardless of network location (mTLS / TLS 1.3 inside the VPC as strictly as on the public internet, Chapter 7).
2. Access is granted **per session** with minimum scopes—never blanket subnet reachability.
3. Policy decisions evaluate **observable state** (authentication strength, device disk encryption/patch posture, behavioral risk) continuously rather than trusting a login from 8 hours ago.

**Edge Cases & Failure Modes.** Placing a Zero Trust proxy *only* at the corporate ingress while leaving internal microservices unauthenticated in a flat VPC creates an "M&M architecture" (crunchy shell, soft gooey center): one SSRF or RCE inside any service bypasses the outer PEP completely. Enforce microsegmentation and mTLS down to individual workloads (Section 13.3.1, Chapter 18).

---

### 13.1.2 CISA Zero Trust Maturity Model v2.0 & BeyondCorp

**What.** The **CISA Zero Trust Maturity Model (ZTMM) v2.0** charts pragmatic progression across five interdependent pillars—**Identity**, **Devices**, **Networks**, **Applications & Workloads**, and **Data**—from *Traditional* (static passwords, perimeter firewalls) through *Initial/Advanced* to *Optimal* (continuous phishing-resistant auth, attested devices, microsegmented encrypted meshes, dynamic data classification). Google's **BeyondCorp** pioneered this shift in industry by moving internal engineering tools off corporate VPNs onto public-internet-reachable **Identity-Aware Proxies (IAP)** that enforce device-certificate inventory + FIDO2 SSO + per-app authorization uniformly whether an employee sits in a coffee shop or inside headquarters.

**Why (Formal & Adversarial Lens).** Corporate VPNs grant implicit network-level trust to any authenticated endpoint: once a single developer laptop catches infostealer malware or an unpatched VPN edge appliance is exploited, the adversary sits inside a flat RFC 1918 subnet with lateral reach to internal git servers, build clusters, and staging databases. BeyondCorp collapses network location to zero trust weight by moving per-request identity and device verification directly in front of every application.

**How.** Avoid trying to hit "Optimal" across all five pillars simultaneously. Start with the highest-ROI sequence: (1) eliminate static VPN access to sensitive admin consoles via BeyondCorp-style IAP + FIDO2 AAL3 keys; (2) migrate cloud IAM and CI/CD to short-lived OIDC tokens; and (3) enforce workload-level mTLS + default-deny network policies inside production clusters.

**Edge Cases & Failure Modes.** **IAP bypass via direct origin exposure** breaks BeyondCorp silently: if an internal web application sits behind an Identity-Aware Proxy yet still listens directly on a routable VPC IP or public load balancer without validating the IAP's signed identity JWT (`X-Goog-IAP-JWT-Assertion` / mTLS client cert), any lateral attacker inside the VPC bypasses SSO and device posture completely.

---

### 13.1.3 Microsegmentation, Continuous Verification & Device Posture

**What.** **Microsegmentation** shrinks lateral blast radius by splitting flat networks into fine-grained identity-isolated zones (individual pods, services, or host processes) where only explicitly declared peer-to-peer flows succeed (Chapter 18). **Device Posture** signals verify hardware TPM enrollment, OS patch level, full-disk encryption, and active EDR before minting short-lived access grants.

**Why (Formal & Adversarial Lens).** Static login-time authentication assumes the endpoint remains trustworthy for the next 12 hours. In reality, an employee can disable disk encryption, fall weeks behind a critical browser zero-day patch, or trigger an EDR malware alert mid-session; continuous posture verification paired with microsegmentation bounds both *who* can talk and *how far* a compromised endpoint can pivot.

**How.** Issue hardware-backed TPM/Secure Enclave device certificates through MDM/SCEP, stream live EDR and OS-patch posture scores into your IdP Conditional Access / BeyondCorp PEP, enforce default-deny eBPF/mTLS policies between workload tiers, and trigger immediate CAEP session revocation (Chapter 11.3.3) whenever posture drops below policy thresholds.

**Edge Cases & Failure Modes.** Never rely on easily spoofed client-reported HTTP headers (`User-Agent`, self-asserted `X-Device-ID`) as device posture! Bind posture assertions cryptographically to hardware-backed **TPM / Secure Enclave device certificates** issued via MDM/ACME/SCEP and verified during mTLS or conditional-access evaluation.

---

## 13.2 Cloud IAM Architecture & Privilege-Escalation Analysis

In AWS, Azure, and GCP, **IAM is the true control plane**: whoever controls IAM writes security groups, reads KMS keys, attaches public load balancers, and spawns compute instances.

### 13.2.1 AWS, Azure & GCP IAM Policy Evaluation Semantics

**What.** Cloud providers evaluate authorization across multi-layered policy hierarchies where *one* permissive policy or *one* missing guardrail can undo dozens of tightly scoped roles:

| Cloud Provider | Principal / Hierarchy | Policy Evaluation Precedence | Key Guardrail Mechanism | Classic Escalation / Confused-Deputy Trap |
|---|---|---|---|---|
| **AWS IAM** | Account / Org OU -> Role / User / Resource | **Explicit Deny > SCPs > Resource Control Policy > Permission Boundary > Session Policy > Identity/Resource Allow** (Default Deny) | Service Control Policies (SCPs) + Permissions Boundaries | `iam:PassRole` + `lambda:CreateFunction` / `ec2:RunInstances`; missing `aws:SourceAccount` / `ExternalId` on cross-account trust |
| **Microsoft Entra / Azure RBAC** | Tenant -> Management Group -> Subscription -> RG -> Resource | Union of RBAC role assignments minus **Explicit Deny Assignments** & Azure Policy `Deny` | Conditional Access + Privileged Identity Mgmt (PIM JIT) + Deny Assignments | Over-broad `User Access Administrator` or Managed Identity attached to shared VM/Automation Account |
| **GCP IAM** | Organization -> Folder -> Project -> Resource | Additive **Allow** bindings inherited downward, restricted strictly by **IAM Deny Policies** & Org Policies | Organization Policy Constraints + IAM Conditions + Deny Policies | `iam.serviceAccounts.actAs` + Cloud Functions/Run deploy; `iam.serviceAccountTokens.create` impersonation |

**Why (Formal & Adversarial Lens).** Notice AWS's multi-gate intersection rule: when an SCP, a Permissions Boundary, and an Identity Policy all apply to a principal, an action succeeds **only if an Explicit Deny is absent AND every governing boundary layer explicitly allows it** (an intersection of sets!). Conversely, in GCP and Azure, IAM Allow roles inherit *additively* downward from Organization/Subscription scopes—meaning granting `roles/editor` or `Storage Blob Data Contributor` at a high Folder/Subscription level silently overrides restrictive project-level intent unless blocked by an explicit Deny Policy!

**How.** Enforce preventive org-wide guardrails (**AWS SCPs / RCPs**, **GCP Org Policies**, **Azure Policy**) at the top of the cloud hierarchy—banning root user API keys, disabling public S3/GCS bucket ACLs globally, requiring IMDSv2 (Chapter 22), and blocking IAM changes outside designated IaC CI/CD roles.

**Edge Cases & Failure Modes.** **Resource-based policy cross-account bypasses** catch teams relying solely on Identity Policies: in AWS, an S3 bucket policy or KMS key policy granting `Principal: "*"` (or a misconfigured `Principal: {"AWS": "arn:aws:iam::..."}` without `aws:PrincipalOrgID`) permits external accounts to bypass identity-policy restrictions unless blocked explicitly by an **AWS Resource Control Policy (RCP)** or SCP!

---

### 13.2.2 IAM Privilege-Escalation Graphs & Toxic Combinations

**What.** A developer who cannot directly call `iam:AttachUserPolicy` often *appears* unprivileged—yet still holds **full Administrator equivalence** through multi-hop **privilege-escalation paths**! Security researcher Spencer Gietzen cataloged over 20 indirect AWS IAM escalation primitives (mirrored closely in GCP and Azure) where combining two seemingly benign permissions lets an attacker pivot into an existing high-privilege role.

```mermaid
flowchart LR
    LowPriv["Compromised Dev / CI Principal<br/>Has: iam:PassRole + lambda:CreateFunction + lambda:InvokeFunction"] -->|"1. Create Lambda attaching Target AdminRole"| Lambda["New Lambda Function<br/>(Executes attacker Python code)"]
    TargetRole["Existing High-Priv AdminRole<br/>(Trusts lambda.amazonaws.com)"] -.->|"2. Passed via iam:PassRole"| Lambda
    Lambda -->|"3. Invoked by Attacker -> Steals AdminRole STS Creds / Mutates IAM"| Admin["Full Cloud Account Admin!"]
```

**Why (Formal & Adversarial Lens).** Cloud IAM permissions are **not isolated actions**; they form a **directed state-transition graph** (revisiting Chapter 3.1.1's HRU access-matrix dynamics over a finite cloud configuration!). Common "toxic combinations" include:
- **`iam:PassRole` + Compute Creation** (`ec2:RunInstances`, `lambda:CreateFunction`, `ecs:RegisterTaskDefinition`, `glue:CreateDevEndpoint`): launch attacker code running under a more privileged service role.
- **`sts:AssumeRole` Chains / `iam:UpdateAssumeRolePolicy`**: modify a privileged role's trust policy to trust yourself, then assume it.
- **Self-Mutation (`iam:PutUserPolicy`, `iam:CreatePolicyVersion`, `iam:SetDefaultPolicyVersion`)**: activate an older permissive policy version or write an inline `Allow *:*` policy.
- **GCP `iam.serviceAccounts.actAs` / `getAccessToken`**: impersonate an over-privileged Terraform/CI service account or deploy code onto it.

**How.** Model cloud accounts as directed graphs (using tools like `PMapper`, `Cloudsplaining`, or `Cartography` / Neo4j) in CI before applying Terraform: flag *any* principal that can reach `Admin` in $\le 3$ hops, scope `iam:PassRole` strictly with resource ARNs (`Resource: "arn:aws:iam::123:role/app-worker-*"`) and `iam:PassedToService` condition keys, and attach **Permissions Boundaries** to any role permitted to create new roles/lambdas!

**Edge Cases & Failure Modes.** Watch out for **Cross-Account Confused Deputy** bugs when integrating third-party SaaS monitoring/analytics vendors into your AWS account: if your IAM role trust policy grants `Principal: {"AWS": "arn:aws:iam::VENDOR_ACCT:root"}` without requiring a unique secret **`sts:ExternalId`** (or `aws:SourceAccount` for AWS services), *any other customer* of that vendor who guesses or brute-forces your predictable AWS Account ID can trick the vendor's shared infrastructure into assuming *your* IAM role!

---

### 13.2.3 Least-Privilege Governance, CIEM & Ephemeral Access

**What.** **Cloud Infrastructure Entitlement Management (CIEM)** continuously diffs granted IAM permissions against actual observed usage in CloudTrail / GCP Audit Logs over the past 30–90 days—automatically shrinking unused wildcards (`s3:*`, `kms:*`) toward minimal observed operations (`IAM Access Analyzer`) and isolating standing admin access behind JIT approval brokers.

**Why (Formal & Adversarial Lens).** Developers naturally start new cloud services with broad managed policies (`PowerUserAccess`, `s3:*`) to unblock feature delivery, and rarely circle back to prune unused permissions once code reaches production. Over time, dormant unused actions (`iam:PassRole`, `kms:Decrypt`, `sts:AssumeRole`) accumulate into high-leverage privilege-escalation graphs waiting for the first compromised workload.

**How.** Enable AWS IAM Access Analyzer / GCP IAM Recommender across all production accounts, generate least-privilege policy diffs in Terraform PRs automatically every 30 days, and enforce **Permissions Boundaries** on every developer-created IAM role so no team can ever mint a role exceeding its bounded ceiling.

**Edge Cases & Failure Modes.** Removing permissions blindly from 90-day logs can accidentally delete rare annual disaster-recovery or quarter-end billing permissions! Always roll out trimmed IAM policies with explicit Terraform drift tests and keep break-glass / emergency recovery roles separate and attested.

---

## 13.3 Workload Identity & Secrets Management

The hardest problem in automated infrastructure is **"Secret Zero"**: if an app needs a secret to decrypt its database credentials, what secret authenticates the app to the secrets manager?

### 13.3.1 Cryptographic Workload Identity (SPIFFE/SPIRE, Cloud OIDC/IRSA)

**What.** Hardcoding API keys, AWS `AKIA...` static access keys, or long-lived database passwords into `.env` files, Kubernetes Secrets, or container images guarantees eventual leakage. **Cryptographic Workload Identity** eliminates static bootstrap secrets by letting the underlying **trusted platform** (cloud hypervisor, Kubernetes API + kubelet, Linux kernel UID/container cgroup) attest *which* workload is running and issue short-lived cryptographic credentials directly:
- **Cloud Native Workload Federation (`AWS IRSA / Pod Identity`, `GCP Workload Identity`, `Azure Managed Identity`):** Pods or VMs receive a short-lived signed OIDC JWT from the Kubernetes/cloud control plane and exchange it via `sts:AssumeRoleWithWebIdentity` for ephemeral 1-hour cloud IAM credentials bound strictly to that Pod's ServiceAccount and Namespace!
- **SPIFFE / SPIRE (CNCF Graduated Standard):** Provides vendor-neutral, multi-cloud cryptographic identities (**SVIDs**—X.509 certificates or JWTs encoding `spiffe://trust-domain/workload-id`). A node-level **SPIRE Agent** verifies local kernel/container selectors (Linux UID, Docker image SHA256, K8s Pod label/ServiceAccount) via attested **Workload API** Unix domain sockets and rotates short-lived mTLS X.509 SVIDs automatically every few hours in RAM without touching disk!

```mermaid
sequenceDiagram
    autonumber
    participant Pod as Workload Pod (payments-api)
    participant Agent as Node SPIRE Agent (Unix Socket)
    participant Server as SPIRE Server (Root/Inter CA)
    participant Vault as HashiCorp Vault / DB

    Note over Pod,Agent: Workload connects via local Unix socket (Zero Secret Zero!)
    Pod->>Agent: Fetch X.509 SVID
    Agent->>Agent: Inspect OS Kernel PID/UID, cgroup & K8s Pod Attestation
    Agent-->>Pod: Short-lived X.509 SVID (spiffe://prod/ns/pay/sa/api, TTL=1h)
    Pod->>Vault: mTLS Login using X.509 SVID (Verify SAN URI)
    Vault-->>Pod: Dynamic per-lease Postgres creds (TTL=15m, auto-revoked!)
```

**Why.** Static keys live for years, get copied into developer laptops or Docker layer caches, and cannot tell you *which* individual container replica used them. Attested short-lived SVIDs and cloud OIDC tokens auto-expire within minutes/hours, never land in Git, and bind every action to an exact attested workload identity.

**How.** Migrate all Kubernetes workloads off static IAM keys onto **AWS Pod Identity / IRSA**, **GCP Workload Identity Federation**, or **SPIRE** DaemonSets emitting short-lived (`1h`) X.509 SVIDs over local Unix sockets; pin IAM trust policies explicitly to exact `(namespace, service_account, repo_ref)` claims rather than wildcards; and block pod egress to host EC2 IMDS (`169.254.169.254`).

**Edge Cases & Failure Modes.** Watch for **over-broad node attestation**: if a Kubernetes cluster attaches one shared IAM role directly to the EC2 **Node Instance Profile** instead of using Pod-level IRSA / Pod Identity, *every* pod on that node—including a low-privilege compromised frontend pod—can query IMDS (`169.254.169.254`) and steal the node's broad role! Always block pod access to host IMDS (or enforce IMDSv2 hop-limit=1 + Pod Identity / SPIRE) so workloads receive strictly scoped identities.

---

### 13.3.2 Secrets Managers (HashiCorp Vault, Cloud Secrets Managers) & Dynamic Secrets

**What.** Even with workload identity, applications still connect to third-party SaaS APIs or relational databases. **Dynamic Secrets** (pioneered by HashiCorp Vault) replace static shared database passwords with **on-demand, per-instance, time-bounded credentials**: when `payments-api` Pod #7 authenticates with its SPIFFE SVID or Kubernetes JWT, Vault connects to PostgreSQL as an administrative secret-engine role, runs `CREATE USER "v-k8s-pay-7a9f" WITH PASSWORD '...' VALID UNTIL '...'`, grants it scoped table permissions, and automatically drops that database user when the 15-minute lease expires!

**Why.** Dynamic secrets solve two chronic operational nightmares simultaneously: (1) **Zero shared-secret blast radius & painless rotation**—if Pod #7 is compromised or crashes, revoking its lease affects *only* that pod, while healthy replicas keep running smoothly; and (2) **Unambiguous forensics**—every SQL audit log entry maps directly to the exact pod lease `v-k8s-pay-7a9f` rather than a generic shared `"app_user"`.

**How.** Mount dynamic secrets in memory (`tmpfs` / Vault Agent sidecar / CSI Secrets Store Provider) rather than committing encrypted or base64-encoded strings into `kubectl apply` YAML (remember: Kubernetes `Secret` objects are merely base64-encoded in `etcd` unless KMS envelope encryption at rest is explicitly enabled, Chapter 18!).

**Edge Cases & Failure Modes.** **Database connection-pool exhaustion and lease-expiry storms** occur when dynamic Vault credentials expire simultaneously across 200 microservices during a brief Vault control-plane hiccup or when connection pools fail to reload rotated passwords cleanly. Stagger lease jitter (`TTL +/- 20%`), configure connection-pool credential refresh hooks with graceful overlap windows, and keep Vault HA clusters multi-AZ with automated unseal (`AWS KMS`/`HSM`).

---

### 13.3.3 Secret Scanning, Pre-Commit Prevention & Leak Response

**What.** Despite workload identity, developers occasionally paste Stripe keys, OpenAI tokens, or legacy `.pem` files into source code, commit messages, Slack channels, or CI build logs.

**Why (Formal & Adversarial Lens).** Public GitHub events are scraped continuously by automated attacker bots: empirically, an exposed AWS or OpenAI API key committed to a public repo is discovered and abused within **seconds to under 3 minutes**—far faster than manual PR review or periodic weekly scans can react.

**How.** Build a three-layer defense:
1. **Preventive Local & Push Protection:** Run `gitleaks` / `trufflehog` in pre-commit hooks *and* enable GitHub/GitLab **Push Protection** to reject commits matching high-entropy token prefixes (`ghp_`, `AKIA`, `sk_live_`, `-----BEGIN PRIVATE KEY-----`) before they ever enter Git history.
2. **Continuous History & Artifact Scanning:** Scan full Git history, container image layers, S3 buckets, and CI logs—remembering that deleting a secret in a *subsequent* commit leaves it permanently readable in `git log`!
3. **Automated Leak Response Playbook:** Treat every committed secret in a shared or public repo as **instantly compromised** (bots scrape public GitHub commits within seconds!): (a) revoke/rotate the secret *first*, (b) audit access logs for abuse during exposure, and (c) purge git history (`git filter-repo`) only *after* revocation.

**Edge Cases & Failure Modes.** **Forks, pull-request refs, and CI build-cache persistence** defeat `git filter-repo` history rewrites: even after rewriting `main`, GitHub preserves unreferenced dangling commit SHAs accessible via direct URL and third-party forks indefinitely. Never treat history rewriting as a substitute for immediate cryptographic revocation and key rotation.

---

## 13.4 Case Study, Lab & Research Frontier

### 13.4.1 Case Study: Cloud IAM Lateral Movement from a Leaked CI Key to Production Admin

**Incident Reconstruction.** A mid-size fintech company stored a static AWS IAM user access key (`AKIA...`) inside a third-party CI provider's environment variables so automated tests could push build artifacts to an S3 staging bucket. Although that IAM user had *no* direct `AdministratorAccess` policy attached, an attacker who compromised a developer's fork PR extracted the `AKIA...` credentials (Chapter 26) and enumerated its effective IAM graph:
1. The CI user held `iam:PassRole` on `*` plus `ec2:RunInstances` to spin up ephemeral test runners in staging.
2. Inside the same AWS account sat a legacy production deployment role `ProdDeployRole` trusting `ec2.amazonaws.com` with broad `AdministratorAccess`.
3. The attacker launched a micro EC2 instance passing `ProdDeployRole` via user-data script, queried IMDS for `ProdDeployRole`'s STS credentials, created a hidden backdoor IAM user, exfiltrated S3 customer backups, and disabled CloudTrail!

**How Zero Trust Controls Break Every Link.** Three controls covered in this chapter eliminate the chain cleanly: (1) replacing static `AKIA...` CI keys with **short-lived GitHub/GitLab OIDC federation** pinned strictly to `repo:org/app:ref:refs/heads/main` (Chapter 26); (2) scoping `iam:PassRole` strictly to `Resource: "arn:aws:iam::...:role/ci-test-runner"` with `iam:PassedToService: ec2.amazonaws.com` + SCPs separating staging and production accounts; and (3) flagging toxic `PassRole` escalation paths automatically in CI via IAM graph analysis.

---

### 13.4.2 Engineering Lab: IAM Privilege-Escalation Graph Audit & Vault Dynamic Secrets

**Objective.** Inside `labs/ch13-iam-vault/`, (1) write a Python **Cloud IAM Privilege-Escalation Graph Auditor** that parses an AWS-style IAM policy JSON snapshot, models direct permissions + indirect escalation edges (`iam:PassRole + lambda:CreateFunction`, `iam:PutUserPolicy`, `sts:AssumeRole`), catches a hidden multi-hop escalation path from a CI worker to `ProdAdmin`, and verifies remediation after scoping `PassRole`; and (2) simulate a **SPIFFE-authenticated dynamic secret lease broker** enforcing short TTLs and lease revocation.

**Setup.** Run `test_ch13_iam_vault.py` with Python 3.12 (`pytest==8.3.4`):

```python
# ch13_iam_vault_lab.py
from collections import deque
from dataclasses import dataclass
import secrets, time

@dataclass(frozen=True)
class IAMPrincipal:
    arn: str
    actions: frozenset[str]
    passrole_targets: frozenset[str]   # Allowed role ARNs for iam:PassRole ("*" = wildcard!)
    assumable_roles: frozenset[str]
    is_admin: bool = False

def find_escalation_paths(principals: dict[str, IAMPrincipal], start_arn: str) -> list[list[str]]:
    """BFS over Cloud IAM privilege-escalation graph to detect paths reaching any Admin principal."""
    queue = deque([[start_arn]])
    visited = {start_arn}
    admin_paths: list[list[str]] = []

    while queue:
        path = queue.popleft()
        cur = principals[path[-1]]
        if cur.is_admin and len(path) > 1:
            admin_paths.append(path)
            continue

        neighbors: list[tuple[str, str]] = []
        # 1. Direct AssumeRole edges
        if "sts:AssumeRole" in cur.actions:
            for target in cur.assumable_roles:
                neighbors.append((f"AssumeRole->{target}", target))

        # 2. Toxic Combination: iam:PassRole + compute deploy (Lambda / EC2)
        if "iam:PassRole" in cur.actions and (
            {"lambda:CreateFunction", "lambda:InvokeFunction"} <= cur.actions
            or "ec2:RunInstances" in cur.actions
        ):
            for arn, p in principals.items():
                if "*" in cur.passrole_targets or arn in cur.passrole_targets:
                    neighbors.append((f"PassRole+Compute->{arn}", arn))

        for edge_label, target_arn in neighbors:
            if target_arn in principals and target_arn not in visited:
                visited.add(target_arn)
                queue.append(path + [edge_label, target_arn])

    return admin_paths

class DynamicSecretBroker:
    def __init__(self, allowed_spiffe_db_map: dict[str, str]):
        self.policy = allowed_spiffe_db_map
        self.active_leases: dict[str, dict] = {}

    def issue_db_lease(self, spiffe_uri: str, ttl_sec: int = 300) -> dict:
        if spiffe_uri not in self.policy:
            raise PermissionError(f"Untrusted SPIFFE SVID: {spiffe_uri}")
        lease_id = f"lease_{secrets.token_hex(8)}"
        creds = {
            "lease_id": lease_id,
            "db_user": f"dyn_{secrets.token_hex(6)}",
            "db_pass": secrets.token_urlsafe(24),
            "role": self.policy[spiffe_uri],
            "expires_at": time.time() + ttl_sec,
        }
        self.active_leases[lease_id] = creds
        return creds

    def validate_db_auth(self, lease_id: str, db_pass: str, now: float | None = None) -> bool:
        rec = self.active_leases.get(lease_id)
        if not rec:
            return False
        if (now or time.time()) > rec["expires_at"]:
            self.active_leases.pop(lease_id, None)
            return False
        return secrets.compare_digest(rec["db_pass"], db_pass)

    def revoke_lease(self, lease_id: str) -> None:
        self.active_leases.pop(lease_id, None)
```

Now write `test_ch13_iam_vault.py`:

```python
# test_ch13_iam_vault.py
import time, pytest
from ch13_iam_vault_lab import IAMPrincipal, find_escalation_paths, DynamicSecretBroker

def test_iam_escalation_graph_detects_and_remediates_passrole():
    vuln_env = {
        "arn:ci-worker": IAMPrincipal(
            "arn:ci-worker",
            frozenset({"iam:PassRole", "lambda:CreateFunction", "lambda:InvokeFunction"}),
            passrole_targets=frozenset({"*"}),  # Wildcard PassRole!
            assumable_roles=frozenset(),
        ),
        "arn:lambda-app": IAMPrincipal("arn:lambda-app", frozenset(), frozenset(), frozenset()),
        "arn:prod-admin": IAMPrincipal("arn:prod-admin", frozenset({"*"}), frozenset(), frozenset(), is_admin=True),
    }
    paths = find_escalation_paths(vuln_env, "arn:ci-worker")
    assert len(paths) == 1 and "PassRole+Compute->arn:prod-admin" in paths[0]

    # Remediation: scope iam:PassRole strictly to arn:lambda-app (remove wildcard!)
    fixed_env = dict(vuln_env)
    fixed_env["arn:ci-worker"] = IAMPrincipal(
        "arn:ci-worker",
        frozenset({"iam:PassRole", "lambda:CreateFunction", "lambda:InvokeFunction"}),
        passrole_targets=frozenset({"arn:lambda-app"}),
        assumable_roles=frozenset(),
    )
    assert find_escalation_paths(fixed_env, "arn:ci-worker") == []

def test_dynamic_secret_lease_lifecycle():
    broker = DynamicSecretBroker({"spiffe://prod/ns/pay/sa/billing": "billing_rw"})
    with pytest.raises(PermissionError):
        broker.issue_db_lease("spiffe://prod/ns/dev/sa/untrusted")

    lease = broker.issue_db_lease("spiffe://prod/ns/pay/sa/billing", ttl_sec=60)
    assert broker.validate_db_auth(lease["lease_id"], lease["db_pass"]) is True
    # Expired lease fails closed automatically
    assert broker.validate_db_auth(lease["lease_id"], lease["db_pass"], now=time.time() + 120) is False

    # Explicit revocation destroys active lease immediately
    lease2 = broker.issue_db_lease("spiffe://prod/ns/pay/sa/billing", ttl_sec=300)
    broker.revoke_lease(lease2["lease_id"])
    assert broker.validate_db_auth(lease2["lease_id"], lease2["db_pass"]) is False
```

**Verification.** Run `.venv/bin/pytest -q test_ch13_iam_vault.py` and confirm `2 passed`.

**Edge Cases & Failure Modes.** Note that `find_escalation_paths` checks role-to-role edges; real AWS audits must *also* check resource-based policies (KMS key policies, S3 bucket policies, Lambda resource policies) and SCP/Permission Boundary intersections, because an SCP blocking `iam:PassRole` on admin roles breaks the edge even if the identity policy looks permissive!

---

### 13.4.3 MS Exercises & PhD Open Problems

#### MS Applied & Analytical Exercises

1. **AWS Policy Intersection Trace:** An IAM User holds an Identity Policy allowing `s3:*` on `*`, a Permissions Boundary allowing `s3:GetObject` and `s3:PutObject` on `arn:aws:s3:::team-data/*`, an Org SCP denying `s3:PutObject` without `aws:SecureTransport=true`, and a Bucket Policy explicitly denying all principals outside `aws:SourceVpce = vpce-123`. Determine whether `s3:GetObject`, `s3:PutObject` over HTTP, `s3:DeleteObject`, and `s3:PutObject` over HTTPS from `vpce-123` succeed or fail, citing exact evaluation precedence.
2. **ExternalId Confused-Deputy Proof:** Explain step by step how an attacker tenant at a SaaS cloud-monitoring vendor abuses an overly permissive AWS cross-account role lacking `sts:ExternalId`, and write the exact fixed JSON IAM trust policy.
3. **Zero Trust Migration Roadmap:** A healthcare company runs a legacy on-prem monolith behind a Cisco VPN plus 12 new Kubernetes microservices on AWS. Design a phased 6-month ZTA plan aligned with CISA ZTMM v2.0 covering Identity, Devices, Workloads (SPIFFE/IRSA), and Secret Zero elimination.

#### PhD Open Research Problems

1. **Minimum-Cut Remediation on Enterprise Cloud IAM Graphs:** Real enterprise clouds contain tens of thousands of roles, transitive trusts, and CI pipelines forming dense privilege-escalation graphs. How can graph min-cut and SMT synthesis compute the *minimal permission removals* needed to sever all Tier-0 escalation paths while guaranteeing zero disruption to active production workloads?
2. **Formal Composition of Heterogeneous Zero Trust Policies:** Enterprises enforce Zero Trust across IdP Conditional Access, BeyondCorp IAPs, Kubernetes Cilium/Kyverno, and Cloud IAM simultaneously—often using incompatible policy semantics. How can unified formal models verify end-to-end invariant preservation across all enforcement hops?
3. **Hardware-Rooted Workload Attestation in Multi-Tenant Serverless & GPU Clouds:** As workloads run across ephemeral serverless microVMs and confidential GPU nodes (Chapter 16), how can SPIFFE-like workload identity protocols incorporate real-time TEE attestation measurements into sub-10ms dynamic secret issuance?

---

## Key Takeaways

- **Identity replaces network location:** Under NIST SP 800-207, enforce continuous verification of principal identity, device posture, and least-privilege context on every request—inside VPCs as strictly as on the edge.
- **Audit Cloud IAM as a directed escalation graph:** Check SCP/Boundary intersections and hunt toxic combinations (`iam:PassRole` + compute, `AssumeRole` chains, `actAs`, missing `ExternalId`) before applying IaC.
- **Eliminate Secret Zero via Workload Identity:** Replace static cloud keys and shared DB passwords with IRSA/OIDC federation, SPIFFE/SPIRE short-lived SVIDs, and dynamic per-lease secrets.
- **Defend Git and build artifacts against leaked secrets:** Combine pre-commit/push protection, full-history scanning, and immediate revocation-first response playbooks.
