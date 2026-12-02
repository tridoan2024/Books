# Chapter 9: Authentication, Password Storage & Digital Identity

> **Part:** Part III — Identity, Access Control & Zero Trust
> **Thesis:** Authentication fails when systems rely on phishable shared secrets or weak recovery paths; modern identity requires memory-hard storage for legacy passwords, origin-bound FIDO2/passkeys for users, and deepfake-resistant proofing.
> **Target Depth:** Graduate Textbook + Senior Security Engineering Reference (~4,600 words)
> **Prerequisites:** Chapter 5 (Hashing, HMAC, KDFs), Chapter 6 (Signatures, PKI) | **Sets Up:** Chapter 10 (Sessions/JWT), Chapter 11 (OAuth/OIDC), Chapter 13 (Zero Trust)

---

Identity is the foundation on which every authorization rule, audit log, and billing boundary rests. Yet authentication systems fail regularly at two distinct points in their lifecycle: **offline after a database breach** (when weak hashes let GPUs recover millions of user passwords in hours) and **online during login or recovery** (when real-time reverse-proxy phishing steals passwords, TOTP codes, and session cookies simultaneously, or social engineers convince a helpdesk to reset MFA).

Modern identity engineering addresses both failure surfaces structurally. It pairs **NIST SP 800-63-4** assurance rigor with **memory-hard password hashing** (`Argon2id`) where passwords remain unavoidable, replaces phishable shared secrets with **origin-bound cryptographic FIDO2/WebAuthn passkeys**, and hardens account recovery so the fallback path never undermines the primary control.

---

## 9.1 Authentication vs. Authorization & Digital Identity Architecture

Clear separation of identity primitives prevents subtle privilege-escalation flaws where proving *who* a user is quietly grants *what* they can do.

### 9.1.1 Identification, Authentication, Authorization & Accountability (IAAA)

**What.** Security architectures distinguish four sequential responsibilities:
1. **Identification:** A principal asserts a claimed identity (`alice@corp.internal`, `sub: usr_9421`). Identification carries zero trust on its own.
2. **Authentication (AuthN):** Cryptographically or empirically verifying that the presenter controls the authenticator bound to that identity (password, FIDO2 private key, mTLS certificate).
3. **Authorization (AuthZ):** Evaluating policy over the authenticated principal, requested action, target resource, and environment context (Chapter 12, 23).
4. **Accountability:** Recording tamper-evident audit trails linking actions back to verified principals (Chapter 30).

**Why (Formal & Adversarial Lens).** Conflating AuthN with AuthZ produces catastrophic **"authenticated implies authorized"** defects: an endpoint checks `if current_user is None: raise 401`, verifies a valid signature on the user's token, and forgets to verify that `current_user.tenant_id == invoice.tenant_id` or `"admin" in current_user.roles` (OWASP A01:2025, Chapter 23). Equally dangerous is **pre-account-takeover via unverified identifiers**: allowing someone to register `alice@corp.com` with a password before Alice signs in via corporate Google SSO, then automatically merging the accounts on email match without checking `email_verified` and authenticator ownership (Chapter 11)!

**How.** Enforce explicit architectural separation: authentication middleware produces an immutable `AuthContext(principal_id, tenant_id, aal_level, auth_methods)` without making resource decisions; route handlers or Policy Enforcement Points consume `AuthContext` to enforce authorization invariants per object and per function.

**Edge Cases & Failure Modes.** Never treat a **password-reset token**, **OAuth `state` parameter**, or **unverified JWT claim** as proof of elevated identity during account linking. Require fresh authentication (step-up) before binding new MFA devices, changing primary emails, or merging external federated identities.

---

### 9.1.2 NIST SP 800-63-4 Assurance Levels (IAL, AAL, FAL)

**What.** Finalized in July 2025, **NIST SP 800-63-4 (Digital Identity Guidelines, Revision 4)** decouples identity assurance into three independent orthogonal dimensions:
- **Identity Assurance Level (IAL1–IAL3):** Strength of *identity proofing*—binding a digital account to a real-world person (IAL1: self-asserted; IAL2: remote or in-person evidence verification; IAL3: supervised physical/biometric validation).
- **Authenticator Assurance Level (AAL1–AAL3):** Strength of the *authentication mechanism* at login (AAL1: single-factor; AAL2: multi-factor, optionally phishing-resistant; AAL3: hardware-bound, non-exportable cryptographic MFA with verifier impersonation resistance).
- **Federation Assurance Level (FAL1–FAL3):** Strength of *federated assertions* passed between Identity Providers and Relying Parties (signed assertions at FAL1, encrypted/holder-of-key bound assertions at FAL2–FAL3, Chapter 11).

