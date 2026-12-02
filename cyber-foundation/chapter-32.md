# Chapter 32: Vulnerability Management, Offensive Security & Coordinated Disclosure

> **Part:** Part VIII — Detection, Response, Resilience & Profession
> **Thesis:** Security teams cannot patch everything; effective programs prioritize by real exploitation likelihood (CVSS v4 + EPSS + KEV + reachability), validate defenses continuously via purple teaming, and turn external researcher reports into systemic fixes.
> **Target Depth:** Graduate Textbook + Senior Security Engineering Reference (~4,200 words)
> **Prerequisites:** Chapter 4 (Risk/SLA Metrics), Chapter 25 (SBOM/VEX), Chapter 30 (Detection Engineering) | **Sets Up:** Chapter 33 (Legal Safe Harbor & EU CRA)

---

Every week, thousands of new Common Vulnerabilities and Exposures (**CVEs**) are published across operating systems, container packages, and open-source libraries. Organizations that try to triage that firehose using naive **raw CVSS severity thresholds** (`"Patch all High/Critical CVEs >= 7.0 in 14 days"`) drown engineering teams in tens of thousands of alerts—over 90% of which are either unreachable in the deployed application or never exploited in the wild. Exhausted squads miss the tiny handful of actively weaponized flaws that attackers actually use to breach networks.

Modern vulnerability management replaces blind CVSS sorting with **risk-based prioritization** fusing **CVSS v4.0**, **EPSS (Exploit Prediction Scoring System)**, **CISA KEV (Known Exploited Vulnerabilities)**, and **VEX reachability**. It pairs prioritized patching with continuous offensive validation (**Purple Teaming & BAS**) and turns external security researcher reports (**Coordinated Vulnerability Disclosure & `security.txt`**) into systemic, variant-eliminating engineering fixes.

---

## 32.1 Risk-Based Vulnerability Management

### 32.1.1 CVSS v4.0, EPSS & CISA KEV Prioritization

**What.** Three distinct signals govern vulnerability triage, and confusing them destroys prioritization accuracy:
1. **CVSS v4.0 (Common Vulnerability Scoring System):** Measures *intrinsic technical severity* (`Base` metrics such as Attack Vector, Privileges Required, Confidentiality/Integrity/Availability impact), augmented in v4.0 with **Threat (`E` Exploit Maturity)** and **Environmental** modifiers. Critically, Base CVSS measures *what happens if exploited*, **not *whether* anyone will exploit it**.
2. **EPSS (Exploit Prediction Scoring System, FIRST.org):** A data-driven statistical model estimating the **probability ($0.0$ to $1.0$) that a specific CVE will observe exploitation activity in the wild within the next 30 days**. Empirically, fewer than ~5–7% of published CVEs are ever exploited publicly.
3. **CISA KEV Catalog:** An authoritative, curated list of CVEs with **confirmed active real-world exploitation**—representing immediate non-negotiable emergency remediation priority regardless of CVSS score (for example, an info-leak CVSS 5.3 chained into a zero-click VPN takeover).

**Why (Formal & Adversarial Lens).** Prioritization is an explicit **resource-allocation optimization under adversarial selection**: engineering patch capacity is finite, while adversaries concentrate overwhelmingly on internet-facing RCE, auth-bypass, and privilege-escalation flaws with reliable public exploits. Sorting purely by Base CVSS treats a theoretical DoS in an unreachable internal XML library identically to an actively exploited VPN gateway RCE, guaranteeing missed SLAs and alert fatigue.

```mermaid
flowchart TD
    CVE["New CVE Detected in Asset / SBOM"] --> Q1{"In CISA KEV or<br/>Active Threat Intel?"}
    Q1 -->|"Yes"| P0["P0 Emergency SLA (24–72h)<br/>Patch or Virtual Patch Immediately"]
    Q1 -->|"No"| Q2{"Reachable in Code /<br/>Exposed at Boundary? (VEX)"}
    Q2 -->|"No (Unreachable)"| Defer["P4 Track / VEX 'not_affected'<br/>Batch in routine maintenance"]
    Q2 -->|"Yes"| Q3{"EPSS >= 0.10 (10%) or<br/>Public PoC + High-Value Asset?"}
    Q3 -->|"Yes"| P1["P1 Urgent SLA (7–14 days)"]
    Q3 -->|"No (Low EPSS & Internal)"| P2["P2/P3 Scheduled SLA (30–90 days)"]
```

