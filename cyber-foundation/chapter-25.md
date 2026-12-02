# Chapter 25: Software Supply Chain Attacks & Provenance Defenses

> **Part:** Part VI — Software Supply Chain & DevSecOps
> **Thesis:** Modern software is 80%+ third-party code assembled by automated pipelines; defending it (OWASP A03:2025) requires cryptographic build provenance (SLSA/Sigstore), machine-readable inventory (SBOM), and reachability-driven triage (VEX).
> **Target Depth:** Graduate Textbook + Senior Security Engineering Reference (~4,600 words)
> **Prerequisites:** Chapter 6 (PKI/Signatures/Transparency Logs), Chapter 24 (AppSec/SCA) | **Sets Up:** Chapter 26 (CI/CD Security), Chapter 33 (EU CRA Compliance)

---

No engineering organization writes all its own TLS parsers, JSON decoders, container base layers, or build toolchains from scratch. A typical production microservice pulls hundreds of direct and transitive open-source dependencies across `npm`, `PyPI`, `Cargo`, or `Maven`, compiles them on automated build runners, and wraps them atop Linux base images—meaning the effective Trusted Computing Base (Chapter 1) of a 500-line Python API spans thousands of external maintainers and build tools. Recognizing that shift, **OWASP Top 10:2025 elevated Software Supply Chain Failures to `A03:2025`**.

Traditional CVE scanners inspect only *known* disclosed vulnerabilities in declared packages; they are blind to **malicious package uploads**, **social-engineered maintainer compromises (`xz Utils`)**, and **tampered build servers (`SolarWinds`)**. Defending modern software delivery requires provenance that proves cryptographically *which* reviewed source commit built an artifact (**SLSA + Sigstore**), machine-readable inventories (**CycloneDX/SPDX SBOMs**), and **VEX reachability** to filter out 80%+ of non-exploitable transitive noise.

---

## 25.1 Supply Chain Threat Taxonomy

### 25.1.1 Dependency Confusion, Typosquatting & Malicious Package Releases

**What.** Public package ecosystems (`PyPI`, `npm`, `RubyGems`, `NuGet`) allow anyone to register new package names—creating three immediate ingestion attacks:
1. **Typosquatting & Slopsquatting:** Registering names visually close to popular libraries (`reqeusts`, `colourama`, `crossenv`)—or registering plausible non-existent package names repeatedly hallucinated by LLM coding assistants (**"slopsquatting"**).
2. **Dependency Confusion (Alex Birsan, 2021):** When an enterprise uses an internal private package name (`@corp/auth-utils` or `corp-internal-metrics`) and configures `pip`/`npm` with both an internal registry and public PyPI/npm without strict namespace scoping, package managers historically installed whichever registry advertised the **highest version number**—letting an attacker publish `corp-internal-metrics==99.0.0` on public PyPI and achieve immediate RCE inside internal CI runners.
3. **Install-Time Script Execution:** `npm` `postinstall` hooks and `PyPI` source distributions (`sdist` `setup.py`) execute arbitrary code *during `npm install` or `pip install`*—before a single line of application code or unit test ever runs.

**Why (Formal & Adversarial Lens).** Package managers were designed for frictionless open-source velocity, treating any registry mirror as an equally authoritative namespace and trusting install hooks with the developer's full shell and cloud credentials (`~/.aws`, `~/.ssh`, `GITHUB_TOKEN`). Consequently, a single unpinned transitive dependency or typo in a `requirements.txt` grants an external attacker immediate execution inside developer workstations and CI build hosts.

**How.** Prevent package-ingestion attacks structurally: reserve internal package prefixes on public registries (e.g., `@acme/*` npm orgs) and configure internal artifact proxies (`Artifactory`, `Cloud Artifact Registry`, `Sonatype Nexus`) with explicit **upstream namespace routing** so private prefixes never fall through to public registries; disable arbitrary install scripts (`npm config set ignore-scripts true`, `uv`/`pip --only-binary=:all:` where feasible); and pin exact cryptographic hashes for every direct and transitive package in lockfiles (`pip-compile --generate-hashes`, `uv.lock`, `package-lock.json` via `npm ci`, `Cargo.lock`).