**Why.** Revision 4 reflects hard-won operational and adversarial lessons from 2017–2025:
1. **Injection & Deepfake Proofing Threats:** Generative AI video/voice synthesis and virtual camera injection broke naive remote selfie-plus-ID-card checks; SP 800-63-4 mandates presentation-attack detection (PAD), liveness checks, and cryptographic verification of mobile Driver's Licenses (mDLs) / signed government credentials at IAL2+.
2. **Death of Arbitrary Password Rules:** SP 800-63B-4 explicitly **forbids** mandatory periodic password rotation (e.g., 90-day expiry) and arbitrary composition rules (`1 uppercase + 1 symbol`) because they drive predictable patterns (`Summer2025! -> Fall2025!`), mandating **length ($\ge 8$ chars, $\ge 15$ for single-factor)** and **breached-password screening** instead.
3. **Phishing Resistance Priority:** Recognizes that synced passkeys vs. hardware-bound FIDO2 keys sit at distinct assurance tiers (AAL2 vs. AAL3).

**How.** Tag endpoints and roles with minimum required `(IAL, AAL, FAL)` policies in your IdP: standard SaaS consumer accounts operate cleanly at `IAL1 / AAL2` (passkeys or strong password + MFA), whereas enterprise cloud admins, financial wire approvals, and healthcare prescribers demand `AAL3` hardware-bound authenticators and `IAL2+` proofing.

**Edge Cases & Failure Modes.** Watch for **assurance downgrade during recovery**: enforcing strict AAL3 hardware keys at login achieves nothing if an attacker can bypass AAL3 by resetting the account via a weak IAL1 email link or SMS code! Recovery assurance must match or exceed login assurance.

---

### 9.1.3 Subscriber-Controlled Wallets & Verifiable Credentials (mDL, SD-JWT)

**What.** Rather than uploading raw scans of passports and driver's licenses to hundreds of unrelated Relying Parties (creating massive honeypots of breached PII), SP 800-63-4 embraces **Subscriber-Controlled Wallets** holding **Verifiable Credentials (VCs)**—such as **ISO 18013-5 mobile Driver's Licenses (mDLs)** and **IETF SD-JWT (Selective Disclosure JWT)** credentials.

**Why.** Under classical identity proofing, proving you are over 21 exposes your full legal name, home address, license number, and birthdate to every merchant. With **SD-JWT**, an issuer signs a commitment tree of salted individual claims; the holder reveals *only* `age_over_21: true` plus the issuer's signature and an ephemeral holder-binding proof (`cnf`), achieving **selective disclosure** and **data minimization** (LINDDUN, Chapter 2, 29).

**How.** Relying Parties request minimal attribute sets via OpenID4VP (Verifiable Presentations), verify the issuer's public key against an authoritative trust list, and validate the wallet's fresh cryptographic proof-of-possession signature over a session nonce to block replay.

**Edge Cases & Failure Modes.** If an issuer includes a static unique signature or persistent credential identifier across presentations, colluding Relying Parties can still **link** a user across websites! High-privacy deployments use batch-issued single-use credentials or BBS+ / ZK-based unlinkable presentations (Chapter 8).

---

## 9.2 Password Storage, Breach Economics & Rate Limiting

Even as passkeys proliferate, billions of legacy accounts and recovery flows still rely on user-chosen passwords. Password storage engineering assumes **the database will eventually be stolen** and ensures offline cracking remains economically prohibitive.

### 9.2.1 Memory-Hard Password Hashing (Argon2id, scrypt, bcrypt)

**What.** General-purpose cryptographic hashes (`SHA-256`, `BLAKE3`) are designed for speed—a single consumer GPU cluster evaluates **tens of billions of SHA-256 hashes per second**, cracking typical 8–10 character human passwords in minutes. Dedicated password KDFs intentionally inflate computation cost using tunable **work factors**, and modern **memory-hard** KDFs (**Argon2id**, RFC 9106; and **scrypt**, RFC 7914) force each hash evaluation to allocate and pseudorandomly traverse megabytes of RAM.

