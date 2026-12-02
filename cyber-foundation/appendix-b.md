# Appendix B: Reproducible Lab Ranges

> **Part:** Appendices
> **Purpose:** Reference architecture, container compose definitions, toolchains, and safety isolation guidelines for running every chapter's Section `X.4.2` Engineering Lab locally.

---

Hands-on experimentation turns abstract security principles into durable engineering instincts. Every `X.4.2` Engineering Lab in Chapters 1–33 is built to execute locally on macOS (Apple Silicon or Intel) or Linux inside **network-isolated containers and Python virtual environments**—requiring zero live internet scanning, zero external targets, and zero production credentials.

---

## B.1 Repository Layout & Environment Architecture

```text
cyber-foundations-labs/
├── Makefile                        # Unified build/test/clean targets across all 33 chapters
├── docker-compose.base.yml         # Isolated internal bridge network (internal: true, no egress)
├── env/
│   ├── python-sec.Dockerfile       # Python 3.12, cryptography, argon2-cffi, pyjwt, fastapi, z3-solver, pytest
│   ├── protocol-sec.Dockerfile     # OpenSSL 3.3 + oqsprovider, ProVerif, step-ca, tcpdump, tshark
│   ├── systems-sec.Dockerfile      # Clang/GCC (ASan/UBSan/MSan), Rust/Cargo, AFL++, libseccomp-dev, libcap
│   └── cloud-appsec.Dockerfile     # Postgres, Redis, OPA, AWS Cedar CLI, Semgrep, CycloneDX, Cosign, Kyverno
└── labs/
    ├── ch01-trust-boundaries/      # Vulnerable vs. fail-closed FastAPI microservice + pytest exploits
    ├── ch02-threat-model-code/     # pytm + Threagile YAML threat model & PR diff gate
    ├── ch03-formal-proverif-z3/    # Needham-Schroeder ProVerif model + Z3 RBAC invariant proof
    ├── ch04-fair-oscal/            # FAIR Monte Carlo simulator + policy evidence JSON emitter
    ├── ch05-padding-oracle-aead/   # AES-CBC padding-oracle lab & AES-GCM/ChaCha20-Poly1305 migration
    ├── ch06-stepca-kms/            # Internal ACME step-ca + envelope encryption key rotation
    ├── ch07-tls13-mtls/            # TLS 1.3 handshake keylog dissection & strict mTLS verification
    ├── ch08-pqc-zk/                # OpenSSL X25519MLKEM768 benchmark + Noir/Circom age-proof circuit
    ├── ch09-argon2-webauthn/       # Argon2id pepper migration + WebAuthn RP origin verifier
    ├── ch10-jwt-dpop/              # RS256->HS256 / kid exploit + JWKS & RFC 9449 DPoP verifier
    ├── ch11-oauth21-par/           # Redirect/CSRF auth-code theft + OAuth 2.1 PKCE + PAR + iss fix
    ├── ch12-cedar-openfga/         # Multi-tenant Cedar + OpenFGA Zookie consistency lab
    ├── ch13-iam-vault/             # Local IAM PassRole escalation graph + Vault dynamic DB leases
    ├── ch14-seccomp-landlock/      # Untrusted parser confinement via seccomp-bpf & Linux Landlock
    ├── ch15-asan-fuzz-rust/        # C UAF parser fuzzing (libFuzzer + ASan) & safe Rust replacement
    ├── ch16-tpm-flush-reload/      # Simulated TPM 2.0 PCR quote check & Flush+Reload cache timing demo
    ├── ch17-wireguard-dnssec/      # Containerized WireGuard mesh, DNSSEC validation & Suricata JA4 rules
    ├── ch18-k8s-psa-cilium/        # kind/k3s restricted PSA, Kyverno policy & Cilium L7 NetworkPolicy
    ├── ch19-firmware-tuf/          # binwalk firmware triage & TUF-style anti-rollback OTA verifier
    ├── ch20-cors-csrf-cache/       # CORS reflection, CSRF & reverse-proxy cache-poisoning lab
    ├── ch21-sqli-mxss-csp/         # SQLi + mXSS exploit, Strict CSP + Trusted Types & Semgrep rule
    ├── ch22-ssrf-dns-rebinding/    # DNS-rebinding SSRF exploit & DNS-pinned egress fetcher
    ├── ch23-bola-race-lab/         # Multi-tenant BOLA, GraphQL alias batching & HTTP/2 race lab
    ├── ch24-appsec-pr-gate/        # Custom Semgrep guardrail & ASVS verification CI gate
    ├── ch25-sbom-slsa-cosign/      # CycloneDX SBOM, SLSA provenance & Cosign signature verification
    ├── ch26-cicd-hardening/        # Local pull_request_target injection & OIDC + SHA pinning fix
    ├── ch27-pgd-mia-safetensors/   # PyTorch PGD evasion, membership inference & pickle->safetensors audit
    ├── ch28-agent-redteam/         # RAG indirect prompt injection, memory poisoning & 40-case eval suite
    ├── ch29-dp-grounded-llm/       # (epsilon, delta)-DP budget engine & verifier-grounded LLM triage
    ├── ch30-detection-ci/          # Sigma/YARA detection-as-code CI repo with synthetic attack logs
    ├── ch31-forensics-ir/          # Volatility memory triage + CloudTrail timeline + IAM revocation drill
    └── ch32-epss-kev-purple/       # Python EPSS/KEV/VEX prioritizer + Atomic Red Team validation
```