| Signal / Metric | What It Measures | Scale / Format | Primary Engineering Role | Failure Mode if Used Alone |
|---|---|---|---|---|
| **CVSS v4.0 Base** | Technical severity if exploited | `0.0 – 10.0` | Baseline impact classification | Floods teams with unexploited `7.5+` bugs (>90% noise) |
| **EPSS** | 30-day wild exploitation probability | `0.00 – 1.00` (+ percentile) | Separates likely targets from theoretical bugs | Under-weights brand-new zero-days before signals accrue |
| **CISA KEV** | Confirmed active exploitation | Binary (`In Catalog / Not`) | Immediate P0 escalation trigger | Lagging indicator for bespoke targeted attacks |
| **VEX / Reachability** | Call-graph & network exposure | `affected / not_affected` | Eliminates unreachable transitive library CVEs (Ch. 25) | Dynamic-language reflection gaps (Ch. 25.4.3) |

**How.** Combine all four into one deterministic triage funnel: **KEV $\to$ Internet Exposure / Reachability $\to$ EPSS $\ge 10\%$ $\to$ Asset Criticality**. Organizations deploying KEV + EPSS + reachability routinely shrink urgent weekly patching queues by **80–93%** while dramatically improving patch speed on genuine threats. Integrate EPSS and KEV daily feeds directly into your CI/CD vulnerability management database (`DefectDojo`, `Dependency-Track`, or custom pipeline) so tickets escalate automatically the hour a dormant CVE jumps into KEV or crosses `EPSS >= 0.10`.

**Edge Cases & Failure Modes.** **EPSS lag on brand-new zero-days and bespoke internal bugs** is a crucial blind spot: on Day 0 of a freshly disclosed edge-appliance exploit—before IDS sensors and dark-web crawlers feed EPSS features—the model may still output `EPSS = 0.01`. Similarly, custom internal application vulnerabilities (BOLA, business logic) have no CVE ID at all. Combine automated EPSS/KEV triage with human threat-intel override triggers for newly disclosed perimeter RCEs and bespoke AppSec findings.

---

### 32.1.2 Asset Inventory, Continuous Attack-Surface Management (ASM) & Patch SLAs

**What.** **Asset Inventory** and **Continuous Attack-Surface Management (ASM)** maintain a live, continuously reconciled graph of every public IP, DNS record, TLS certificate, cloud workload, container image, and SaaS integration owned by the organization, mapped to an accountable engineering owner and enforced through risk-tiered **patch SLAs** (`P0 KEV Exposed: 48h`, `P1 High EPSS / Exposed High: 14d`, `P2 Medium: 30d`, `P3 Backlog: 90d`).

**Why (Formal & Adversarial Lens).** You cannot patch what you do not know exists. Forgotten marketing microsites, unmaintained staging EC2 instances, shadow SaaS integrations, and expired DNS CNAMEs (**dangling DNS subdomain takeovers**, where an attacker claims an abandoned AWS S3 bucket, GitHub Pages repo, or Azure App Service still pointed to by `promo.company.com`, gaining same-site cookie and phishing authority) account for a disproportionate share of real initial compromises.

**How.** Build asset inventory from **authoritative cloud APIs and external discovery combined** rather than manually edited CMDB spreadsheets:
1. **Cloud & Build Ground Truth:** Poll AWS Organizations, GCP Asset Inventory, Azure Resource Graph, Kubernetes clusters, and CI/CD SBOM registries continuously, enforcing mandatory `owner_team` and `service_tier` IaC tags at Terraform plan time.
2. **Continuous External ASM:** Monitor Certificate Transparency (CT) logs (Chapter 6.2.2), authoritative DNS zones, BGP/ASN IP ranges, and periodic port/banner sweeps (`nuclei`/`httpx`) to catch unowned shadow assets and dangling CNAMEs within 24 hours.
3. **SLA Accountability:** Route SLA tickets directly into the owning squad's Jira/Linear board with automated escalation to engineering leadership on breach—paired with **paved-road automated base-image rebuilds** so teams do not burn sprints manually bumping Alpine/Debian patch levels.

**Edge Cases & Failure Modes.** **Orphaned ownership after re-orgs** causes critical P0 alerts to bounce silently into dead Slack channels or inactive email aliases. Tie asset tags to live organizational directory groups (`PagerDuty`/HRIS team IDs) rather than individual usernames, and fail CI deploys that lack a valid active owning team.

