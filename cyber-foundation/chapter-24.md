# Chapter 24: Secure SDLC, Misconfiguration & Application Security Testing

> **Part:** Part V — Application, Web & API Security
> **Thesis:** Fixing individual vulnerabilities after release is a losing treadmill; high-leverage AppSec combines secure-by-design paved roads (A06:2025), automated configuration hardening (A02:2025), and low-noise, threat-driven code review.
> **Target Depth:** Graduate Textbook + Senior Security Engineering Reference (~4,200 words)
> **Prerequisites:** Chapter 2 (Threat Modeling), Chapters 20–23 (Web, Injection, SSRF, BOLA) | **Sets Up:** Chapters 25–26 (Supply Chain/CI-CD), Chapter 32 (Vuln Management)

---

Most organizations face an asymmetric staffing reality: **one security engineer for every 50 to 150 software developers**. If that security team tries to scale by manually reviewing every pull request or dumping thousands of noisy default static-scanner warnings into developer Jira queues, two predictable failures happen—engineers ignore the security alerts ("alert fatigue"), and the exact same SQLi, SSRF, and misconfiguration bugs reappear every sprint.

High-leverage Application Security (**AppSec**) flips that dynamic by engineering **Secure Paved Roads** (making the secure library/wrapper easier to import than unsafe raw primitives), eliminating **Security Misconfiguration (`OWASP A02:2025`)** automatically via configuration-as-code, tuning **SAST/DAST/IAST/SCA** for high signal-to-noise, and teaching a disciplined **source-to-sink manual review methodology** grounded in the complete **OWASP Top 10:2025** taxonomy.

---

## 24.1 Secure SDLC & Paved Roads

### 24.1.1 Insecure Design (OWASP A06:2025) & Security Requirements Engineering

**What.** **OWASP A06:2025 (Insecure Design)** separates *architectural flaws* (designing a multi-tenant app without tenant isolation, or building password recovery around security questions such as `"Mother's maiden name"` that are publicly searchable) from *implementation bugs* (forgetting a parameter bind in one route). Clean coding and static analysis cannot patch an insecure design.

**Why (Formal & Adversarial Lens).** Fixing an insecure design after launch requires invasive database migrations, breaking API changes, and emergency customer migrations—often costing $10\times$ to $50\times$ more engineering effort than addressing the flaw during RFC review. Embedding lightweight **design-review triggers** before coding begins—asking *"does this change add a new auth boundary, public endpoint, outbound URL fetcher, LLM tool, or PII store?"* (Chapter 2)—catches structural flaws when updating an architecture diagram takes ten minutes.

**How.** Integrate three lightweight SDLC gates without slowing routine feature velocity:
1. **Abuse-Case Acceptance Criteria:** Alongside functional user stories, write 1–2 falsifiable security invariants (*"Caller from Tenant A receives 404 on Tenant B invoice IDs; concurrent coupon calls succeed at most once"*).
2. **Triggered Threat Modeling:** Require a brief threat-model update (Chapter 2) *only* on RFCs or PRs touching auth, IAM, crypto, parsers, external webhooks, or AI agents—never on routine UI styling changes.
3. **Pre-Commit & PR Guardrails:** Fast (<30s) deterministic checks embedded directly inside developer workflows.

**Edge Cases & Failure Modes.** Heavyweight mandatory "Security Review Boards" that gate *every* release regardless of risk create multi-week queues, incentivizing product teams to disguise architectural changes as small unreviewed "bug fixes" or deploy shadow services outside corporate CI. Keep mandatory design triggers tightly scoped to genuine trust-boundary changes and respond within a strict 24–48 hour SLA.