**Why (Formal & Adversarial Lens).** **bcrypt** (1999) relies on a tiny 4 KB Blowfish state table that fits entirely inside GPU L1/shared memory, allowing massive parallel cracking on GPUs/FPGAs, and silently **truncates passwords at 72 bytes**! **Argon2id** combines **Argon2i** (data-independent memory indexing on the first pass to resist cache-timing side channels, Chapter 5/16) with **Argon2d** (data-dependent indexing on subsequent passes to defeat Time-Memory Trade-Off attacks on ASICs). Requiring e.g. $m = 64\text{ MiB}$ per attempt throttles GPU parallelism cleanly because memory bandwidth and VRAM size become hard physical bottlenecks.

**How.** Follow OWASP Password Storage Cheat Sheet baselines for **Argon2id** (tuning to target ~150–300 ms per login on your auth server CPU):
- **Recommended floor:** `memory_cost = 19456` KiB (19 MiB), `time_cost = 2`, `parallelism = 1`—or higher (`65536` KiB / 64 MiB, `time_cost = 3`, `parallelism = 4`) for lower-concurrency admin/IdP servers.
- Always store the full PHC string (`$argon2id$v=19$m=65536,t=3,p=4$<salt>$<hash>`) so future parameter upgrades remain backward-compatible.

**Edge Cases & Failure Modes.** **Memory-exhaustion DoS on login endpoints** occurs when an authentication service sets Argon2id `memory_cost = 64 MiB` with `parallelism = 4` without bounding concurrent login workers: 200 simultaneous unauthenticated `/login` requests instantaneously allocate 12.8 GB of RAM and trigger Linux OOM-killer outages! Bound Argon2id evaluation inside a dedicated fixed-size worker semaphore (`max_concurrent_hashes`) paired with edge IP/account rate limiting.

---

### 9.2.2 Salting, Peppering, Pre-Hashing & Migration Strategies

**What.** Three auxiliary techniques prevent catastrophic multi-user breaks and subtle truncation traps:
1. **Per-User Cryptographic Salt ($\ge 128$ bits):** Drawn from the OS CSPRNG (`os.urandom(16)`), stored plaintext alongside the hash. Salts defeat precomputed rainbow tables and hide whether two users share the same password.
2. **Server-Side Secret Pepper (HSM/KMS-held):** A single high-entropy secret key mixed into password verification via `HMAC-SHA256(pepper, password)` *before* Argon2id (or encrypting the Argon2id hash at rest with KMS AEAD). If an attacker steals the SQL database via SQLi (Chapter 21) without compromising KMS/app memory, **offline cracking becomes impossible** (`0` guesses without the pepper!).
3. **Transparent On-Login Re-Hashing:** Migrating millions of users from legacy `SHA-256` or low-cost `bcrypt` cannot wait for password resets—and you must never store plaintext passwords! Instead, wrap legacy hashes inside Argon2id immediately in batch offline (`Argon2id(legacy_sha256)`), then transparently re-hash the true plaintext password directly with `Argon2id` the next time each user logs in successfully.

**How.** Below is a production-faithful Python implementation (`argon2-cffi==23.1.0`) demonstrating peppered Argon2id verification and zero-downtime transparent migration from legacy SHA-256 records:

**Why (Formal & Adversarial Lens).** Salting without peppering protects against precomputed rainbow tables yet still allows offline GPU cracking if an SQL injection dumps the `users` table; conversely, peppering with a single hard-coded secret stored in the same SQL database adds zero security. Separating the HMAC pepper inside Cloud KMS / HSM memory ensures that database compromise alone yields zero offline cracking power, while wrapping legacy digests inside Argon2id upgrades dormant accounts immediately without waiting for users to log in.