---

### 32.1.3 Compensating Controls & Virtual Patching

**What.** **Compensating Controls** and **Virtual Patching** reduce exploitability at a surrounding boundary when an upstream vendor patch does not yet exist, breaks a mission-critical production schema, or targets legacy OT/ICS hardware that cannot reboot mid-shift (Chapter 19).

**Why (Formal & Adversarial Lens).** Waiting passively for a vendor maintenance window while active scanning hits an exposed zero-day guarantees breach; conversely, forcing an untested emergency binary upgrade onto a core payment ledger or industrial PLC risks catastrophic outage. Targeted compensating controls buy safe engineering runway *only* when they block the root vulnerability class rather than one superficial exploit string.

**How.** Layer compensating controls from strongest structural isolation down to request filtering:
1. **Feature / Surface Removal:** Disable the vulnerable feature flag, unused admin route, or legacy protocol (`JNDI`, `XML external entities`, `HTTP/1.0`) at config level.
2. **Network & Identity Gating:** Restrict security-group or reverse-proxy ingress strictly to authenticated VPN/mTLS peers or zero-trust identity proxies (`IAP`/`Cloudflare Access`), eliminating unauthenticated internet reachability immediately.
3. **Runtime & WAF Virtual Patching:** Apply targeted Envoy/WAF rules matching canonicalized exploit invariants or confine a vulnerable parser inside a seccomp/Landlock sandbox (Chapter 14). Record every virtual patch as a **time-bound risk exception** (Chapter 4.3.2) with an explicit expiry date and a linked permanent-remediation ticket.

**Edge Cases & Failure Modes.** **WAF parser differentials** routinely defeat naive regex virtual patches: an attacker bypasses a rule matching `${jndi:ldap://` using nested lookups (`${${lower:j}ndi:...}`), chunked transfer encoding, Unicode normalization, or HTTP/2 header smuggling (Chapter 20). Never mark a CVE "permanently resolved" solely because a WAF signature is enabled; validate virtual patches with adversarial bypass probes during purple-team testing.

---

## 32.2 Offensive Security Validation

### 32.2.1 Penetration Testing vs. Red Teaming vs. Purple Teaming

**What.** Offensive exercises serve three distinct operational purposes:
- **Penetration Testing:** Time-boxed, scoped assessment aiming to discover as many technical vulnerabilities as possible across a defined web app, API, or network (`"find all flaws in Billing v2 before launch"`).
- **Red Teaming:** Adversarial, goal-oriented covert simulation testing the *entire* defensive organization (people, processes, EDR, SOC detection, IR response) against realistic APT TTPs without warning defenders (`"steal customer PII from Prod without triggering P1 eviction"`).
- **Purple Teaming:** Collaborative, transparent engineering sprints uniting offensive operators ("Red") and detection/platform engineers ("Blue") side by side at the same terminal—executing one ATT&CK technique at a time (`PassRole`, `SSRF`, `Kerberoasting`), watching live SIEM/EDR logs, and tuning detections immediately until every high-risk TTP fires reliably!

**Why (Formal & Adversarial Lens).** Traditional annual compliance pentests produce 80-page PDF reports once a year while leaving detection teams completely blind; conversely, launching a covert Red Team against an immature organization with zero logging wastes operator effort proving what defenders already suspected. **Purple Teaming** accelerates maturity far faster by pairing offensive tradecraft directly with detection and platform engineers to turn every executed technique into permanent, unit-tested **Detection-as-Code rules (Chapter 30)** and architectural fixes.

**How.** Match the exercise to organizational maturity: run **scoped pentests** before major high-risk launches (new payment flows, auth refactors, MCP agent integrations); run **quarterly Purple-Team sprints** walking prioritized MITRE ATT&CK kill chains step by step in shared terminals while verifying telemetry ingestion and Sigma alerting live; and reserve **covert Red Teams** for mature programs validating SOC triage, ICS escalation, and out-of-band Incident Response end to end.

**Edge Cases & Failure Modes.** **Scope distortion ("checkbox pentesting")** happens when teams exclude production IAM, third-party SaaS integrations, or realistic user-session setups from test scope—creating a green report while real attackers walk straight through excluded cloud trust boundaries. Ensure offensive engagements cover realistic cross-boundary assumptions rather than sterile single-service staging mocks.