**Edge Cases & Failure Modes.** Watch for **PyPI `--extra-index-url` Misconfiguration**: passing `--extra-index-url https://internal.corp/simple` alongside default PyPI still checks public PyPI for higher versions; always use a single private proxy via `--index-url` that enforces strict internal-vs.-upstream precedence. Similarly, **Git-URL dependencies** (`git+https://github.com/user/pkg@main`) bypass lockfile hash verification unless pinned to an immutable 40-character commit SHA.

---

### 25.1.2 Source, Maintainer & Build-System Compromise (SolarWinds, xz Utils, Codecov)

**What.** Even when dependency names and hashes match, adversaries target three deeper upstream layers across the software factory:

```mermaid
flowchart LR
    S["1. Source & Maintainer<br/>(Account Takeover, PR Injection, xz Utils)"] -->|"git push"| D["2. Dependencies<br/>(Typosquat, Dep Confusion, Malicious Bump)"]
    D -->|"pip / npm / cargo"| B["3. Build System<br/>(SolarWinds SUNBURST, Codecov, Poisoned CI)"]
    B -->|"Push Image/Pkg"| R["4. Registry / Distribution<br/>(Tag Overwrite, Mirror Poisoning)"]
    R -->|"Pull & Run"| P["5. Production Deploy<br/>(Admission Verify SLSA + Cosign)"]
```

- **Maintainer Account Compromise & Social Engineering:** Hijacking an overworked open-source maintainer's npm/PyPI account lacking FIDO2 2FA (or pressuring them to hand commit access to a sockpuppet co-maintainer, as in **`xz Utils`**).
- **Build-Server Subversion:** Compromising the CI/CD runner or build host itself (`SolarWinds`, `Codecov` Bash uploader) so clean audited source code in Git compiles into backdoored binary artifacts—echoing **Ken Thompson's classic 1984 *"Reflections on Trusting Trust"* lecture**, where a compromised compiler injects a backdoor into newly compiled binaries (and into future compilers) without leaving a single trace in source code.

**Why (Formal & Adversarial Lens).** Code review and SAST inspect only the *source repository* at merge time; they cannot observe malicious transformations injected after review—whether via a tampered release tarball (diverging from Git), a compromised CI runner swapping object files in memory, or a hijacked registry mirror serving altered binaries. Closing those blind spots requires end-to-end cryptographic provenance binding source commits to build outputs.

**How.** Enforce hardware FIDO2/WebAuthn 2FA and **Trusted Publishers (OIDC publishing)** on PyPI/npm/RubyGems (eliminating long-lived upload tokens entirely), require signed commits and branch protection on source repositories, build artifacts strictly inside ephemeral hosted CI runners (Chapter 26), and verify published release digests against deterministic rebuilds before consuming critical upstream infrastructure libraries.

**Edge Cases & Failure Modes.** Even **Open-Source Maintainer Succession** creates a stealth vector: an attacker need not break a single password if they spend years making legitimate helpful contributions to an underfunded, single-maintainer critical library (`xz`, `event-stream`) until handed publish rights. High-impact ecosystems require **multi-maintainer quorum publishing** and automated anomaly detection on release diffs (flagging sudden obfuscated binary test files or modified `m4`/build scripts).

---

### 25.1.3 OWASP A03:2025 Software Supply Chain Failures

**What.** OWASP expanded `A06:2021 (Vulnerable and Outdated Components)` into **`A03:2025 (Software Supply Chain Failures)`**, elevating it to #3 in the 2025 taxonomy to encompass compromised open-source packages, poisoned CI/CD pipelines, tampered container base images, malicious IDE extensions (`VS Code` marketplace), unsigned firmware/updates, and missing provenance/SBOM visibility.