```python
# argon2_migration.py — requires argon2-cffi>=23.1.0
import hashlib, hmac
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

ph = PasswordHasher(time_cost=3, memory_cost=65536, parallelism=2, hash_len=32, salt_len=16)

def _pepper_pw(password: str, pepper: bytes) -> bytes:
    # HMAC pre-hashing avoids bcrypt 72-byte truncation & binds KMS-held pepper cleanly
    return hmac.new(pepper, password.encode("utf-8"), hashlib.sha256).digest()

def hash_password(password: str, pepper: bytes) -> str:
    return ph.hash(_pepper_pw(password, pepper))

def verify_and_upgrade(stored_record: str, candidate_pw: str, pepper: bytes) -> tuple[bool, str | None]:
    """
    Supports seamless migration from wrapped legacy records:
      "legacy-sha256$<hex_salt>$<argon2id_of_legacy_hex>"
    or current format:
      "$argon2id$..."
    Returns (authenticated, optional_upgraded_hash_to_persist).
    """
    if stored_record.startswith("legacy-sha256$"):
        _, legacy_salt, wrapped_hash = stored_record.split("$", 2)
        legacy_digest = hashlib.sha256((legacy_salt + candidate_pw).encode("utf-8")).hexdigest()
        try:
            ph.verify(wrapped_hash, legacy_digest)
            # Upgrade immediately to native peppered Argon2id while plaintext is in RAM!
            return True, hash_password(candidate_pw, pepper)
        except VerifyMismatchError:
            return False, None

    try:
        peppered = _pepper_pw(candidate_pw, pepper)
        ph.verify(stored_record, peppered)
        new_hash = hash_password(candidate_pw, pepper) if ph.check_needs_rehash(stored_record) else None
        return True, new_hash
    except VerifyMismatchError:
        return False, None
```

**Edge Cases & Failure Modes.** Watch for **password-length DoS**: passing a 10 MB password string into an un-truncated Argon2id call without HMAC pre-hashing or length caps (`<= 128`–`1024` chars) burns server CPU/RAM! Pre-hashing with `HMAC-SHA256` (or enforcing sensible max length) bounds input size cleanly while eliminating bcrypt's 72-byte silent truncation bug (where two different 80-character passphrases sharing the first 72 bytes collide!). Also ensure `pepper` rotation is versioned (`v1$...`) rather than overwriting one global secret and locking out every user simultaneously.

---

### 9.2.3 Credential Stuffing, Password Spraying & Breached-Password Screening

**What.** Even Argon2id cannot defend a user who picks `"Password123!"` or reuses an email/password leaked from another breached site. Attackers automate **credential stuffing** (replaying millions of leaked `(email, password)` pairs from external breaches) and **password spraying** (trying 1–3 common passwords across 100,000 usernames to dodge per-account lockouts).

**Why.** Naive defenses fail both ways: locking an account permanently after 5 bad guesses creates a **targeted DoS** (Chapter 1.1.1), while per-username rate limits miss low-and-slow spraying across an entire corporate directory.

**How.** Combine four OWASP A07:2025 defenses:
1. **Breached-Password Screening at Signup & Change:** Query the **Have I Been Pwned (HIBP) k-anonymity range API**—compute `SHA1(password)`, send only the first **5 hex characters** (`prefix`) over TLS, and check locally whether the remaining 35-char suffix appears in the returned ~500-hash bucket (never sending the password or full hash!).
2. **Multi-Dimensional Token-Bucket Throttling:** Rate-limit across `(ip_subnet, account_id, device_cookie)` jointly using exponential backoff or progressive CAPTCHA/PoW challenges rather than permanent hard account lockouts.
3. **Uniform Login Responses & Constant-Time Dummy Verification:** If a username does not exist, still execute a dummy `ph.verify()` call before returning `"Invalid credentials"` so attackers cannot enumerate valid emails via timing or error messages!

**Edge Cases & Failure Modes.** **Account-enumeration side channels outside `/login`** routinely leak valid emails even when `/login` runs constant-time dummy Argon2id checks: `/signup` returning `"Email already registered"` or `/forgot-password` differing by 200 ms when an SMTP email fires reveals the entire user directory effortlessly. Enforce uniform asynchronous responses across signup, login, and password-reset endpoints.

---

## 9.3 Multi-Factor & Phishing-Resistant Authentication

Passwords fail even when unique and unbreached if an attacker simply asks the user to type them into a convincing lookalike page.

### 9.3.1 Legacy MFA Failure Modes (SMS SIM-Swap, TOTP Phishing, Push Fatigue)

**What.** Traditional MFA relies on symmetric shared secrets or out-of-band channels: **SMS OTPs**, **TOTP authenticator apps** (RFC 6238, 6-digit HMAC codes), and **mobile push approvals**.