---

### 32.2.2 Continuous Breach & Attack Simulation (BAS) & Adversary Emulation

**What.** **Breach & Attack Simulation (BAS)** and **Adversary Emulation** automate continuous, safe replay of synthetic attacker techniques (`Atomic Red Team`, `MITRE CALDERA`, custom canary harnesses) across endpoints, cloud accounts, and egress proxies to verify continuously that preventive controls block and detection pipelines alert.

**Why (Formal & Adversarial Lens).** Security controls decay silently through normal engineering entropy: a Terraform refactor accidentally opens egress port `443` bypassing the proxy, a Kubernetes upgrade breaks an eBPF DaemonSet, or an upstream log field rename silently disables three high-priority Sigma rules. Continuous BAS converts one-off annual validation into deterministic **regression testing for defense-in-depth**.

**How.** Schedule lightweight, explicitly tagged canary simulations (`user_agent: sec-bas-canary`, dedicated synthetic IAM test roles) across staging and selected production canary hosts: test SSRF egress blocking toward metadata IPs, verify KMS anomaly alerts fire within SLA, confirm `pods/exec` alerts reach PagerDuty/Slack test channels, and graph **detection coverage drift** weekly alongside service uptime SLOs.

**Edge Cases & Failure Modes.** **Overfitting detections to BAS signatures** creates dangerous false confidence: if engineers write a Sigma rule matching the exact static command string shipped in `Atomic Red Team` (`whoami /all && net group`), BAS dashboards turn 100% green while trivial attacker variations evade detection completely. Rotate emulation variants regularly and test *behavioral invariants* rather than canned BAS strings.

---

### 32.2.3 Offensive Tooling Ethics & Operational Safety

**What.** **Offensive Operational Safety** governs the legal, technical, and ethical safeguards required whenever internal or external operators probe live infrastructure: signed **Rules of Engagement (RoE)**, strict target scoping, segregated test accounts, encrypted finding storage, and mandatory post-engagement artifact cleanup.

**Why (Formal & Adversarial Lens).** Poorly controlled offensive exercises cause real breaches and outages: unauthenticated test web shells left behind on a staging server get discovered and hijacked by real ransomware actors weeks later; unencrypted pentest reports emailed across corporate laptops become ready-made attack blueprints if stolen; and aggressive automated scanners knock over fragile legacy APIs or trip third-party SaaS rate limits.

**How.** Enforce a non-negotiable pre-flight and teardown checklist for every engagement:
1. **Explicit Signed RoE & Deconfliction:** Enumerate exact authorized CIDRs, domains, cloud account IDs, prohibited actions (DoS, social engineering outside explicit approval, modifying real customer PII), and an emergency "stop-test" hotline.
2. **Traceable Artifact Manifest:** Log every temporary SSH key, test IAM role, uploaded canary file, and database record created during testing in a timestamped ledger; verify 100% deletion with an independent blue-team check upon closeout.
3. **Proof-of-Concept Minimization:** When demonstrating RCE or SQLi, prove impact safely (e.g., reading `SELECT version()` or writing a benign signed canary file rather than dumping real customer PII tables).

**Edge Cases & Failure Modes.** **Shared-infrastructure collateral impact** arises in multi-tenant clouds and SaaS platforms: scanning a shared CDN edge IP or third-party vendor subdomain without vendor authorization violates terms of service and computer-crime statutes (Chapter 33.1.1). Verify reverse-DNS ownership and cloud account boundaries strictly before launching active probes.

---

## 32.3 Coordinated Vulnerability Disclosure (CVD) & Bug Bounties

External security researchers constantly probe public software and APIs; organizations decide only whether those findings arrive constructively through an encrypted disclosure channel or unexpectedly on underground leak sites.

### 32.3.1 VDP, Safe Harbor, Embargoes & Multi-Party Coordination (CERT/CC)