```mermaid
flowchart LR
    D["1. Design & RFC<br/>Threat Model Trigger (A06)<br/>Abuse Cases"] --> C["2. Local Coding<br/>Paved-Road SDKs<br/>Gitleaks Pre-Commit"]
    C --> PR["3. Pull Request Gate (<2 min)<br/>Custom Semgrep Guardrails<br/>IaC Plan & AuthZ Matrix Tests"]
    PR --> B["4. Hermetic Build (Ch. 25–26)<br/>SCA + SBOM + VEX<br/>Cosign / SLSA Provenance"]
    B --> R["5. Staging & Runtime<br/>Baseline Config Smoke Tests (A02)<br/>IAST / DAST + Telemetry (Ch. 30)"]
```

---

### 24.1.2 Paved-Road Frameworks, Guardrails & Secure Wrappers

**What.** A **Paved Road** is an organizationally supported library, template, or framework wrapper that satisfies security requirements **automatically by construction**—requiring developers to go *out of their way* to make a mistake.

**Why (Formal & Adversarial Lens).** Telling 500 developers *"remember to validate every URL against IPv4-mapped IPv6 DNS rebinding, disable redirects, and enforce timeouts"* guarantees someone will omit a check under deadline pressure. Shipping one internal `safe_http.fetch(url)` client that enforces pinned-IP validation, TLS 1.3, and strict timeouts out of the box—paired with a CI Semgrep rule flagging raw `requests.get(user_url)`—eliminates SSRF across the entire engineering organization once.

**How.** Build and mandate four core paved-road wrappers in every enterprise stack:
- **AuthZ & DB Wrapper:** Scoped ORM/repository helper injecting `tenant_id` / Postgres RLS automatically.
- **Safe Egress HTTP Client:** Pinned-IP SSRF-safe fetcher (`Chapter 22`) for webhooks and external APIs.
- **Blessed Crypto / Session Package:** Misuse-resistant AEAD (`Tink` / `libsodium`, Chapter 5) and `__Host-` cookie / OIDC PKCE+PAR middleware (Chapters 10–11).
- **Hardened Service Template:** Pre-configured FastAPI/Spring/Go starter with `Strict CSP`, `CORS` exact allowlist, structured OCSF logging with automated secret redaction, and `/healthz` separation.

**Edge Cases & Failure Modes.** A paved road fails if it is **harder to use, slower, or less documented** than the unsafe raw library: engineers will actively route around it using `# nosemgrep` suppressions. Treat internal security SDKs as first-class developer products with clear documentation, ergonomic typing, versioned changelogs, and tracked adoption metrics (`% of repos on paved-road egress client`).

---

### 24.1.3 OWASP ASVS & SAMM Maturity Engineering

**What.** Two complementary OWASP standards anchor AppSec programs:
- **OWASP Application Security Verification Standard (ASVS):** A concrete, testable checklist of security requirements organized into **Level 1** (opportunistic threats—baseline for all apps), **Level 2** (sensitive B2B/PII/financial data—recommended engineering target), and **Level 3** (critical infrastructure, healthcare, high-value defense).
- **OWASP SAMM (Software Assurance Maturity Model):** Measures organizational AppSec process maturity across Governance, Design, Implementation, Verification, and Operations without turning into heavy compliance theater.

**Why (Formal & Adversarial Lens).** Without an objective baseline like ASVS, AppSec requirements vary arbitrarily depending on which security engineer reviewed a project. ASVS translates vague policy mandates ("use strong authentication and session management") into falsifiable engineering assertions (`V2.4.1` Argon2id hashing, `V3.4.1` `Secure`/`HttpOnly`/`SameSite` cookies, `V4.1.3` default-deny access control) that can be mapped 1-to-1 to unit tests and CI assertions.

**How.** Select a focused **ASVS Level 2 core subset** aligned to your tech stack, codify each requirement into either a paved-road library guarantee, a Semgrep rule, or an automated staging smoke test, and use **OWASP SAMM** semiannually to identify the single weakest bottleneck (e.g., strong SAST but missing threat modeling or vulnerability triage) rather than chasing a uniform 3/3 maturity score across low-risk practices.