**Why (Formal & Adversarial Lens).** Treating supply-chain risk strictly as "run Dependabot for known CVEs" misses zero-day malicious releases (which carry no CVE at publish time) and build-pipeline compromises (where the declared dependency versions are 100% up to date). `A03:2025` forces teams to treat third-party code ingestion, build integrity, and distribution verification as first-class architectural trust boundaries.

**How.** Map your software delivery pipeline against four concrete `A03:2025` pillars: (1) **Ingestion Controls** (hash-pinned lockfiles, private proxy quarantine, disabled install scripts); (2) **Build Integrity** (SLSA Build L3 ephemeral runners + Sigstore keyless signing); (3) **Inventory & Triage** (CI-generated CycloneDX/SPDX SBOMs + VEX reachability); and (4) **Runtime Admission** (Kubernetes/deploy verification refusing unsigned or unattested digests).

**Edge Cases & Failure Modes.** Do not overlook **Developer Workstation & IDE Extensions** (`VS Code`, `JetBrains`, `Homebrew`, MCP servers in Chapter 28): a malicious linter or theme extension runs with full developer shell privileges, exfiltrating SSH keys, `.env` files, and cloud SSO tokens before code ever reaches CI. Restrict enterprise developer environments to curated extension allowlists and audited internal registries.

---

## 25.2 Provenance, Signing & Reproducible Builds

### 25.2.1 SLSA Framework (Build Levels 1–3) & in-toto Attestations

**What.** **SLSA (Supply-chain Levels for Software Artifacts)**, maintained under OpenSSF, defines progressive cryptographic integrity guarantees proving how an artifact was produced using standardized **in-toto Provenance Attestations** (JSON predicates binding `subject` SHA-256 digest to `buildDefinition`, `resolvedDependencies`, and `builder.id`):

| SLSA Build Level | Core Guarantee | Platform & Isolation Requirement | Threat Stopped |
|---|---|---|---|
| **Build L1** | Provenance exists | Automated or scripted build emits provenance metadata | Accidental undocumented manual builds; aids inventory |
| **Build L2** | Tamper-resistant provenance | Hosted build platform signs provenance outside developer laptop | Post-build artifact tampering & registry substitution |
| **Build L3** | **Non-falsifiable provenance** | **Ephemeral, isolated build workers**; tenant/code steps cannot read builder signing key or tamper across builds | Compromised build script / sibling job forging trusted provenance |