**What.** A **Vulnerability Disclosure Policy (VDP)** establishes a clear, friction-free intake path—anchored by **`/.well-known/security.txt` (RFC 9116)**—including:
- Direct PGP-encrypted contact channels (`security@company.com`) and expected response SLAs (e.g., acknowledge within 2 business days).
- Explicit **Legal Safe Harbor** promising not to pursue CFAA/DMCA legal action against good-faith security researchers adhering to policy boundaries (protecting both researchers and the company, Chapter 33.1.1!).
- Predictable **Coordinated Vulnerability Disclosure (CVD)** embargo timelines (typically **90 days** from report to public disclosure, accelerated only when active in-the-wild exploitation is observed), CVE Numbering Authority (**CNA**) ID assignment, and **multi-party coordination** (via **CERT/CC** or GitHub Security Advisories) when a shared upstream flaw affects dozens of downstream vendors simultaneously (such as `Terrapin` or `HTTP/2 Rapid Reset`!).

**Why (Formal & Adversarial Lens).** Without an accessible VDP and explicit Legal Safe Harbor, good-faith researchers who stumble upon an exposed API or memory corruption bug face chilling legal ambiguity under the CFAA and international computer-crime statutes—driving them either to walk away silently (leaving the bug open for malicious actors) or to publish uncoordinated zero-day disclosures on social media. Conversely, predictable 90-day embargoes (pioneered by Google Project Zero) prevent vendors from burying critical bugs indefinitely behind perpetual NDAs.

**How.** Host a PGP-signed **`https://<domain>/.well-known/security.txt`** file conforming strictly to **RFC 9116** (`Contact:`, `Expires:` refreshed semi-annually, `Encryption:`, `Policy:`, `Canonical:`), establish a backed intake queue monitored with explicit acknowledgment SLAs (`<= 2 business days`), and use **GitHub Security Advisories (GHSA)** or **CERT/CC VINCE** when coordinating multi-vendor embargoes across shared open-source ecosystems.

```mermaid
flowchart LR
    T0["Day 0: Researcher Reports Flaw<br/>(via /.well-known/security.txt)"] --> T2["Day 2: Triage & Reproduce<br/>Confirm Safe Harbor & Assign Owner"]
    T2 --> T30["Days 3–45: Root-Cause Fix +<br/>Variant Hunt + CI Regression Test"]
    T30 --> T60["Days 45–80: Patch Rollout /<br/>Multi-Vendor Embargo Sync (CERT/CC)"]
    T60 --> T90["Day 90: Coordinated Public Advisory<br/>CVE Published + Researcher Credit"]
```

**Edge Cases & Failure Modes.** **Expired `security.txt` files and broken PGP keys** turn VDPs into silent dead-ends; automate CI checks failing 30 days before `Expires:` lapses. During multi-vendor embargoes, **silent upstream patch leaks** (committing a descriptive fix commit to a public GitHub repo weeks before the embargo lifts) allow automated commit-watchers to reverse-engineer 1-day exploits within hours—develop fixes inside private security forks until coordinated release day.

---

### 32.3.2 Designing Effective Bug Bounty Programs

**What.** **Bug Bounty Programs** pair a baseline VDP with financial incentives rewarding external researchers proportionally to verified security impact (`Critical RCE / Cross-Tenant BOLA / Model-Weight Exfiltration` paying orders of magnitude more than low-impact missing headers), operated either privately (invite-only) during early maturity or publicly once internal AppSec hygiene stabilizes.

**Why (Formal & Adversarial Lens).** Launching a public bug bounty *before* fixing basic internal hygiene (exposed staging portals, automated SAST/DAST findings, default misconfigurations) wastes budget paying thousands of dollars for trivial bugs your own CI scanners should have caught for free. Once mature, however, top external researchers bring diverse adversarial creativity impossible to hire entirely in-house—provided triage speed, fair severity calibration, and clear scope keep elite hunters motivated.

**How.** Structure bounty tables explicitly around **asset tier and demonstrated exploit impact** rather than raw vulnerability class names, publish clear **in-scope / out-of-scope rules** and known-issue lists, commit to transparent **duplicate-handling policies** (paying first valid report, awarding bonus visibility where appropriate), and enforce **proof-of-exploit intake gates** requiring reproducible minimal steps/scripts to filter automated scanner dumps and AI-generated report slop without burning triage engineer hours.

**Edge Cases & Failure Modes.** **AI-generated vulnerability report floods** have overwhelmed public open-source and enterprise bounty queues since 2024: low-effort submitters paste plausible-sounding LLM hallucinations citing nonexistent code paths or unexploitable theoretical races. Require structured submission templates (`affected endpoint/commit`, `exact reproducer script`, `concrete impact trace`) and throttle repeat non-reproducible submitters to protect triage capacity for genuine critical findings.

---