**Edge Cases & Failure Modes.** Treating ASVS as an annual spreadsheet attestation filled out manually by engineering managers degrades quickly into stale compliance artifacts detached from actual code. Every ASVS control claimed as "implemented" should link directly to an executable CI check, Terraform module, or test case that re-verifies it on every commit.

---

## 24.2 Security Misconfiguration & Hardening (OWASP A02:2025)

### 24.2.1 Default Credentials, Verbose Errors, Debug Endpoints & Open Storage

**What.** Rising to **#2 in OWASP Top 10:2025 (`A02:2025`)**, **Security Misconfiguration** remains the single most frequently observed finding across production cloud and web applications: leaving `DEBUG=True` in Django/Flask (exposing interactive Werkzeug debuggers or full environment-variable stack traces), exposing Spring Boot `/actuator/env` or `/heapdump` unauthenticated, leaving Swagger/GraphiQL/Prometheus `/metrics` public, shipping default admin credentials, or misconfiguring cloud object-storage ACLs.

**Why (Formal & Adversarial Lens).** Framework defaults optimize for rapid local developer ergonomics (`DEBUG=True`, permissive `ALLOWED_HOSTS=["*"]`, verbose SQL tracebacks, open CORS)—creating severe exposure the moment a container deploys to production without explicit environment hardening. Because misconfigurations live in environment variables, Helm charts, and cloud IAM JSON rather than application source code, source-only SAST tools often miss them completely.

**How.** Enforce **fail-closed production startup checks**: refuse to boot if `ENV == "production"` while `DEBUG=True`, wildcard CORS is enabled, or signing keys match dev placeholders; disable directory listings and isolate `/actuator`, `/swagger`, and `/metrics` strictly onto an internal admin port unreachable from the public ingress controller; return generic opaque `error_id` correlation tokens externally while logging full diagnostic traces strictly internally (Chapter 30); and run automated **Pre-Release Smoke Tests** verifying security headers, cookie flags, TLS ciphers, and closed debug routes on every staging deploy.

**Edge Cases & Failure Modes.** Watch for **Staging-to-Production Config Bleed** (where an `ENV=staging` override accidentally lands in a production Helm overlay, re-enabling `/docs` and verbose errors) and **Unprotected Build Artifacts** (`/.git/config`, `.env.bak`, JavaScript `.map` source maps deployed to public CDN buckets) that expose proprietary code and hardcoded credentials without exploiting the running app.

---

### 24.2.2 Configuration-as-Code, Drift Detection & Immutable Environments

**What.** **Configuration-as-Code (CaC)** stores every reverse-proxy rule (`Nginx`/`Envoy`), cloud IAM policy (`Terraform`/`OpenTofu`), Kubernetes manifest (`Helm`/`Kustomize`), and feature-flag baseline inside version-controlled Git repositories deployed strictly through automated CI/CD pipelines onto **immutable** containers or machine images—eliminating manual SSH edits and ad-hoc cloud-console clicks.

**Why (Formal & Adversarial Lens).** Manual emergency hotfixes applied directly via AWS Console or `kubectl edit` during an outage routinely leave behind temporary `"0.0.0.0/0"` security-group rules, disabled WAF checks, or elevated IAM policies that persist indefinitely as undocumented **configuration drift**. Worse, mutable long-lived servers accumulate unpatched packages and attacker persistence implants that vanish automatically when workloads redeploy from immutable images.

**How.** Enforce GitOps reconciliation (`ArgoCD` / `Flux`) with self-healing drift correction on Kubernetes clusters, run scheduled `terraform plan` + **CSPM/OPA (`Conftest`/`Checkov`)** drift checks flagging any out-of-band cloud console mutation within minutes, lock production consoles to **read-only by default** (requiring audited break-glass JIT elevation for emergencies, Chapter 13.3.3), and bake hardened OS/container images from scratch on every release.