**Why (Formal & Adversarial Lens).** None of these mechanisms bind the authentication challenge cryptographically to the **TLS origin** (`https://login.corp.com`)!
- **SMS / Voice:** Vulnerable to SS7/Diameter interception (Chapter 17) and carrier social-engineering **SIM swapping**.
- **Adversary-in-the-Middle (AiTM) Reverse Proxies:** Tools like **Evilginx** sit between the victim and the real IdP (`evil-login.com <-> login.corp.com`), forwarding the user's password and TOTP code in real time to the genuine server and capturing the resulting authenticated session cookie—completely bypassing SMS, TOTP, and naive push MFA!
- **MFA Push Fatigue (Prompt Bombing):** Attackers script continuous login attempts with credential-stuffed passwords at 2 AM until an exhausted employee taps "Approve" (even partial number-matching fails against real-time social engineering where an attacker reads the number over a spoofed IT call).

| Mechanism | Shared Secret vs. Asymmetric | Phishing Resistance (AiTM) | SIM-Swap / Telecom Risk | NIST SP 800-63-4 Tier | Primary Operational Trade-Off |
|---|---|---|---|---|---|
| **Password Only** | Shared secret | None | N/A | Below AAL1/AAL2 | Credential stuffing & reuse |
| **SMS / Voice OTP** | Telecom bearer | None (trivially proxied) | High | Restricted/Deprecated in AAL2 | Broadest reach; weakest security |
| **TOTP (RFC 6238)** | Shared symmetric seed | None (AiTM proxies capture) | None | AAL2 (Non-Phishing-Resistant) | Offline reliable; phishable |
| **Push + Number Match** | Device key + user click | Weak against live social engineering | None | AAL2 (Non-Phishing-Resistant) | UX friendly; fatigue & call-lure gaps |
| **Synced Passkey (FIDO2)** | Asymmetric keypair (cloud-synced) | **Yes** (Origin-bound TLS RP ID) | None | AAL2 (Phishing-Resistant) | Seamless multi-device recovery; cloud IdP sync trust |
| **Device-Bound Key (YubiKey / TPM)** | Non-exportable HW asymmetric key | **Yes** (Origin-bound TLS RP ID) | None | **AAL3** (Hardware-bound) | Highest assurance; requires backup key provisioning |

**How.** Deprecate SMS and voice OTPs as primary enterprise MFA factors immediately; require **number matching + geographic/app context** only as a transitional bridge off legacy push apps; and migrate workforce and high-value customer accounts to phishing-resistant **FIDO2 / WebAuthn passkeys** (Section 9.3.2) enforced conditionally by IdP policy.

**Edge Cases & Failure Modes.** **Downgrade fallback to SMS/TOTP** undermines phishing-resistant enrollment completely: if an administrator enrolls a FIDO2 hardware key yet the login screen still offers *"Try another way -> SMS code"*, an AiTM Evilginx proxy simply forces the fallback path and hijacks the session. Disable non-phishing-resistant fallback factors strictly via IdP authentication-strength policies for AAL3/admin roles.

---

### 9.3.2 FIDO2, WebAuthn & Synced vs. Device-Bound Passkeys

**What.** **FIDO2 / WebAuthn (W3C)** eliminates phishable shared secrets via asymmetric public-key challenge-response bound directly by the **browser / OS** to the exact TLS **Relying Party ID (`rpId`)**. During registration, the authenticator generates a fresh P-256 or Ed25519 key pair scoped strictly to `rpId` (e.g., `corp.example.com`) and sends the public key to the server. During login, the browser passes the server's random challenge *alongside the actual browser origin* (`https://evil-login.com` vs. `https://corp.example.com`). Because the authenticator signs `SHA256(authenticatorData) || SHA256(clientDataJSON)`—where `authenticatorData` contains `SHA256(rpId)` and `clientDataJSON` contains `origin`—an AiTM proxy on `evil-login.com` *cannot* obtain a signature valid for `corp.example.com`!

```mermaid
sequenceDiagram
    autonumber
    participant User as User + Authenticator (Passkey / Security Key)
    participant Browser as Browser WebAuthn API (Enforces Origin)
    participant Server as Relying Party Server (corp.example.com)

    Server->>Browser: Auth Challenge (nonce N, rpId="corp.example.com", allowCredentials)
    Browser->>User: Construct clientDataJSON {type, challenge: N, origin: "https://corp.example.com"}
    Note over Browser,User: Browser verifies rpId matches TLS origin!<br/>(If user is on evil-phish.com, credential for corp.example.com is NOT found/signed)
    User->>User: User Verification (Biometric/PIN) -> Sign(authData || SHA256(clientDataJSON)) with sk
    User-->>Browser: (credentialId, authenticatorData, clientDataJSON, signature)
    Browser-->>Server: Assertion Payload
    Server->>Server: Verify challenge == N, origin == "https://corp.example.com",<br/>rpIdHash == SHA256("corp.example.com"), UV flag, and ECDSA/Ed25519 sig!
```