### 32.3.3 Root-Cause Remediation Beyond Point Patches

**What.** Fixing a single researcher-reported bug without systemic follow-through wastes the highest-signal feedback your program receives. Every confirmed external report should trigger a mandatory four-step **Variant-Elimination Loop**:
1. **Patch** the immediate endpoint + deploy compensating detection if exploitation may already have occurred.
2. **Variant Hunt** across every sibling microservice/repo (`Semgrep` / `CodeQL`) to catch identical copy-pasted bugs before researchers find them next week.
3. **Add Automated CI Regression Tests** (AuthZ matrix / Semgrep guardrail, Chapter 24) preventing re-introduction.
4. **Upgrade the Paved Road** so new code inherits the structural fix automatically.

**Why (Formal & Adversarial Lens).** Researchers frequently discover one instance of a systemic pattern (e.g., an unvalidated tenant ID in one GraphQL resolver, or an unpinned redirect helper shared across 12 services) and immediately hunt sibling endpoints for repeat payouts—just as real adversaries do. Point-patching one handler leaves the underlying vulnerability class alive across the codebase.

**How.** Assign every P0/P1 vulnerability or bounty payout a mandatory follow-up engineering review answering three questions: (a) *"Where else in our fleet does this anti-pattern exist?"* (answered with a repo-wide `Semgrep`/`CodeQL` query), (b) *"Did attackers already exploit this before disclosure?"* (answered with a Chapter 30 data-lake threat hunt), and (c) *"What framework default, compiler check, or library wrapper eliminates this entire class permanently?"* Track **repeat vulnerability class rate** as a quarterly leadership KPI.

**Edge Cases & Failure Modes.** **Variant-hunt fatigue** occurs when AppSec files 40 low-context copy-paste tickets across product teams without upgrading the underlying library. Prioritize fixing the shared abstraction (e.g., enforcing scoped repository access or strict URL allowlisting inside the central HTTP client) so one pull request eliminates dozens of variants cleanly.

---

## 32.4 Case Study, Lab & Research Frontier

### 32.4.1 Case Study: Log4j Emergency Triage & Purple-Team Detection Uplift

When **Log4Shell (`CVE-2021-44228`)** dropped in December 2021, organizations diverged sharply into two camps. Firms lacking build-time **SBOMs** and **ASM inventories** spent weeks manually grepping servers and emailing vendor questionnaires while attackers scanned and compromised unpatched edge appliances within hours of PoC release. By contrast, mature engineering organizations queried their centralized SBOM/container inventory in minutes to isolate every workload shipping `log4j-core` (`2.0-beta9` through `2.14.1`), applied immediate virtual patches (disabling `JndiLookup`, filtering `${jndi:`, and blocking outbound `LDAP`/`RMI` egress via proxy), and launched rapid **purple-team validation** firing benign `${jndi:ldap://canary...}` probes across staging/prod ingress to verify WAF rules, eBPF egress blocks, and SIEM alerts fired end-to-end.

---

### 32.4.2 Engineering Lab: EPSS/KEV Triage Engine & Mini Purple-Team Exercise

**Objective.** Inside `labs/ch32-epss-kev-purple/`, build a Python **Risk-Based Vulnerability Triage Engine (`ch32_triage.py`)** ingesting sample CVE findings enriched with `CVSS v4`, `EPSS`, `KEV`, `VEX reachability`, and `internet_exposed` metadata—demonstrating how risk-based prioritization drops urgent P0/P1 noise cleanly while elevating even moderate-CVSS actively exploited KEVs. Pair with a synthetic purple-team detection validator ensuring simulated attack probes match expected SIEM alerts.

**Setup.** Python 3.12 (`pytest==8.3.4`):