**Edge Cases & Failure Modes.** Beware of **Secrets Committed into Configuration-as-Code**: storing plaintext database passwords or TLS private keys inside GitOps YAML files turns every Git clone into a credential leak. Keep non-secret config in Git and reference runtime secrets exclusively via external secret stores (`External Secrets Operator`, Vault, or KMS-encrypted `SOPS` envelopes, Chapter 13.3.2).

---

### 24.2.3 Secrets, Headers, TLS & Dependency-Config Hygiene

**What.** **Configuration Hygiene** operationalizes the security baselines from Parts II–V (TLS 1.3, HTTP security headers, hardened cookie attributes, closed debug routes, clean lockfile dependency pins, and secret-free environments) as executable assertions that run automatically against every candidate release before production promotion.

**Why (Formal & Adversarial Lens).** Individual infrastructure changes—upgrading a base Nginx image, refactoring a FastAPI middleware order, or switching cloud load balancers—silently drop `HSTS`, `nosniff`, or `HttpOnly` flags without breaking a single functional unit test. Encoding security posture directly as automated HTTP/TLS integration tests catches regressions immediately in CI rather than months later in a penetration test.

**How.** Ship an automated pre-release security smoke test (`pytest` or `curl` harness in CI against ephemeral staging containers) asserting six baseline invariants before promoting any build: (1) TLS $\ge$ 1.2/1.3 only with AEAD cipher suites; (2) `HSTS`, `X-Content-Type-Options: nosniff`, and `CSP frame-ancestors` present on both `200` and `4xx`/`5xx` responses; (3) session cookies carry `__Host-`, `HttpOnly`, `Secure`, and `SameSite`; (4) `/debug`, `/metrics`, `/actuator/heapdump`, `/docs`, and `/.git/config` return `404` or `403`; (5) triggered `500` error responses contain zero stack-trace strings (`Traceback`, `SQLException`, internal IPs); and (6) `CORS` rejects `Origin: https://evil.example`.

**Edge Cases & Failure Modes.** Watch for **Middleware Ordering Bugs** where an exception handler short-circuits *before* security-header middleware executes—leaving error pages stripped of `CSP` and `X-Content-Type-Options: nosniff`—and verify staging smoke tests run against the *exact* production reverse proxy/CDN layer rather than bypassing Envoy/Nginx straight to localhost.

---

## 24.3 Application Security Testing & Threat-Driven Code Review

### 24.3.1 SAST, DAST, IAST & SCA: Capabilities, Noise & Tuning

**What.** Four automated AppSec testing families cover complementary visibility seams:

| Tooling Class | Operates On | Core Strengths | Primary Blind Spots & Noise Traps |
|---|---|---|---|
| **SAST** (`Semgrep`, `CodeQL`) | Source code / AST / Dataflow | Fast PR feedback; enforces custom paved-road bans & taint rules | High false-positive rate on out-of-box rules; misses runtime config & business logic |
| **DAST** (`ZAP`, `Nuclei`) | Running HTTP app (black-box) | Catches live misconfigurations (`A02`), missing headers, exposed endpoints | Cannot reach deep authenticated multi-step workflows or infer BOLA/races cleanly |
| **IAST** | Instrumented runtime + integration tests | Traces live taint flows with near-zero false positives | Requires strong integration test coverage & language runtime agents |
| **SCA** (`Trivy`, `Grype`, `OSV-Scanner`) | Lockfiles / SBOMs / Containers | Flags known CVEs in third-party OSS dependencies immediately | Massive noise from unreachable library functions (requires VEX reachability, Ch. 25) |

**Why (Formal & Adversarial Lens).** Default vendor SAST rulesets routinely emit 70–85% false positives or low-impact informational warnings—prompting engineering teams to mute the scanner or blindly stamp override comments. **High-signal AppSec** tunes rules ruthlessly: disable noisy speculative rules on blocking PR gates (demoting them to asynchronous security-team audit feeds), author **custom Semgrep/CodeQL rules tailored directly to internal frameworks and paved roads** (`"must use safe_http.fetch, not requests.get"`), and track precision/false-positive override rates continuously so PR gates stay fast, accurate, and trusted.