**Why (Formal & Adversarial Lens).** WebAuthn shifts trust from human vigilance ("did the user spot `c0rp-login.com` in a hurry?") to deterministic browser cryptography: even if the user clicks a phishing link and tries to log in, the browser refuses to unlock the `corp.example.com` passkey for `c0rp-login.com`! Notice also SP 800-63-4's key operational distinction: **Synced Passkeys** (iCloud Keychain, Google Password Manager, 1Password) solve consumer device-loss lockouts gracefully at **AAL2**, whereas **Device-Bound Security Keys** (FIDO2 hardware tokens / enterprise TPMs) prevent key export across cloud accounts for **AAL3** administrative and regulated environments.

**How.** Always verify *every* assertion field on the server using a vetted WebAuthn library (`py_webauthn`, `@simplewebauthn/server`, `go-webauthn`): exact `challenge` match (single-use, deleted from Redis upon check), exact `origin` and `rpIdHash`, **User Present (`UP`)** and **User Verified (`UV`)** flags when biometric/PIN is required, and **signCount** monotonicity checks (for hardware keys supporting counters, alerting on cloned authenticators).

**Edge Cases & Failure Modes.** Watch for two subtle WebAuthn pitfalls: (1) **Overly broad `rpId`:** setting `rpId` to a parent domain (`example.com`) allows a compromised marketing subdomain (`blog.example.com`) to request assertions valid on `login.example.com` unless subdomains are isolated! (2) **Attestation confusion:** consumer passkeys do not require hardware AAGUID attestation, whereas AAL3 enterprise deployments enforcing YubiKey-only policies must verify FIDO Metadata Service (MDS) attestation statements strictly.

---

### 9.3.3 Account Recovery, Bootstrap & Step-Up Authentication

**What.** The strongest authentication system collapses to its **weakest recovery path**. Account recovery must re-establish identity when a user loses their primary device or forgets a password without opening a trivial social-engineering bypass.

**Why.** Major breaches at MGM Resorts, Uber, and Twitter/X did not break FIDO2 or AES; attackers phoned IT helpdesks pretending to be employees locked out of MFA, tricked support agents into enrolling an attacker-owned MFA device, or abused unverified email recovery links.

**How.** Design layered, assurance-matched recovery:
- **Multi-Authenticator Enrollment (Best Defense):** Prompt users to register **two** independent passkeys/hardware keys (primary + backup key stored safely) so losing one device self-recovers cleanly without helpdesk intervention.
- **High-Friction Out-of-Band Verification for Enterprise Helpdesks:** Require live video verification against an HR directory photo, manager co-approval, or verified mDL/Government ID proofing before issuing temporary AAL2/AAL3 recovery codes (TAP — Temporary Access Pass with 1-hour expiry).
- **Step-Up Authentication:** Even inside an active session (Chapter 10), mandate a fresh WebAuthn assertion within the last 5 minutes before deleting MFA keys, creating API tokens, or initiating wire transfers.

**Edge Cases & Failure Modes.** **Recovery-code reuse and helpdesk bypass fatigue** create silent takeovers: single-use backup recovery codes must be hashed like passwords (never stored plaintext), invalidated atomically upon use, and rate-limited strictly; meanwhile, outsourced IT helpdesks must be technically *incapable* of resetting Tier-0 admin MFA without independent manager/security cryptographic co-approval.

---

## 9.4 Case Study, Lab & Research Frontier

### 9.4.1 Case Study: AiTM Reverse-Proxy Phishing (Evilginx) & Helpdesk MFA-Reset Breaches

Between 2022 and 2025, financially motivated and nation-state intrusion groups (`Scattered Spider`, `Storm-1167`) bypassed TOTP and mobile push MFA routinely across cloud SaaS tenants using off-the-shelf **AiTM reverse proxies (Evilginx)**. Victims received an urgent SMS or email pointing to `sso-corp-auth[.]com`, entered corporate passwords and 6-digit TOTP codes, and saw a genuine-looking dashboard—while the proxy silently captured their IdP session cookie and immediately exported cloud secrets and VPN profiles. In organizations that migrated *only* part of their workforce to FIDO2 while leaving legacy TOTP/helpdesk SMS resets active as fallback options, attackers simply clicked *"Can't use security key? Sign in another way"* or impersonated the employee to IT support to enroll a fresh TOTP app! The operational lesson is unforgiving: **phishing-resistant MFA only protects an enterprise when phishable downgrade and helpdesk recovery paths are simultaneously retired**.