---

## B.2 Base Network Isolation & Toolchain Profiles

### Isolated Docker Compose Base (`docker-compose.base.yml`)

All multi-container labs run on an `internal: true` bridge network so deliberately vulnerable targets (SQLi, SSRF, BOLA, unauthenticated pods, or agent sandboxes) are never exposed to external LANs or the public internet:

```yaml
networks:
  lab_isolated:
    driver: bridge
    internal: true
    ipam:
      config:
        - subnet: 172.28.0.0/24

x-hardened-defaults: &hardened_defaults
  cap_drop:
    - ALL
  security_opt:
    - no-new-privileges:true
  read_only: true
  tmpfs:
    - /tmp:rw,noexec,nosuid,size=64m
```

For labs where a container explicitly mimics an attacker fetching from a mock local metadata endpoint (`ch22-ssrf-dns-rebinding`) or an internal WireGuard router (`ch17-wireguard-dnssec`), bind exposed ports strictly to `127.0.0.1` (`ports: ["127.0.0.1:8080:8080"]`)—never `0.0.0.0`.

### Python Security Virtual Environment Setup

Most Python-based labs (Chapters 1, 2, 4, 5, 6, 9, 10, 11, 13, 21, 22, 23, 27, 28, 29, 32) execute inside one pinned Python 3.12 environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade pip
pip install \
  cryptography==44.0.0 \
  argon2-cffi==23.1.0 \
  pyjwt==2.10.1 \
  fastapi==0.115.6 \
  httpx==0.28.1 \
  pydantic==2.10.4 \
  z3-solver==4.13.4.0 \
  pytm==1.3.1 \
  pytest==8.3.4 \
  semgrep==1.102.0
```

### Formal Verification, PQC & Systems Security Toolchains

| Lab Domain | Tooling Stack | Verification Smoke Command | Chapters Supported |
|---|---|---|---|
| **Formal Methods** | `proverif` + `z3-solver` | `proverif -in pitype ns_protocol.pv` | Ch. 3, 7, 11, 12 |
| **Post-Quantum & TLS** | OpenSSL 3.3 + `oqsprovider` + `step-ca` + `tshark` | `openssl list -kem-algorithms -provider oqsprovider` | Ch. 6, 7, 8 |
| **Memory & Kernel Isolation** | `clang` (`-fsanitize=address,undefined,fuzzer`), `rustc`/`cargo`, `seccomp` | `clang -O1 -g -fsanitize=address,fuzzer fuzz_target.c` | Ch. 14, 15, 19 |
| **Cloud, K8s & Supply Chain** | `kind`, `kyverno`, `cilium`, `opa`, `cedar`, `cosign`, `syft` | `cosign verify --certificate-identity ...` | Ch. 12, 13, 18, 25, 26 |
| **Detection & Forensics** | `sigma-cli`, `yara`, `volatility3`, `suricata` | `yara -r rules/ samples/ && pytest tests/` | Ch. 17, 30, 31 |

---

## B.3 Safety & Legal Hygiene for Lab Execution

1. **Never Reuse Credentials:** Test tokens, HMAC keys, and private keys generated inside labs must use explicitly ephemeral local key pairs (`step-ca` ephemeral root or `os.urandom(32)`) and never overlap with personal or corporate credentials.
2. **Destroy Ephemeral Containers After Runs:** Run `docker compose down -v --remove-orphans` upon completing each lab so vulnerable demo services do not linger on localhost interfaces.
3. **Authorization Boundary (Chapter 33):** Techniques demonstrated in labs (padding oracles, JWT confusion, HTTP request smuggling, SSRF DNS rebinding, PGD evasion, indirect prompt injection) must strictly target self-hosted containers you own and control.