**How.** Sequence testing tools by latency and signal along the pipeline: (1) **PR Gate (< 2 min):** `Gitleaks` secret scan + custom high-precision `Semgrep` paved-road rules + diff-scoped `OSV-Scanner`/`Trivy` for newly introduced critical reachable CVEs; (2) **Nightly / Mainline Build:** Deep interprocedural `CodeQL` taint analysis + full SBOM/VEX generation (Chapter 25) + fuzzing harnesses (`ClusterFuzzLite`, Chapter 15); (3) **Staging / Pre-Release:** Targeted authenticated `Nuclei`/`ZAP` DAST templates + IAST instrumentation during end-to-end integration tests.

**Edge Cases & Failure Modes.** Blocking PRs on **pre-existing legacy scanner findings** unrelated to the developer's diff destroys team morale and stalls incident hotfixes; configure PR scanners strictly in **diff-aware mode** (blocking only newly introduced violations in changed lines) while burning down legacy backlog separately via automated codemods and scheduled remediation sprints.

---

### 24.3.2 Source-to-Sink Security Code Review Methodology

**What.** When performing manual security code review on high-risk PRs or audits, reading files alphabetically from `a.py` to `z.py` wastes hours on harmless helpers. Instead, follow a disciplined **threat-driven source-to-sink walkthrough**:
1. **Map Attack Surface & Entry Points:** List every HTTP route, GraphQL resolver, gRPC handler, queue consumer, and webhook (`routes.py`, `openapi.yaml`).
2. **Verify AuthN & AuthZ Middleware First:** Trace how `AuthContext` is built (`alg` pinning, `iss`/`aud`), confirm default-deny on every route, and check object-level tenant scoping + DTO mass-assignment guards (`Ch. 10–12, 23`).
3. **Trace Untrusted Data Into Dangerous Sinks:** Audit every SQL query, subprocess call, template render, HTML sink, XML/YAML/pickle parser, file-path join (`os.path.join` traversal where a leading `/` discards the base path), and outbound URL fetch (`Ch. 21–22`).
4. **Inspect Crypto, Secrets & Randomness:** Verify AEAD modes, nonce uniqueness, `hmac.compare_digest`, CSPRNG (`secrets`), and zero hardcoded secrets (`Ch. 5–6, 9`).
5. **Audit Concurrency & Exceptional Paths:** Check `try/except` blocks for fail-open returns, non-atomic balance/quota updates, and partial rollback leaks (`Ch. 1, 23`).

**Why (Formal & Adversarial Lens).** Human reviewers excel precisely where automated AST tools fail: understanding multi-file domain invariants, tenant-ownership boundaries, cross-service trust assumptions, and subtle business-logic sequences. A structured source-to-sink checklist prevents confirmation bias ("this code looks clean and well-typed") from obscuring an unauthenticated route or missing tenant predicate.

**How.** Time-box focused manual audits by pairing automated pre-triage (generating a route-to-handler map and grepping for escape hatches like `raw`, `unsafe`, `bypass`, `admin`, `TODO`) with a **variant-hunting step**: whenever you uncover one BOLA, path-traversal, or deserialization bug during review, immediately search the entire repository for the same anti-pattern and encode a permanent custom Semgrep rule so the bug class cannot recur.

**Edge Cases & Failure Modes.** Watch for **Hidden Entry Points** missed in HTTP-only route audits: background cron workers, webhook consumers, Kafka/SQS listeners, GraphQL mutations, CLI admin scripts, and database triggers frequently process attacker-influenced data (such as uploaded filenames or customer webhook payloads) without passing through web middleware.

---

### 24.3.3 OWASP Top 10:2025 & CWE Root-Cause Taxonomy