**Why (Formal & Adversarial Lens).** Look closely at the leap from **SLSA L2 to L3**: if a GitHub Actions or Jenkins job builds a binary and runs `cosign sign` using a signing key stored inside the *same* mutable job environment, malicious dependency code running during `npm test` steals that signing key and signs arbitrary malware. Under **SLSA Build L3**, the hosted builder (such as GitHub's native artifact attestation / reusable SLSA generator workflow) isolates the signing oracle strictly *outside* the untrusted build step so user code never touches the signing key or alters the recorded Git commit SHA.

**How.** Emit **in-toto SLSA v1.0 Provenance Attestations** (`actions/attest-build-provenance` or `slsa-github-generator`) bound strictly to the artifact's **SHA-256 content digest** (never mutable tags like `:latest` or `:v1.2`), store the signed bundle alongside the image in the OCI registry, and verify both the cryptographic signature and exact `externalParameters` (`repository`, `workflow`, `ref`) at deployment admission time.

**Edge Cases & Failure Modes.** Remember that **SLSA Build L3 certifies the build step, not the source code**: if an attacker compromises a maintainer's GitHub account and pushes backdoored code directly to `main`, a SLSA L3 builder faithfully compiles that malicious commit and issues valid L3 provenance for it. Always pair SLSA Build L3 with **SLSA Source Track** controls (signed commits, two-person `CODEOWNERS` review, immutable branch rulesets, Chapter 26.2.3).

---

### 25.2.2 Keyless Signing & Transparency Logs (Sigstore: Cosign, Fulcio, Rekor)

**What.** Historically, GPG/PGP code signing failed at scale because managing long-lived private keys across hundreds of CI pipelines and rotating leaked keys was operationally brutal. **Sigstore** replaces static signing keys with **Keyless Ephemeral Signing** anchored in OIDC workload identity and transparency logs:
1. A build runner generates an ephemeral, in-memory ECDSA key pair and presents its short-lived **OIDC Identity Token** (e.g., `https://token.actions.githubusercontent.com`, claiming exact `repo`, `workflow_ref`, and `commit_sha`) to **Fulcio** (Sigstore's root CA).
2. Fulcio verifies the OIDC JWT and issues a **10-minute short-lived X.509 certificate** binding that ephemeral public key to the CI workflow's exact OIDC identity.
3. **Cosign** signs the artifact digest (`sha256:...`), immediately discards the ephemeral private key from RAM, and records the signature, public cert, and timestamp inside **Rekor** (an append-only Merkle transparency log analogous to Certificate Transparency, Chapter 6.2.2).

```mermaid
sequenceDiagram
    autonumber
    participant CI as Ephemeral CI Runner (Holds OIDC JWT)
    participant Fulcio as Fulcio CA (Verifies OIDC)
    participant Rekor as Rekor Transparency Log (Merkle Tree)
    participant Prod as Kubernetes Admission (Kyverno / Cosign)

    CI->>CI: Generate ephemeral in-memory ECDSA keypair (pk, sk)
    CI->>Fulcio: Submit OIDC JWT + Sign(pk, challenge)
    Fulcio-->>CI: Issue 10-min X.509 Cert (SAN = GitHub repo + workflow ref)
    CI->>CI: Sign artifact digest with sk -> Zeroize sk
    CI->>Rekor: Publish (Signature + Cert + Artifact Digest) -> Receive SCT Inclusion Proof
    Prod->>Prod: Verify signature, Rekor inclusion timestamp, & exact GitHub OIDC SAN identity
```

**Why (Formal & Adversarial Lens).** Because Rekor timestamps cryptographically when the signature entered the immutable public Merkle log, verifiers validate signatures years later *even though the 10-minute Fulcio certificate has already expired*—eliminating long-lived CI signing key management and key-exfiltration risks completely while making rogue signings publicly auditable via log monitors.

**How.** Sign container images and release archives using `cosign sign --yes registry.example/app@sha256:...` inside an OIDC-enabled CI job, and verify at admission with **pinned identity flags** (`--certificate-identity` and `--certificate-oidc-issuer`) rather than checking only that a signature exists. For air-gapped or private-metadata enterprises where internal repo names must not appear in public Rekor logs, deploy a **private Sigstore instance** (self-hosted Fulcio + Rekor + TUF root).

**Edge Cases & Failure Modes.** A dangerous anti-pattern is running `cosign verify` with an overly broad identity regex (`--certificate-identity-regexp ".*github\.com.*"`), which accepts *any* GitHub user's validly signed malware container as trusted. Always pin both the exact OIDC issuer and exact repository/workflow reference (`refs/heads/main` or `refs/tags/v*`).

---

### 25.2.3 Reproducible & Hermetic Builds

**What.** A **Hermetic Build** executes with zero network access during compilation (all dependencies, compilers, and toolchains pre-fetched and verified by cryptographic hash beforehand). A **Reproducible Build** compiles deterministically (stripping embedded timestamps via `SOURCE_DATE_EPOCH`, sorting filesystem/archive entries, normalizing build paths and `-ffile-prefix-map`) so two independent builders starting from the same source commit produce **bit-for-bit identical SHA-256 outputs**.

**Why (Formal & Adversarial Lens).** Reproducible builds directly counter Ken Thompson's *Trusting Trust* compromised-builder threat via **Diverse Double-Compiling (Wheeler 2009)**: if two independent build environments (different OS kernels, compilers, or cloud providers) compile the same audited Git commit and their output hashes diverge, a covert compiler or build-server backdoor is detected immediately. Hermeticity simultaneously eliminates mid-build dependency confusion and network exfiltration from malicious build scripts.

**How.** Adopt hermetic build systems (`Bazel`, `Nix`, `Buck2`, or `Docker BuildKit` with `--network=none` after a hash-verified dependency-fetch stage), export `SOURCE_DATE_EPOCH` from the Git commit timestamp, pass compiler determinism flags (`-ffile-prefix-map`, Rust `--remap-path-prefix`, Go `-trimpath`), and run periodic independent rebuild verification jobs on Tier-0 security artifacts (KMS daemons, CLI binaries, base images).

**Edge Cases & Failure Modes.** Full bit-for-bit reproducibility can be subtly broken by profile-guided optimization (PGO), non-deterministic parallel linker ordering, embedded UUIDs, or compressed archive (`gzip`/`zip`) OS header timestamps—use `diffoscope` in CI to pinpoint the exact byte offsets causing nondeterminism.

---

## 25.3 Inventory, Reachability & Regulatory Readiness

### 25.3.1 SBOM Standards (SPDX, CycloneDX) & Generation in CI

**What.** A **Software Bill of Materials (SBOM)** is a machine-readable ingredient list (**CycloneDX** JSON/XML or **SPDX**) recording every direct and transitive package, version, supplier, license, and SHA-256 hash inside a shipped artifact (increasingly mandated by US Executive Order 14028, FDA medical rules, and the **EU Cyber Resilience Act**, Chapter 33).

**Why (Formal & Adversarial Lens).** During rapid-response zero-day disclosures like Log4Shell or OpenSSL CVEs, organizations without machine-readable SBOMs spend days manually grepping hundreds of repositories—and still miss shaded JARs, statically linked Go/Rust binaries, and OS packages inside container layers. Generating SBOMs at build time directly from the exact compiled artifact and container filesystem provides an authoritative, queryable dependency graph.

**How.** Generate SBOMs **automatically at build time inside CI** (`syft`, `cyclonedx-bom`, `trivy sbom`) using **Package URLs (`purl`, e.g., `pkg:pypi/fastapi@0.115.6`)** rather than error-prone CPE strings, attach the signed SBOM directly to the container/release OCI registry via `cosign attest --type cyclonedx`, and index all production SBOMs in a central dependency graph (`Dependency-Track` / `GUAC`) so responders can answer *"which production services ship `openssl 3.0.x`?"* in two seconds rather than two weeks.

**Edge Cases & Failure Modes.** Source-only SBOM generators miss OS libraries (`libssl`, `glibc`) pulled into the Docker base layer, while container-image scanners miss statically compiled C/C++ vendored libraries stripped of symbols. Generate a **merged build-time + container-layer SBOM** and preserve build metadata for compiled native libraries.

---

### 25.3.2 VEX (Vulnerability Exploitability eXchange) & Reachability Analysis

**What.** Dropping a raw SBOM into a CVE scanner floods teams with hundreds of alerts for transitive library functions their application never invokes (for example, an XML parser vulnerability inside a logging framework's unused optional exporter). **VEX (Vulnerability Exploitability eXchange — OpenVEX, CSAF VEX, or CycloneDX VEX)** pairs with **Call-Graph Reachability Analysis** to publish machine-readable attestations stating whether a CVE in a shipped dependency is `affected`, `not_affected` (with a formal justification code such as `vulnerable_code_not_in_execute_path` or `inline_mitigations_already_exist`), `fixed`, or `under_investigation`.

**Why (Formal & Adversarial Lens).** Empirically, 75–90% of transitive library CVEs reported by naive manifest-only SCA scanners are unreachable from any entry point in the deployed application. Treating reachable remote-code-execution flaws identically to unreachable dev-dependency CVEs causes engineering teams to miss genuine emergencies (Chapter 32.1).

**How.** Combine static call-graph reachability (`Semgrep Supply Chain`, `OSV-Scanner`, `govulncheck` for Go symbol-level reachability) with signed, version-bound VEX documents stored alongside the SBOM so engineering squads focus urgent patch SLAs exclusively on **reachable** vulnerabilities and CISA KEVs (Chapter 32), silencing over 80% of false urgency while preserving an auditable compliance trail for customers and EU CRA auditors.

**Edge Cases & Failure Modes.** Never treat a stale VEX `not_affected` attestation as permanent across future commits: a routine feature refactor can start calling the previously unused vulnerable function tomorrow. Bind every VEX statement strictly to a specific application commit/version digest and re-verify reachability automatically in CI on every PR.

---

### 25.3.3 Dependency Governance, Pinning & OpenSSF Scorecard

**What.** **Dependency Governance** establishes proactive intake and lifecycle hygiene for open-source packages—evaluating maintainer security practices, minimizing transitive bloat, and delaying automatic adoption of unvetted freshly published versions before they enter production builds.

**Why (Formal & Adversarial Lens).** Most malicious typosquat and account-takeover releases on npm and PyPI are detected and yanked by registry security teams within 6 to 48 hours of publication. Organizations configured to pull `"latest"` automatically on every CI run absorb the full zero-hour blast window, whereas teams enforcing a cooling-off quarantine avoid almost every short-lived malicious package release automatically.

**How.** Enforce four practical dependency gates: (1) **Quarantine / Cooling-Off Delay** via private registry proxies (holding newly published public package versions for 48–72 hours unless explicitly expedited for a critical security patch); (2) **Hash-Pinned Lockfiles** updated via controlled automated PRs (`Renovate`/`Dependabot` with cooldowns); (3) **OpenSSF Scorecard** automated health screening prior to adopting new critical dependencies (checking maintainer 2FA, branch protection, signed releases, and continuous fuzzing); and (4) **Minimal Base Images** (`distroless`, `Chainguard`/`Wolfi`, static scratch binaries) to eliminate hundreds of unused OS packages from the attack surface.

**Edge Cases & Failure Modes.** A fixed 72-hour quarantine delay must expose an audited **emergency fast-track override** so teams can immediately ingest genuine zero-day security patches (such as a CISA KEV fix for `openssl` or `fastapi`) without waiting three days while attackers actively exploit the vulnerability.

---

## 25.4 Case Study, Lab & Research Frontier

### 25.4.1 Case Study: xz Utils Backdoor (CVE-2024-3094) & SolarWinds SUNBURST

**`xz Utils` Backdoor (`CVE-2024-3094`, March 2024).** Over nearly three years, a patient threat actor using the persona `"Jia Tan"` built trust as a helpful contributor to `xz`/`liblzma`—an essential compression library maintained by a single overburdened volunteer—eventually gaining co-maintainer commit rights. In February 2024, Jia Tan committed obfuscated binary "test fixtures" into Git, then silently embedded malicious `M4` macro hooks inside **release tarballs** (`build-to-host.m4`, **deliberately omitted from the visible Git repository**) that detected `x86_64` Debian/RPM `systemd` builds and patched OpenSSH's `RSA_public_decrypt` function at load time via `IFUNC` hooks—granting an Ed448-signed attacker key **pre-authentication RCE on SSH servers worldwide**. Only a sharp PostgreSQL developer (Andres Freund) investigating a 500 ms SSH login CPU anomaly uncovered the backdoor before `xz 5.6.0/5.6.1` reached stable enterprise Linux releases. **Key Lesson:** Release tarballs diverged from Git source (non-reproducible, unattested release packaging), and upstream OSS maintainer sustainability is a Tier-0 global security dependency.

**SolarWinds SUNBURST (2020).** Nation-state attackers compromised SolarWinds' internal build infrastructure, running a covert watcher (`SUNBURST`) that swapped clean source files in RAM mid-compilation inside `MSBuild.exe` to inject a signed backdoor into genuine Orion software updates distributed to 18,000 organizations—demonstrating why **SLSA Build L3 isolated hermetic builders + reproducible verification** are essential against build-system compromise.

---

### 25.4.2 Engineering Lab: CycloneDX SBOM, SLSA Provenance & Cosign Verification

**Objective.** Inside `labs/ch25-sbom-slsa-cosign/`, (1) generate a minimal **CycloneDX 1.6 SBOM + OpenVEX reachability statement** for a sample Python microservice, (2) verify an **in-toto / SLSA L3 provenance policy check** confirming an artifact digest matches an exact Git commit & approved OIDC builder identity (rejecting tampered digests or unapproved branches!), and (3) run real `syft`/`cosign` CLI commands when `env/cloud-appsec.Dockerfile` tools are present.

**Setup.** Python 3.12 (`cryptography==44.0.0`, `pytest==8.3.4`):

```python
# ch25_supply_chain_lab.py
import hashlib, json
from cryptography.hazmat.primitives.asymmetric import ed25519

def make_cyclonedx_sbom(app_name: str, deps: list[tuple[str, str, str]]) -> dict:
    return {
        "bomFormat": "CycloneDX",
        "specVersion": "1.6",
        "metadata": {"component": {"name": app_name, "type": "application"}},
        "components": [
            {"type": "library", "name": name, "version": ver, "hashes": [{"alg": "SHA-256", "content": sha}]}
            for name, ver, sha in deps
        ],
    }

def evaluate_vex_triage(sbom: dict, cve_db: dict[str, dict], vex_statements: list[dict]) -> list[dict]:
    """Combines SBOM inventory with VEX reachability statements to filter non-exploitable noise."""
    vex_map = {(v["cve"], v["component"]): v for v in vex_statements}
    actionable = []
    for comp in sbom["components"]:
        key = f"{comp['name']}@{comp['version']}"
        for cve_id, info in cve_db.items():
            if key in info["affected_packages"]:
                vex = vex_map.get((cve_id, key))
                if vex and vex["status"] == "not_affected":
                    continue  # Verified unreachable via VEX!
                actionable.append({"cve": cve_id, "component": key, "severity": info["severity"]})
    return actionable

def verify_slsa_admission_policy(
    artifact_bytes: bytes,
    signed_provenance: dict,
    builder_pub: ed25519.Ed25519PublicKey,
    allowed_repo: str,
    allowed_branch_ref: str,
) -> dict:
    # 1. Cryptographic signature over provenance statement (mirrors Cosign + Rekor check)
    stmt_bytes = json.dumps(signed_provenance["statement"], sort_keys=True).encode()
    builder_pub.verify(bytes.fromhex(signed_provenance["sig"]), stmt_bytes)
    stmt = signed_provenance["statement"]

    # 2. Digest binding
    actual_sha = hashlib.sha256(artifact_bytes).hexdigest()
    subjects = {s["digest"]["sha256"] for s in stmt["subject"]}
    if actual_sha not in subjects:
        raise ValueError("DIGEST_MISMATCH: Artifact binary does not match SLSA provenance subject")

    # 3. Source & Builder Identity pinning (blocks unreviewed feature branches / rogue builders!)
    ext_params = stmt["predicate"]["buildDefinition"]["externalParameters"]
    if ext_params.get("repository") != allowed_repo or ext_params.get("ref") != allowed_branch_ref:
        raise ValueError("SOURCE_POLICY_FAIL: Built from unauthorized repository or branch")
    return stmt
```

Now write `test_ch25_supply_chain.py`:

```python
# test_ch25_supply_chain.py
import hashlib, json, pytest
from cryptography.hazmat.primitives.asymmetric import ed25519
from ch25_supply_chain_lab import make_cyclonedx_sbom, evaluate_vex_triage, verify_slsa_admission_policy

def test_sbom_vex_and_slsa_provenance_gate():
    sbom = make_cyclonedx_sbom("billing-api", [("fastapi", "0.115.6", "aa"*32), ("xml-helper", "1.2.0", "bb"*32)])
    cves = {
        "CVE-2025-1111": {"affected_packages": {"xml-helper@1.2.0"}, "severity": "HIGH"},
        "CVE-2025-2222": {"affected_packages": {"fastapi@0.115.6"}, "severity": "CRITICAL"},
    }
    vex = [{"cve": "CVE-2025-1111", "component": "xml-helper@1.2.0", "status": "not_affected", "justification": "code_not_reachable"}]
    actionable = evaluate_vex_triage(sbom, cves, vex)
    assert len(actionable) == 1 and actionable[0]["cve"] == "CVE-2025-2222"

    # SLSA Provenance Gate
    builder_sk = ed25519.Ed25519PrivateKey.generate()
    binary = b"ELF_RELEASE_BINARY_V1"
    stmt = {
        "subject": [{"name": "billing-api", "digest": {"sha256": hashlib.sha256(binary).hexdigest()}}],
        "predicate": {"buildDefinition": {"externalParameters": {"repository": "https://github.com/org/billing", "ref": "refs/heads/main"}}},
    }
    prov = {"statement": stmt, "sig": builder_sk.sign(json.dumps(stmt, sort_keys=True).encode()).hex()}

    # Valid main release passes
    verify_slsa_admission_policy(binary, prov, builder_sk.public_key(), "https://github.com/org/billing", "refs/heads/main")
    # Tampered binary fails
    with pytest.raises(ValueError, match="DIGEST_MISMATCH"):
        verify_slsa_admission_policy(b"BACKDOORED_BINARY", prov, builder_sk.public_key(), "https://github.com/org/billing", "refs/heads/main")
    # Unauthorized branch fails
    with pytest.raises(ValueError, match="SOURCE_POLICY_FAIL"):
        verify_slsa_admission_policy(binary, prov, builder_sk.public_key(), "https://github.com/org/billing", "refs/heads/release-only")
```

**Verification.** Run `.venv/bin/pytest -q test_ch25_supply_chain.py` (`1 passed`), and optionally practice real `syft dir:. -o cyclonedx-json > sbom.cdx.json` and `cosign verify-attestation` inside `env/cloud-appsec.Dockerfile`!

---

### 25.4.3 MS Exercises & PhD Open Problems

#### MS Applied & Analytical Exercises

1. **Dependency Quarantine & VEX Workflow:** Design an internal package registry architecture (`PyPI` + `npm` mirrors) for a 200-microservice engineering org enforcing 48-hour public-package quarantine, scoped private namespaces blocking Dependency Confusion, hash-locked installs, and VEX suppression approvals.
2. **Release-Tarball vs. Source Audit (`xz` Lesson):** List four concrete CI checks that catch discrepancies between tagged Git source commits and published release tarballs/wheels (deterministic builds, source-only dist audits, forbidding undocumented binary blobs in test directories).
3. **SLSA L2 vs. L3 Threat Analysis:** Show explicitly how a malicious `postinstall` script inside a transitive npm dependency compromises a SLSA L2 build using a stored `COSIGN_PRIVATE_KEY` secret, and explain why GitHub's native artifact attestation / Sigstore OIDC SLSA L3 prevents it.

#### PhD Open Research Problems

1. **Sound Call-Graph Reachability in Dynamic & Polyglot Languages:** Static call graphs in Python, JavaScript, and Java fail whenever `getattr`, dynamic imports, reflection, or dependency injection construct call paths dynamically—causing false negatives or conservative false positives in VEX reachability. How can hybrid static analysis + eBPF/runtime coverage profiling establish bounded confidence intervals on CVE unreachability?
2. **Automated Behavioral Malware Detection in OSS Registries:** Typosquatted and compromised maintainer packages (`xz`, `event-stream`) increasingly hide payloads behind base64 staging, delayed timers, or build-script checks targeting specific CI environments. How can symbolic execution and sandboxed dynamic behavioral graphs flag malicious package updates at publish time with <0.1% false positives?

---

## Key Takeaways

- **Defend against package ingestion and social-engineered releases (`OWASP A03:2025`):** Use scoped private registries, disable install-time scripts, enforce hash-pinned lockfiles, and adopt 48-hour quarantine delays.
- **Move from static build keys to SLSA L3 + Sigstore Keyless Signing:** Sign artifacts in isolated ephemeral builders via OIDC + Fulcio + Rekor transparency logs so untrusted code steps can never steal signing keys.
- **Pair Build-Time SBOMs with VEX Reachability:** Generate CycloneDX/SPDX inventories automatically in CI and combine call-graph reachability with VEX attestations to eliminate non-exploitable transitive CVE noise.