---

### 9.4.2 Engineering Lab: Argon2id Migration & WebAuthn Passkey Flow

**Objective.** Inside `labs/ch09-argon2-webauthn/`, verify transparent `SHA-256 -> Argon2id + pepper` upgrade behavior (`argon2_migration.py`) alongside a minimal server-side **WebAuthn origin/rpId/challenge assertion verifier** proving that a legitimate signature generated for `https://corp.lab.internal` fails deterministically when replayed through a simulated AiTM phishing origin (`https://evil-corp.lab.internal`).

**Setup.** Install `argon2-cffi==23.1.0 cryptography==44.0.0 pytest==8.3.4`, and run `test_ch09_auth.py`:

```python
# test_ch09_auth.py
import base64, hashlib, json, os, struct
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import ec
from argon2_migration import hash_password, verify_and_upgrade, ph

PEPPER = b"lab-kms-pepper-32bytes-secret!!"

def test_transparent_legacy_migration():
    salt = "a1b2c3d4"
    legacy_hex = hashlib.sha256((salt + "correct-horse-battery").encode()).hexdigest()
    wrapped = f"legacy-sha256${salt}${ph.hash(legacy_hex)}"

    ok, upgraded = verify_and_upgrade(wrapped, "wrong-pass", PEPPER)
    assert not ok and upgraded is None

    ok, upgraded = verify_and_upgrade(wrapped, "correct-horse-battery", PEPPER)
    assert ok and upgraded is not None and upgraded.startswith("$argon2id$")

    # Subsequent login verifies directly against upgraded peppered Argon2id
    ok2, upgraded2 = verify_and_upgrade(upgraded, "correct-horse-battery", PEPPER)
    assert ok2 and upgraded2 is None

def _b64u(data: bytes) -> str:
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode()

def verify_webauthn_assertion(
    pub_key: ec.EllipticCurvePublicKey,
    expected_rp_id: str,
    expected_origin: str,
    expected_challenge: bytes,
    client_data_bytes: bytes,
    auth_data: bytes,
    signature: bytes,
) -> None:
    client_data = json.loads(client_data_bytes)
    if client_data.get("type") != "webauthn.get":
        raise ValueError("Wrong WebAuthn ceremony type")
    if client_data.get("challenge") != _b64u(expected_challenge):
        raise ValueError("Challenge mismatch or replay")
    if client_data.get("origin") != expected_origin:
        raise ValueError(f"Origin phishing mismatch: {client_data.get('origin')} != {expected_origin}")

    rp_id_hash = auth_data[:32]
    flags = auth_data[32]
    if rp_id_hash != hashlib.sha256(expected_rp_id.encode()).digest():
        raise ValueError("rpIdHash mismatch")
    if not (flags & 0x01) or not (flags & 0x04):  # UP (bit 0) and UV (bit 2)
        raise ValueError("User Presence or User Verification flag missing")

    signed_payload = auth_data + hashlib.sha256(client_data_bytes).digest()
    pub_key.verify(signature, signed_payload, ec.ECDSA(hashes.SHA256()))

def test_webauthn_blocks_aitm_origin_replay():
    sk = ec.generate_private_key(ec.SECP256R1())
    pk = sk.public_key()
    challenge = os.urandom(32)

    # Browser is on PHISHING origin evil.lab.internal -> browser binds origin & rpIdHash to evil!
    evil_client_data = json.dumps({
        "type": "webauthn.get",
        "challenge": _b64u(challenge),
        "origin": "https://evil.lab.internal",
    }).encode()
    evil_auth_data = hashlib.sha256(b"evil.lab.internal").digest() + struct.pack(">BI", 0x05, 1)
    evil_sig = sk.sign(evil_auth_data + hashlib.sha256(evil_client_data).digest(), ec.ECDSA(hashes.SHA256()))

    # Genuine server corp.lab.internal rejects the proxied assertion!
    try:
        verify_webauthn_assertion(
            pk, "corp.lab.internal", "https://corp.lab.internal",
            challenge, evil_client_data, evil_auth_data, evil_sig,
        )
        raise AssertionError("AiTM origin assertion must be rejected!")
    except ValueError as exc:
        assert "Origin phishing mismatch" in str(exc)

    # Genuine origin passes cleanly
    good_cd = json.dumps({
        "type": "webauthn.get", "challenge": _b64u(challenge), "origin": "https://corp.lab.internal"
    }).encode()
    good_ad = hashlib.sha256(b"corp.lab.internal").digest() + struct.pack(">BI", 0x05, 2)
    good_sig = sk.sign(good_ad + hashlib.sha256(good_cd).digest(), ec.ECDSA(hashes.SHA256()))
    verify_webauthn_assertion(pk, "corp.lab.internal", "https://corp.lab.internal", challenge, good_cd, good_ad, good_sig)
```