**What.** Synthesizing Part V, the table below maps all ten **OWASP Top 10:2025** categories directly to their primary CWEs and book chapters for end-to-end engineering reference:

| OWASP 2025 Category | Core Defect Focus & 2025 Shift | Representative CWEs | Primary Chapters |
|---|---|---|---|
| **A01:2025 Broken Access Control** | IDOR/BOLA, BFLA, CORS bypasses, **plus SSRF (merged in 2025)** | `CWE-639`, `CWE-284`, `CWE-918` | Ch. 12, 20, 22, 23 |
| **A02:2025 Security Misconfiguration** | Default creds, `DEBUG=True`, open cloud buckets/headers (rose to #2) | `CWE-16`, `CWE-215`, `CWE-1004` | Ch. 18, 20, 24 |
| **A03:2025 Software Supply Chain Failures** | Compromised OSS deps, CI/CD PPE, unsigned builds (new #3) | `CWE-1357`, `CWE-494`, `CWE-829` | Ch. 25, 26 |
| **A04:2025 Cryptographic Failures** | Weak/unauthenticated modes, reused nonces, cleartext transit, weak hashes | `CWE-327`, `CWE-326`, `CWE-330` | Ch. 5, 6, 7, 9 |
| **A05:2025 Injection** | SQLi, CMDi, SSTI, NoSQLi, XSS / mXSS across untrusted grammars | `CWE-89`, `CWE-78`, `CWE-79` | Ch. 21 |
| **A06:2025 Insecure Design** | Missing threat models, flawed recovery, lack of tenant/rate invariants | `CWE-209`, `CWE-602`, `CWE-840` | Ch. 1, 2, 24 |
| **A07:2025 Authentication Failures** | Credential stuffing, phishable MFA, session fixation, weak JWT checks | `CWE-287`, `CWE-384`, `CWE-798` | Ch. 9, 10, 11 |
| **A08:2025 Software & Data Integrity Failures** | Insecure deserialization, unsigned webhooks/updates, missing SRI | `CWE-502`, `CWE-345`, `CWE-829` | Ch. 22, 25 |
| **A09:2025 Logging & Alerting Failures** | Missing audit events, log injection, PII/secret leakage into SIEM | `CWE-778`, `CWE-117`, `CWE-532` | Ch. 29, 30 |
| **A10:2025 Mishandling Exceptional Conditions** | **New for 2025:** Fail-open catches, partial rollbacks, uncaught timeouts | `CWE-755`, `CWE-636`, `CWE-460` | Ch. 1, 23, 24 |

**Why (Formal & Adversarial Lens).** While the OWASP Top 10 groups risks for executive awareness and trend tracking (notably elevating Software Supply Chain to `A03:2025`, merging SSRF into `A01:2025`, and adding Exceptional Conditions as `A10:2025`), **MITRE CWE (Common Weakness Enumeration)** provides the fine-grained engineering root-cause identifiers (`CWE-89`, `CWE-639`, `CWE-918`, `CWE-755`) needed to classify bugs, drive automated SARIF telemetry, and measure which specific vulnerability classes are declining over time.

**How.** Tag every internal security finding, bug-bounty report, and Semgrep rule with its exact **CWE ID** (mapped upward to OWASP 2025 categories for quarterly leadership reporting), and use recurring CWE Pareto clusters ("60% of our P1 bugs last quarter were `CWE-639` BOLA and `CWE-918` SSRF") to prioritize which paved-road wrapper to engineer next.

**Edge Cases & Failure Modes.** Never treat the OWASP Top 10 as a complete security specification: it intentionally omits or compresses critical engineering domains—such as kernel/memory safety (Part IV), post-quantum crypto migration (Chapter 8), and agentic AI tool-use attacks (`OWASP Agentic Top 10 ASI01–ASI10`, Chapter 28)—which require dedicated engineering standards like ASVS Level 2/3 and threat modeling.

---

## 24.4 Case Study, Lab & Research Frontier

### 24.4.1 Case Study: Scaling Paved Roads & Zero-Noise Guardrails at Enterprise Scale

Engineering security teams at Netflix, Google, and Slack documented a consistent transformation: when their AppSec groups stopped operating primarily as manual pre-launch gatekeepers and invested instead in **paved-road frameworks paired with custom zero-noise Semgrep guardrails**, recurring vulnerability classes collapsed across hundreds of repositories. Replacing scattered raw `requests.get()` calls with a single blessed `egress_client` and enforcing a PR check blocking raw `requests` imports eliminated SSRF regressions without adding manual review latency; similarly, rolling out React/Trusted Types alongside parameterized SQL builders cut XSS and SQLi findings by over 80%, freeing AppSec engineers to focus on high-leverage threat modeling, authorization architecture, and AI/agentic safety (Part VII).

---

### 24.4.2 Engineering Lab: Building a High-Signal PR Security Gate (Semgrep + ASVS Checks)

**Objective.** Inside `labs/ch24-appsec-pr-gate/`, author custom **Semgrep guardrail rules (`guardrails.yaml`)** enforcing paved-road adoption (blocking raw `requests.get`, `yaml.load`, `DEBUG=True`, and un-pinned `verify=False`) alongside an automated **OWASP A02/ASVS Pre-Release Security Smoke Test (`test_ch24_smoke.py`)** against a FastAPI app ensuring debug routes are closed, headers/cookies are hardened, and error payloads leak zero stack traces.

**Setup.** Save `guardrails.yaml` and `test_ch24_smoke.py` (Python 3.12, `fastapi==0.115.6`, `pytest==8.3.4`, `semgrep==1.102.0`):

```yaml
# guardrails.yaml — Custom zero-noise paved-road Semgrep guardrails
rules:
  - id: paved-road-no-raw-requests
    languages: [python]
    severity: ERROR
    message: "Bypassed paved-road SSRF client: use safe_egress.fetch() instead of raw requests.$METHOD()."
    patterns:
      - pattern: requests.$METHOD(...)
      - metavariable-regex:
          metavariable: $METHOD
          regex: ^(get|post|put|delete|request)$

  - id: a02-no-tls-verify-false
    languages: [python]
    severity: ERROR
    message: "OWASP A04/A02: Disabling TLS certificate verification (verify=False) is forbidden."
    pattern: $FUNC(..., verify=False, ...)

  - id: a08-no-unsafe-yaml-load
    languages: [python]
    severity: ERROR
    message: "OWASP A08: Use yaml.safe_load() instead of unsafe yaml.load()."
    patterns:
      - pattern: yaml.load(...)
      - pattern-not: yaml.load(..., Loader=yaml.SafeLoader)
```

Now write `ch24_app_and_smoke.py` containing a FastAPI production-hardened app + automated ASVS/A02 smoke test suite:

```python
# test_ch24_smoke.py
from fastapi import FastAPI, Response
from fastapi.responses import JSONResponse
from fastapi.testclient import TestClient

def create_prod_app(env: str = "production", debug: bool = False) -> FastAPI:
    # A02 Fail-Closed Startup Check: refuse DEBUG=True in production!
    if env == "production" and debug:
        raise RuntimeError("Refusing to start production app with debug=True")
    app = FastAPI(docs_url=None if env == "production" else "/docs", redoc_url=None)

    @app.middleware("http")
    async def baseline_security_headers(request, call_next):
        resp: Response = await call_next(request)
        resp.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
        resp.headers["X-Content-Type-Options"] = "nosniff"
        resp.headers["Content-Security-Policy"] = "default-src 'self'; frame-ancestors 'none'"
        return resp

    @app.exception_handler(Exception)
    async def safe_error_handler(request, exc):
        # A10 / A02: Never return raw Python tracebacks or exception strings externally!
        return JSONResponse(status_code=500, content={"error": "internal_error", "ref": "err_opaque"})

    @app.get("/healthz")
    async def health():
        return {"status": "ok"}

    @app.get("/boom")
    async def boom():
        raise ValueError("SECRET_DB_DSN=postgres://user:pass@10.0.0.5/prod")

    return app

def test_asvs_a02_misconfiguration_smoke_gate():
    import pytest
    with pytest.raises(RuntimeError, match="debug=True"):
        create_prod_app(env="production", debug=True)

    client = TestClient(create_prod_app(env="production"), raise_server_exceptions=False)
    # 1. Swagger / docs disabled in prod
    assert client.get("/docs").status_code == 404
    # 2. Baseline headers enforced
    h = client.get("/healthz").headers
    assert h.get("x-content-type-options") == "nosniff"
    assert "frame-ancestors 'none'" in h.get("content-security-policy", "")
    # 3. Exception leaks zero DSN secrets or stack traces
    err = client.get("/boom")
    assert err.status_code == 500
    assert "SECRET_DB_DSN" not in err.text and "Traceback" not in err.text
```

**Verification.** Run `.venv/bin/pytest -q test_ch24_smoke.py` and validate `guardrails.yaml` against sample snippets with `semgrep --config guardrails.yaml --test`.

---

### 24.4.3 MS Exercises & PhD Open Problems

#### MS Applied & Analytical Exercises

1. **ASVS Level 2 Verification Plan:** Select 12 ASVS Level 2 controls spanning Authentication (`V2`), Session Management (`V3`), Access Control (`V4`), Validation/Sanitization (`V5`), and Error Handling (`V7`) for a B2B payments API, and specify whether each is verified via unit test, Semgrep rule, DAST smoke check, or manual design review.
2. **SAST False-Positive Triage:** Audit a sample repo with out-of-the-box default SAST settings vs. custom paved-road rules. Classify 10 alerts into true positives vs. false positives and write one custom Semgrep rule reducing false positives on a framework-specific safe wrapper.
3. **Fail-Closed Startup Guardrails:** Extend `create_prod_app()` to assert at boot that `JWT_SIGNING_ALG == "EdDSA"`, `ALLOWED_ORIGINS` contains no wildcards (`*`), and `SESSION_SECRET` entropy is $\ge 256$ bits.

#### PhD Open Research Problems

1. **Empirical ROI of Paved-Road Frameworks vs. Static Scanners:** While industry anecdotes strongly favor paved roads over reactive SAST alerts, rigorous multi-year empirical studies measuring vulnerability injection rates, developer friction, and mean-time-to-remediate across matched teams remain scarce. How can software engineering telemetry isolate the causal security gain of paved-road SDKs?
2. **Rigorous Evaluation of LLM-Assisted Security Code Review:** LLMs show promise spotting business-logic BOLA and design flaws missed by AST scanners, yet suffer hallucinations, context truncation across files, and prompt-injection exposure when auditing untrusted repos. What deterministic verification harnesses and taint-guided retrieval architectures maximize recall while keeping review noise below 5%?

---

## Key Takeaways

- **Scale AppSec through Paved Roads, not manual bottlenecks:** Ship safe-by-construction wrappers (`safe_egress`, scoped repositories, Tink/libsodium, strict DTOs) and block unsafe raw primitives via custom CI Semgrep rules.
- **Eliminate Security Misconfiguration (`A02:2025`) automatically:** Refuse insecure production startup states (`DEBUG=True`), disable prod docs/actuators, hide tracebacks, and gate deploys on automated ASVS smoke tests.
- **Tune scanners for high signal:** Replace noisy default SAST rulesets with targeted organization-specific guardrails and track false-positive rates rigorously.
- **Review code source-to-sink:** Map entry points -> AuthN/AuthZ -> untrusted sinks -> crypto/randomness -> concurrency and exception paths (`A10:2025`).