```python
# ch32_triage.py
def prioritize_cve(finding: dict) -> dict:
    """
    Deterministic Risk-Based Triage Funnel:
      P0 (48h): In CISA KEV (if affected/reachable or unknown VEX)
      P1 (14d): Reachable + (EPSS >= 0.10 OR (exposed & CVSS >= 7.0))
      P2 (30d): Reachable + CVSS >= 7.0 (low EPSS internal)
      P4 (Defer): Verified VEX 'not_affected' (unreachable) -> zero urgent noise!
    """
    if finding.get("vex_status") == "not_affected" and not finding.get("in_kev"):
        return {"cve": finding["cve"], "priority": "P4_DEFER", "sla_days": None}
    if finding.get("in_kev"):
        return {"cve": finding["cve"], "priority": "P0_EMERGENCY", "sla_days": 2}
    epss = finding.get("epss", 0.0)
    cvss = finding.get("cvss", 0.0)
    exposed = finding.get("internet_exposed", False)
    if epss >= 0.10 or (exposed and cvss >= 7.0):
        return {"cve": finding["cve"], "priority": "P1_URGENT", "sla_days": 14}
    if cvss >= 7.0:
        return {"cve": finding["cve"], "priority": "P2_SCHEDULED", "sla_days": 30}
    return {"cve": finding["cve"], "priority": "P3_BACKLOG", "sla_days": 90}

def test_triage_and_purple_validation():
    findings = [
        # High CVSS 9.8, yet unreachable via VEX & tiny EPSS -> deferred cleanly!
        {"cve": "CVE-2025-0001", "cvss": 9.8, "epss": 0.002, "in_kev": False, "vex_status": "not_affected", "internet_exposed": False},
        # Moderate CVSS 5.3, yet IN CISA KEV -> P0 Emergency (48h)!
        {"cve": "CVE-2025-0002", "cvss": 5.3, "epss": 0.88, "in_kev": True, "vex_status": "affected", "internet_exposed": True},
        # Reachable CVSS 7.5 with high EPSS 0.35 -> P1 Urgent (14d)
        {"cve": "CVE-2025-0003", "cvss": 7.5, "epss": 0.35, "in_kev": False, "vex_status": "affected", "internet_exposed": False},
    ]
    ranked = {r["cve"]: r for r in map(prioritize_cve, findings)}
    assert ranked["CVE-2025-0001"]["priority"] == "P4_DEFER"
    assert ranked["CVE-2025-0002"]["priority"] == "P0_EMERGENCY" and ranked["CVE-2025-0002"]["sla_days"] == 2
    assert ranked["CVE-2025-0003"]["priority"] == "P1_URGENT"
```

**Verification.** Run `.venv/bin/pytest -q ch32_triage.py` (`1 passed`), and inspect a live `/.well-known/security.txt` file verifying RFC 9116 `Contact:`, `Expires:`, `Encryption:`, and `Policy:` fields.

---

### 32.4.3 MS Exercises & PhD Open Problems

#### MS Applied & Analytical Exercises

1. **Four-Tier Patch SLA Policy:** Design a formal enterprise vulnerability SLA policy covering `P0` through `P3` tiers based on KEV, EPSS, VEX reachability, and network exposure—including explicit compensating-control escape hatches requiring time-bound expiration and owner approval.
2. **Purple-Team Sprint Plan:** Plan a 1-day collaborative purple-team exercise validating Chapter 13 (`PassRole` IAM escalation) and Chapter 22 (`SSRF -> IMDSv2`) defenses, listing exact atomic emulation tests, expected telemetry, and success criteria.
3. **VDP & `security.txt` Drafting:** Draft a complete RFC 9116 `security.txt` and Legal Safe Harbor clause protecting good-faith researchers while barring destructive DoS and customer data exfiltration.

#### PhD Open Research Problems

1. **Empirical Calibration of EPSS Models Under Zero-Day & AI Weaponization:** As automated exploit synthesis accelerates time-to-weaponization from weeks down to hours after CVE disclosure, how can real-time commit-diff analysis, dark-web/honeypot telemetry, and LLM exploitability signals calibrate dynamic exploitation priors accurately?
2. **Game-Theoretic Bug Bounty & Vulnerability Market Design:** How can bug bounty platforms structure tiered rewards, duplicate-report splitting, and cryptographic proof-of-exploit escrow to deter hoarding in gray markets while suppressing low-effort AI-generated slop submissions?

---

## Key Takeaways

- **Stop triaging solely by raw CVSS:** Fuse **CISA KEV**, **EPSS**, **VEX reachability**, and exposure to slash >80% of alert noise and fix actively exploited flaws within 48 hours.
- **Close the offense–defense loop:** Pair pentests and BAS with collaborative **Purple Teaming** that turns discovered attack chains directly into CI-tested Detection-as-Code rules.
- **Welcome external researchers cleanly:** Publish RFC 9116 `security.txt` with explicit Legal Safe Harbor, coordinate 90-day embargoes fairly, and run mandatory variant hunts + paved-road upgrades after every confirmed report.