**Verification.** Execute `.venv/bin/pytest -q test_ch09_auth.py` and confirm `2 passed`.

**Edge Cases & Failure Modes.** Notice that `verify_webauthn_assertion` checks `UP` and `UV` flags and `rpIdHash`, yet relies on the caller storing `expected_challenge` as a **single-use nonce** in Redis (with short TTL, e.g., 120 seconds, deleted atomically via `GETDEL`)—forgetting single-use deletion turns any valid assertion into a replay attack!

---

### 9.4.3 MS Exercises & PhD Open Problems

#### MS Applied & Analytical Exercises

1. **GPU Cracking Economics:** Assume an attacker leases 8× RTX 4090 GPUs at $3.20/hr total, achieving $1.2 \times 10^{11}$ `SHA-256` hashes/sec vs. $1.4 \times 10^5$ `bcrypt` (cost 10) hashes/sec vs. $4.0 \times 10^3$ `Argon2id` (64 MiB, t=3) hashes/sec. Calculate the dollar cost and wall-clock time to brute-force a $10^{11}$-candidate cracked-password dictionary against each scheme—first without a server pepper, then with a 256-bit KMS pepper.
2. **Pre-Account-Takeover Threat Audit:** Draw a sequence diagram showing how a victim who signs in with `"Sign in with Google"` loses account control if the app lets an attacker pre-register the victim's email with a password beforehand and merges accounts solely on `email == email`. Specify three invariants that close the bug completely.
3. **Recovery Assurance Design:** Design a helpdesk-free account recovery architecture for a banking app targeting `IAL2 / AAL2` using synced passkeys, hardware backup keys, and an ISO 18013-5 mDL wallet fallback. Identify any remaining social-engineering or SIM-swap weaknesses.

#### PhD Open Research Problems

1. **High-Assurance Decentralized Account Recovery:** Hardware security keys eliminate phishing yet fail catastrophically when a user loses all enrolled tokens simultaneously. How can social/threshold recovery protocols (combining Shamir-shared guardians, passkey backups, and privacy-preserving verifiable credentials) achieve AAL3 resistance against collusion and coercion without centralizing identity custody?
2. **Real-Time Deepfake & Injection-Attack Resistance in Remote Proofing:** Generative AI synthesis models now render convincing live video/audio feeds that defeat legacy liveness detectors in remote IAL2 onboarding. What hardware-rooted cryptographic sensor attestation (C2PA / camera-TEE signatures) and active physical challenge-response protocols can reliably distinguish genuine human presence from virtual-camera injection?
3. **Unlinkable Anonymous Credentials at Web Scale:** Current SD-JWT credentials can leak cross-site correlation via static issuer signatures or public revocation handles. How can fast post-quantum zero-knowledge credential presentations (Chapter 8) integrate seamlessly into WebAuthn/OpenID4VP wallets with sub-100ms mobile verification?

---

## Key Takeaways

- **Never equate authentication with authorization:** Verify *who* the caller is in AuthN middleware, then enforce *what* they can touch per tenant/resource in AuthZ checks.
- **Follow NIST SP 800-63-4 assurance rigor:** Drop 90-day password expiry and arbitrary symbol rules; enforce length, HIBP k-anonymity breached-password checks, and deepfake-resistant proofing.
- **Store passwords with memory-hard `Argon2id` + KMS pepper:** Migrate legacy hashes safely via wrapped offline re-hashing plus transparent login upgrades, and bound input sizes cleanly.
- **Eliminate phishable MFA downgrade paths:** SMS, TOTP, and push notifications collapse against AiTM proxies; deploy origin-bound FIDO2/WebAuthn passkeys (AAL2 synced or AAL3 device-bound) and harden recovery/helpdesk paths to match.
