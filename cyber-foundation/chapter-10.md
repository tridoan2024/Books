# Chapter 10: Session Management, Tokens & JWT Design

> **Part:** Part III — Identity, Access Control & Zero Trust
> **Thesis:** Authentication only proves identity for one instant; session and token engineering must preserve that proof continuously without enabling replay, forgery, or silent theft.
> **Target Depth:** Graduate Textbook + Senior Security Engineering Reference (~4,400 words)
> **Prerequisites:** Chapter 5 (AEAD/HMAC), Chapter 6 (Asymmetric Signatures), Chapter 9 (AuthN/Passkeys) | **Sets Up:** Chapter 11 (OAuth/OIDC), Chapter 20 (CSRF/Browser Cookies)

---

Authentication occurs once—at login—producing a credential that represents the user across hundreds or thousands of subsequent HTTP and RPC requests. Because attackers know stealing a live session token bypasses passwords, TOTP, and even hardware FIDO2 keys completely, **session and token hijacking has overtaken raw password cracking as the primary account-takeover vector**.

Engineering durable session planes requires resisting two distinct threats: **cryptographic and parser forgery** (such as broken JWT signature checks where attackers mint arbitrary admin tokens) and **bearer theft** (XSS cookie extraction, infostealer malware harvesting browser profiles, or leaked logs). This chapter contrasts stateful server sessions, self-contained JWTs, and the **Phantom Token / BFF pattern**, catalogs critical JWT implementation attacks, and demonstrates **sender-constrained tokens (`DPoP`, `mTLS`, `DBSC`)** that render stolen tokens cryptographically useless without the client's hardware-protected key.

---

## 10.1 Stateful Session Mechanics & Browser Security

Before reaching for distributed JWTs, engineers should understand why opaque server-side sessions remain the simplest, safest default for traditional web applications.

### 10.1.1 Cryptographic Session IDs, Storage Backends & Entropy

**What.** A **stateful session** stores an **opaque, random Session ID (`sid`)** on the client (typically inside an HTTP cookie) while keeping all user identity, roles, IP/device metadata, and expiration timestamps inside a server-side store (Redis, PostgreSQL, DynamoDB).

**Why (Formal & Adversarial Lens).** Because the Session ID serves directly as a bearer credential, it must carry **$\ge 128$ bits of CSPRNG entropy** (`secrets.token_urlsafe(32)` -> 256 bits) to defeat brute-force guessing across active sessions (`$2^{-128}$` probability per probe). Furthermore, storing raw `sid` strings directly in Redis means an SQL injection read-only leak on a session table—or an internal Redis backup exposure—grants instant session hijack across every active user!

**How.** Store `SHA-256(sid)` as the Redis/DB lookup key rather than the raw `sid` cookie value (just as we hash passwords/API keys at rest!), set strict memory/TTL eviction limits so unauthenticated cookie floods cannot OOM Redis, and never place sequential user IDs, timestamps, or predictable PRNG outputs inside `sid`.

**Edge Cases & Failure Modes.** Avoid creating persistent database session rows on *unauthenticated* landing-page visits: an attacker firing 100,000 `GET /` requests without cookies can trigger **session-store exhaustion DoS**. Issue pre-auth CSRF/anonymous state statelessly or under tight per-IP caps until login succeeds.

---

### 10.1.2 Cookie Hardening (`HttpOnly`, `Secure`, `SameSite`, `__Host-`/`__Secure-`)

**What.** Browser cookies attach automatically to matching HTTP requests (ambient authority, Chapter 3). Five cookie attributes define the browser's exact trust boundary around a session cookie:

```http
Set-Cookie: __Host-sid=9k2v...; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=28800
```

- **`HttpOnly`:** Blocks `document.cookie` JavaScript access—preventing an XSS payload (Chapter 21) from reading and exfiltrating the raw session token (though XSS can still make authenticated `fetch()` calls inside the same origin!).
- **`Secure`:** Restricts transmission strictly to HTTPS origins—blocking plaintext network sniffing or HTTP downgrade injection.
- **`SameSite=Lax` (or `Strict`):** Withholds cookies on cross-site `POST`/XHR/iframe subrequests (`Strict` even withholds on top-level cross-site links, which can break inbound links from emails/SSO), mitigating basic CSRF (Chapter 20 explores `SameSite` edge cases in depth).
- **`__Host-` Prefix:** Enforces browser-level binding that the cookie *must* have `Secure`, `Path=/`, and **no `Domain` attribute**—pinning the cookie strictly to the exact host (`app.example.com`) and stopping **cookie-tossing** attacks from compromised sibling subdomains (`blog.example.com`)!

**Why.** Omitting any single attribute leaves a clean exploit gap: missing `HttpOnly` lets one trivial reflected XSS leak long-lived credentials; setting `Domain=.example.com` lets a static marketing subdomain overwrite `app.example.com`'s session cookie (**session fixation**).

**How.** Configure session middleware once at the framework/BFF layer to emit `__Host-sid` with `Path=/; HttpOnly; Secure; SameSite=Lax` (or `Strict` for internal admin consoles), reject any cookie lacking the `__Host-` prefix on authentication handlers, and enforce an automated CI header check asserting every `Set-Cookie` on `/login` and `/callback` carries all four invariants.

**Edge Cases & Failure Modes.** Even `HttpOnly` + `Secure` + `SameSite=Strict` + `__Host-` cannot protect a cookie if the browser profile on the user's laptop is read by **infostealer malware** (Section 10.3) or if an application leaks cookie headers in verbose `TRACE`/debug responses or error logs!

---

### 10.1.3 Session Fixation, Hijacking, Rotation & Logout Semantics

**What.** Session lifecycles fail most often across state transitions: login, privilege escalation (MFA step-up), password reset, and logout.

**Why.** In **Session Fixation**, an attacker obtains a valid pre-login `sid` from the server, plants it in a victim's browser (via URL query parameter `?JSESSIONID=...` or subdomain cookie tossing), waits for the victim to authenticate under that fixed `sid`, and rides the newly authenticated session effortlessly. Conversely, **incomplete logout / password-reset invalidation** leaves stolen cookies or active mobile sessions valid indefinitely even after a victim suspects compromise and resets their password!

**How.** Enforce four mandatory lifecycle invariants:
1. **Regenerate `sid` on every authentication and privilege-level transition** (login, SSO callback, MFA step-up, `sudo` mode), invalidating the pre-auth `sid` atomically.
2. **Enforce dual timeouts:** a short **idle timeout** (e.g., 30–60 minutes of inactivity) plus a hard **absolute lifetime** (e.g., 8–24 hours for sensitive apps) forcing fresh authentication.
3. **True Server-Side Logout:** Delete `SHA-256(sid)` from Redis/DB on `/logout` *and* clear the browser cookie—never rely on clearing the client cookie alone while leaving the server session alive!
4. **Global Session Revocation on Credential Changes:** Maintain a per-user `revoked_before` epoch (or index active user sessions in a Redis set) so password changes, MFA resets, or admin suspension invalidate *every* active session across all devices immediately.

```mermaid
flowchart LR
    subgraph PatternA["1. Stateful Session (Web App Default)"]
        C1["Browser Cookie (__Host-sid)"] -->|"Opaque 256-bit ID"| API1["App Backend"]
        API1 -->|"Lookup SHA256(sid)"| Redis[("Redis Session Store<br/>Instant Revocation")]
    end

    subgraph PatternB["2. Stateless JWT (Microservice Edge)"]
        C2["Client (Authorization: Bearer JWT)"] -->|"Signed Claims"| GW2["Service B"]
        GW2 -->|"Local Verify via Pinned JWKS<br/>(Hard to revoke early)"| GW2
    end

    subgraph PatternC["3. Phantom Token / BFF (Best of Both Worlds)"]
        C3["Browser (__Host-sid Cookie)"] -->|"Opaque Token"| BFF["BFF / API Gateway"]
        BFF -->|"Exchange / Introspect"| Cache[("Short-TTL Token Cache")]
        BFF -->|"Short-lived Internal JWT"| Svc["Downstream Microservices"]
    end
```

**Edge Cases & Failure Modes.** **Concurrent request race conditions during sliding-window rotation** can falsely log out legitimate users: when a SPA fires five parallel `fetch()` calls just as a rotating session ID updates, requests 2–5 still carry the old `sid`. Maintain a narrow grace window (e.g., 10–15 seconds) for read-only in-flight requests during routine sliding rotation while keeping password-change and logout revocations strictly immediate and atomic.

---

## 10.2 JSON Web Tokens (JWT) & Self-Contained Credentials

Microservice architectures popularized **JWTs (RFC 7519)** so downstream services could verify identity locally using a public key without hitting a central database on every RPC. Unfortunately, JWT's flexible header design introduced a notorious string of cryptographic bypasses.

### 10.2.1 JWS, JWE, Claims (`iss`, `sub`, `aud`, `exp`, `nbf`, `jti`) & Validation Rules

**What.** A signed **JSON Web Signature (JWS, RFC 7515)** consists of three Base64URL-encoded segments separated by dots: `Header.Payload.Signature` (note: JWS provides **integrity and authenticity, NOT confidentiality**—anyone holding the token can decode `Payload` plaintext! Use **JWE, RFC 7516** only when payload claims themselves must be encrypted). Standard registered claims govern verification:
- `iss` (Issuer): Exact URL/ID of the authorization server that minted the token.
- `sub` (Subject): Immutable unique principal ID (never mutable email!).
- `aud` (Audience): Exact target service or API URI authorized to consume this token—critical to stop **confused-deputy cross-service replay**!
- `exp` / `nbf` / `iat`: Expiration, Not-Before, and Issued-At Unix timestamps (allowing bounded clock skew, e.g., $\le 30$ seconds).
- `jti`: Unique token ID used for one-time replay caches or explicit denylist revocation.

**Why (Formal & Adversarial Lens).** Because JWTs are self-contained bearer assertions verified offline without querying the issuer, omitting *any* claim check turns valid tokens minted for one trust context into universal keys elsewhere: omitting `aud` enables cross-service replay, omitting `iss` enables rogue-issuer substitution, and trusting mutable `email` instead of immutable `sub` enables account takeover upon email reassignment.

**How.** Every JWT verifier *must* execute checks in strict order using an **explicitly allowlisted algorithm** pinned from server configuration—never read from the untrusted token header:
1. Reject tokens lacking exactly 3 segments or exceeding size caps (e.g., 8 KB).
2. Pin expected cryptographic algorithms explicitly (`algorithms=["EdDSA", "ES256", "RS256"]`), rejecting symmetric `HS*` when asymmetric keys are expected.
3. Resolve the verification key strictly via trusted local configuration or pinned JWKS matching an allowlisted `kid`.
4. Verify signature first, then enforce `exp`, `nbf`, `iss`, and `aud` strictly (`PyJWT` requires passing `audience=` and `issuer=` explicitly so cross-service tokens fail closed!).

**Edge Cases & Failure Modes.** **Unbounded JWKS cache refresh DoS** occurs when a verifier re-fetches the IdP's `/.well-known/jwks.json` endpoint on *every* unknown `kid` header: an unauthenticated attacker floods the API with random bogus `kid` values, knocking over the IdP or triggering auth timeouts! Rate-limit JWKS cache refreshes (e.g., at most once every 60 seconds) and reject malformed `kid` strings before cache lookup.

---

### 10.2.2 Classic & Subtle JWT Attacks (`alg: none`, RS256/HS256 Confusion, `kid`/`jku`/`x5u` Injection)

**What.** When libraries trust attacker-controlled fields inside the unverified JWT `Header` to decide *how* or *with which key* to verify the signature, attackers forge arbitrary tokens in seconds:

| Attack Vector | Vulnerable Verifier Logic | Exploit Payload / Mechanism | Mandatory Structural Fix |
|---|---|---|---|
| **`alg: none` Bypass** | Library accepts `"alg": "none"` (unsigned JWT spec) alongside `RS256` | Attacker sets `{"alg":"none"}`, edits `"role":"admin"`, strips signature trailing dot (`hdr.payload.`) | Hardcode strict `algorithms=["ES256"]` allowlist on verifier; reject `"none"` unconditionally |
| **`RS256` $\to$ `HS256` Key Confusion** | Server passes its **public** RSA PEM (`pub.pem`) as a generic `key` parameter while trusting `header.alg` | Public key is public! Attacker sets `{"alg":"HS256"}` and computes HMAC-SHA256 using `pub.pem` bytes as the HMAC secret! | Pin asymmetric `algorithms` strictly (`RS256`/`ES256`/`EdDSA`); enforce typed key objects (`RSAPublicKey`) |
| **`kid` Path Traversal / SQLi** | Verifier runs `open(f"/keys/{header['kid']}")` or raw SQL `SELECT key FROM keys WHERE id='{kid}'` | Attacker sets `"kid": "../../dev/null"` (signs HS256 with empty `""` key!) or SQLi `UNION SELECT 'known_secret'` | Validate `kid` via strict `^[A-Za-z0-9_-]{1,64}$` allowlist and look up in an in-memory JWKS map |
| **`jku` / `x5u` / `jwk` Header SSRF** | Verifier fetches JWKS URL directly from `header["jku"]` or embeds inline `header["jwk"]` | Attacker hosts own JWKS on `evil.com/jwks.json` (or triggers SSRF to internal metadata) and signs own admin JWT | **Ignore** `jwk`, `jku`, and `x5u` headers completely; fetch JWKS strictly from hardcoded trusted IdP URL |
| **ECDSA / Blank Signature Quirks** | Broken CVEs (e.g., Java `CVE-2022-21449` "Psychic Signatures") accepted `(r=0, s=0)` | Mathematical zero-check omission validated $(0, 0)$ for *any* message and *any* public key! | Keep runtime/crypto libraries patched; include negative `(r=0, s=0)` signature unit tests |

**Why (Formal & Adversarial Lens).** Notice the overarching violation across all five rows: the verifier executes **unauthenticated, attacker-chosen control logic** (`alg`, `kid`, `jku`) *before* verifying cryptographic authenticity! It is the cryptographic equivalent of `eval()` on untrusted input.

**How.** Hardcode one asymmetric algorithm family (`algorithms=["EdDSA"]` or `["ES256"]`) in shared verification middleware, resolve keys exclusively from a pre-configured trusted JWKS URL (ignoring inline `jwk`, `jku`, and `x5u` headers entirely), validate `kid` syntax strictly before dictionary lookup, and commit automated negative regression tests (`alg:none`, `RS256->HS256`, `(r=0,s=0)`) into CI.

**Edge Cases & Failure Modes.** Even with `PyJWT` or `jose` configured securely, watch for **token substitution across microservices**: if Service A accepts a user's JWT with `aud: "payments-api"` and forwards that exact JWT onward or fails to check `aud`, an attacker can take a valid low-privilege JWT issued for `"analytics-api"` and replay it against `"billing-api"`. Always enforce per-service `aud` pinning or OAuth Token Exchange (`RFC 8693`, Chapter 11).

---

### 10.2.3 Opaque vs. Self-Contained Tokens & Revocation Trade-offs

**What.** Self-contained JWTs trade **instant revocation** for **stateless verification speed**. Once a 1-hour JWT is minted, every microservice verifies it offline—meaning if a user logs out, gets fired, or has a laptop stolen at minute 2, that JWT remains valid for the remaining 58 minutes unless microservices query central state!

**Why.** Attempting to bolt a distributed Redis revocation blacklist onto every microservice reintroduces the exact database hop stateless JWTs sought to avoid—while forcing long-lived JWTs (hours/days) turns every leaked JWT into an unrevocable master key.

**How.** Choose one of two clean architectural patterns:
1. **Short-Lived Access JWT (5 min) + Rotating Refresh Token with Reuse Detection:** Access tokens expire rapidly, while long-lived sessions use stateful **opaque refresh tokens** stored hashed in the Authorization Server DB. Every refresh request rotates `RT_1 -> RT_2` and invalidates `RT_1`. Crucially, if `RT_1` is *ever presented a second time* (**reuse detection**), the server assumes theft and immediately revokes the entire token family!
2. **Phantom Token / Backend-for-Frontend (BFF) Pattern (Recommended for Web SPAs):** The browser never touches a JWT at all! It holds an opaque `__Host-sid` `HttpOnly` cookie bound to a lightweight BFF / API Gateway, which looks up/caches the session and translates it into an internal short-lived JWT (`aud: internal-svc`) across the private mesh (Diagram in Section 10.1.3).

**Edge Cases & Failure Modes.** **False-positive family revocations on unreliable mobile networks** occur with strict single-use rotating refresh tokens: if a phone loses connectivity right after the server rotates `RT_1 -> RT_2` (before the client receives `RT_2`), the client's retry of `RT_1` triggers reuse detection and signs the honest user out. Allow a tiny idempotency retry window (e.g., 5–10 seconds matching the same device/DPoP thumbprint) while revoking the entire family immediately on any replay outside that window or from a different device key.

---

## 10.3 Sender-Constrained Tokens & Replay Defense

If an attacker steals a cookie or bearer JWT via XSS, an accidental log leak, or endpoint infostealer malware, standard bearer tokens offer zero defense: whoever presents the string holds the user's authority.

### 10.3.1 Bearer Token Limitations & Malware/Infostealer Risks

**What.** A **bearer token** works like cash: possession equals authorization regardless of who presents it. Modern commodity **infostealers** (`RedLine`, `Lumma`, `Raccoon`) target browser SQLite cookie databases and local storage directly, harvesting active SSO session cookies (`SID`, `ESTSAUTH`) that bypass FIDO2 MFA completely for the lifetime of the session.

**Why.** Naive workarounds—such as binding sessions strictly to client IP addresses—fail catastrophically in practice because mobile users seamlessly switch Wi-Fi $\leftrightarrow$ 5G cell towers (Chapter 7.2.1), corporate VPNs rotate egress IPs, and multiple tenants share corporate NAT gateways.

**How.** Rather than pinning ephemeral network properties like IP addresses, **sender-constrain** tokens cryptographically to an asymmetric key pair held by the client device or application instance.

**Edge Cases & Failure Modes.** **In-process malware / active browser-session hijacking** still succeeds even against sender-constrained tokens if an attacker holds live code execution *inside* the victim's endpoint browser or OS session—because the attacker can simply invoke the local TPM/DPoP signing API while resident on the infected host. Sender-constraining defeats *offline token exfiltration and replay from attacker infrastructure*, while endpoint EDR and continuous posture checks handle live host compromise.

---

### 10.3.2 Demonstrating Proof-of-Possession (DPoP, RFC 9449) & mTLS-Bound Tokens (RFC 8705)

**What.** Two IETF standards bind OAuth/API access and refresh tokens to client-held private keys:
- **mTLS Certificate-Bound Tokens (RFC 8705):** Ideal for server-to-server workloads (Chapter 7, 13). The Authorization Server binds the client's TLS certificate SHA-256 thumbprint (`cnf: {"x5t#S256": "..."}`) into the token; the Resource Server rejects the token unless the caller terminates TLS using that matching client certificate.
- **Demonstrating Proof-of-Possession (DPoP, RFC 9449):** Built for browser SPAs, mobile apps, and CLI clients that lack mTLS client certs. The client generates an ephemeral ECDSA/Ed25519 key pair (kept non-exportable inside WebCrypto IndexedDB or OS keychain), attaches a short-lived signed **`DPoP` HTTP proof header** (`htm`, `htu`, `jti`, `iat`, `ath`) on every API call, and the Authorization Server binds the public key's JWK thumbprint (`cnf: {"jkt": "..."}`) inside the issued access/refresh token.

```mermaid
sequenceDiagram
    autonumber
    participant Client as Client App (Holds Ephemeral sk_dpop)
    participant AS as Authorization Server
    participant RS as Resource Server (API)

    Client->>AS: POST /token + Header DPoP: Sign_sk(htm=POST, htu=/token, jti, iat)
    Note over AS: Verify DPoP sig & jti uniqueness;<br/>Compute jkt = SHA256(Canonical JWK(pk_dpop))
    AS-->>Client: Access Token (JWT containing claim cnf: {jkt: "..."}) + Refresh Token
    Note over Client: Attacker steals Access Token via network/log leak!<br/>(Attacker lacks non-exportable sk_dpop)
    Client->>RS: GET /api/balance<br/>Authorization: DPoP <access_token><br/>DPoP: Sign_sk(htm=GET, htu=/api/balance, jti, iat, ath=SHA256(access_token))
    Note over RS: 1. Verify Access Token sig/exp/aud<br/>2. Verify DPoP JWT sig with embedded JWK<br/>3. Assert JWK_Thumbprint == token.cnf.jkt<br/>4. Assert htm/htu/ath/iat & single-use jti!
    RS-->>Client: 200 OK (Protected Data)
```

**Why (Formal & Adversarial Lens).** Even if an attacker extracts the `access_token` from a proxy log, browser memory dump, or stolen refresh-token store, they cannot replay it against `RS` without also possessing `sk_dpop` to sign fresh per-request `(htm, htu, ath, jti)` proofs! Notice why `ath` (Access Token Hash) and `htu` (HTTP Target URI) + `htm` (HTTP Method) are mandatory: binding `ath` stops an attacker from pairing a stolen `DPoP` header with a different token, and binding `htm`/`htu` stops replaying a `GET /profile` DPoP proof against `POST /transfer`.

**How.** For browser SPAs using WebCrypto (`extractable: false`), keep `sk_dpop` inside non-exportable `CryptoKey` storage in IndexedDB; on mobile/desktop apps, back keys in Android Keystore / Apple Secure Enclave; and enforce a short `DPoP` `iat` window (e.g., $\pm 60$ seconds) plus a short-TTL Redis `jti` replay cache on high-value APIs (FAPI 2.0 mandates DPoP or mTLS, Chapter 11).

**Edge Cases & Failure Modes.** Watch for two subtleties: (1) **XSS inside the browser origin** can still invoke WebCrypto `sign()` on behalf of the attacker while the tab stays open (which is why BFF + `HttpOnly` cookies remain superior to browser-held tokens for classic web apps!); (2) **Reverse-proxy URL rewriting** can cause `htu` mismatches between what the client signed (`https://api.example.com/v1/orders`) and what the backend sees behind TLS termination (`http://127.0.0.1:8080/orders`)—canonicalize public `htu` explicitly at the edge PEP!

---

### 10.3.3 Device-Bound Session Credentials (DBSC) & Continuous Session Evaluation

**What.** To defeat commodity infostealer cookie theft on desktop browsers, modern platforms (Chrome **Device Bound Session Credentials — DBSC**, Windows TPM-bound PRT, macOS Platform SSO) bind browser cookie refreshes directly to a **TPM / Secure Enclave hardware key**: the long-lived session stays bound in hardware while short-lived (e.g., 5–10 minute) `HttpOnly` session cookies rotate automatically in the background only when the browser proves possession of the TPM key.

**Why.** Infostealers run in user space and copy `Cookies` SQLite files off disk (`~/Library/...` or `%LocalAppData%`) to replay them from an attacker's cloud VM hours later. Because a TPM key cannot be exported off the victim's silicon, the stolen cookie expires within minutes and refuses to refresh on the attacker's machine!

**How.** Pair DBSC/hardware-bound sessions with **Continuous Access Evaluation (CAE / CAEP, Chapter 11)** so IdP signals—user disabled, password reset, sudden device-compliance failure—propagate immediately to terminate active sessions rather than waiting for cookie TTL expiry.

**Edge Cases & Failure Modes.** **Graceful fallback for non-DBSC browsers and headless clients** must be engineered carefully: if an IdP forces DBSC strictly without differentiating managed browsers from CLI/API clients, developer automation breaks—yet silently allowing unrestricted long-lived bearer cookies on legacy User-Agent strings lets infostealers spoof an older User-Agent to bypass DBSC! Enforce shorter session lifetimes and stricter step-up policies on sessions lacking hardware binding.

---

## 10.4 Case Study, Lab & Research Frontier

### 10.4.1 Case Study: Infostealer Session-Cookie Hijacking & Production JWT Key-Confusion CVEs

**Infostealer Session Hijacking (2023–2025 Enterprise Breaches).** Multiple high-profile cloud data breaches traced back not to missing MFA, but to employees logging into corporate SSO on unmanaged or dual-use endpoints infected with commodity infostealers. Attackers bought stolen browser session logs on underground markets for tens of dollars, imported the valid session cookies into an automated browser, and walked directly into cloud consoles and source repositories—proving why bearer cookies without hardware binding (`DBSC`) or short idle bounds create an unguarded single point of compromise.

**JWT Key-Confusion & `kid` Traversal CVEs.** Numerous production CVEs across Node, Go, Python, and Java authentication gateways stemmed from calling `jwt.decode(token, public_key)` without disabling symmetric `HS256` fallback. In several incidents, a 3-line wrapper exposed the IdP's public X.509 PEM string from `/.well-known/jwks.json`; attackers signed `{"sub": "admin", "role": "superuser"}` with `HS256` using the public PEM bytes as the HMAC secret and gained instant full administrative API access without touching a single password.

---

### 10.4.2 Engineering Lab: Breaking a Vulnerable JWT Verifier & Upgrading to DPoP

**Objective.** Inside `labs/ch10-jwt-dpop/`, (1) exploit a deliberately vulnerable `RS256` JWT verifier via `alg: none` and `RS256 -> HS256` public-key confusion, (2) fix the verifier with strict `algorithms=["RS256"]` pinning and `iss`/`aud` enforcement, and (3) implement and verify an **RFC 9449 DPoP** sender-constrained token check that rejects stolen-token replay without the ephemeral client private key.

**Setup.** Using Python 3.12 (`pyjwt==2.10.1`, `cryptography==44.0.0`, `pytest==8.3.4`):

```python
# ch10_jwt_dpop_lab.py
import base64, hashlib, json, time, uuid
import jwt
from cryptography.hazmat.primitives import serialization
from cryptography.hazmat.primitives.asymmetric import ec, rsa

# Generate server RSA keypair (for RS256 access tokens)
RSA_PRIV = rsa.generate_private_key(public_exponent=65537, key_size=2048)
RSA_PUB_PEM = RSA_PRIV.public_key().public_bytes(
    serialization.Encoding.PEM, serialization.PublicFormat.SubjectPublicKeyInfo
)

def b64u(data: bytes) -> str:
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode()

def jwk_thumbprint_ec(pub: ec.EllipticCurvePublicKey) -> str:
    """RFC 7638 JWK Thumbprint for P-256 EC public key."""
    nums = pub.public_numbers()
    jwk_canon = json.dumps({
        "crv": "P-256",
        "kty": "EC",
        "x": b64u(nums.x.to_bytes(32, "big")),
        "y": b64u(nums.y.to_bytes(32, "big")),
    }, separators=(",", ":"), sort_keys=True).encode()
    return b64u(hashlib.sha256(jwk_canon).digest())

def vulnerable_verify_jwt(token: str, public_pem: bytes) -> dict:
    """VULNERABLE: trusts header alg! Allows alg=none or HS256 with public_pem."""
    header = jwt.get_unverified_header(token)
    alg = header.get("alg")
    if alg == "none":
        payload_b64 = token.split(".")[1]
        padded = payload_b64 + "=" * (-len(payload_b64) % 4)
        return json.loads(base64.urlsafe_b64decode(padded))
    # Even worse: passing raw bytes + trusting untrusted header['alg']!
    return jwt.decode(token, public_pem, algorithms=[alg], options={"verify_aud": False})

def hardened_verify_dpop_request(
    access_token: str,
    dpop_proof: str,
    http_method: str,
    http_url: str,
    seen_jtis: set[str],
) -> dict:
    # 1. Verify RS256 access token strictly (pinned algorithm, issuer, audience)
    claims = jwt.decode(
        access_token,
        RSA_PRIV.public_key(),
        algorithms=["RS256"],
        issuer="https://auth.lab.internal",
        audience="https://api.lab.internal",
    )
    expected_jkt = claims.get("cnf", {}).get("jkt")
    if not expected_jkt:
        raise ValueError("Access token missing cnf.jkt sender binding")

    # 2. Extract embedded JWK from DPoP header and verify ES256 proof signature
    dpop_hdr = jwt.get_unverified_header(dpop_proof)
    if dpop_hdr.get("typ") != "dpop+jwt" or dpop_hdr.get("alg") != "ES256" or "jwk" not in dpop_hdr:
        raise ValueError("Invalid DPoP header")
    dpop_pub = jwt.algorithms.ECAlgorithm.from_jwk(json.dumps(dpop_hdr["jwk"]))
    dpop_claims = jwt.decode(dpop_proof, dpop_pub, algorithms=["ES256"])

    # 3. Verify thumbprint, method, URL, access-token hash (ath), freshness & jti replay!
    if jwk_thumbprint_ec(dpop_pub) != expected_jkt:
        raise ValueError("DPoP key thumbprint mismatch (stolen token replay blocked!)")
    if dpop_claims.get("htm") != http_method or dpop_claims.get("htu") != http_url:
        raise ValueError("DPoP htm/htu mismatch")
    expected_ath = b64u(hashlib.sha256(access_token.encode()).digest())
    if dpop_claims.get("ath") != expected_ath:
        raise ValueError("DPoP ath hash mismatch")
    if abs(time.time() - int(dpop_claims.get("iat", 0))) > 60:
        raise ValueError("Stale DPoP proof")
    jti = dpop_claims.get("jti")
    if not jti or jti in seen_jtis:
        raise ValueError("DPoP jti replay detected")
    seen_jtis.add(jti)
    return claims
```

Now write `test_ch10_jwt_dpop.py` proving both the legacy exploits and DPoP sender-constraint defenses:

```python
# test_ch10_jwt_dpop.py
import base64, hashlib, hmac, json, time, uuid
import jwt, pytest
from cryptography.hazmat.primitives.asymmetric import ec
from ch10_jwt_dpop_lab import (
    RSA_PRIV, RSA_PUB_PEM, b64u, jwk_thumbprint_ec,
    vulnerable_verify_jwt, hardened_verify_dpop_request
)

def test_exploits_against_vulnerable_verifier():
    # 1. alg:none forgery
    hdr = b64u(json.dumps({"alg": "none", "typ": "JWT"}).encode())
    pay = b64u(json.dumps({"sub": "attacker", "role": "admin"}).encode())
    forged_none = f"{hdr}.{pay}."
    assert vulnerable_verify_jwt(forged_none, RSA_PUB_PEM)["role"] == "admin"

    # 2. RS256 -> HS256 public-key confusion (manual raw HMAC signing with RSA_PUB_PEM bytes)
    hs_hdr = b64u(json.dumps({"alg": "HS256", "typ": "JWT"}).encode())
    signing_input = f"{hs_hdr}.{pay}".encode()
    mac = b64u(hmac.new(RSA_PUB_PEM, signing_input, hashlib.sha256).digest())
    forged_hs = f"{hs_hdr}.{pay}.{mac}"
    assert vulnerable_verify_jwt(forged_hs, RSA_PUB_PEM)["role"] == "admin"

def test_hardened_dpop_blocks_stolen_token_and_replay():
    client_sk = ec.generate_private_key(ec.SECP256R1())
    client_pub = client_sk.public_key()
    nums = client_pub.public_numbers()
    client_jwk = {
        "kty": "EC", "crv": "P-256",
        "x": b64u(nums.x.to_bytes(32, "big")),
        "y": b64u(nums.y.to_bytes(32, "big")),
    }
    now = int(time.time())
    access_tok = jwt.encode({
        "iss": "https://auth.lab.internal",
        "aud": "https://api.lab.internal",
        "sub": "usr_alice",
        "exp": now + 300,
        "cnf": {"jkt": jwk_thumbprint_ec(client_pub)},
    }, RSA_PRIV, algorithm="RS256")

    def make_dpop(sk, jwk_dict, method, url, tok):
        return jwt.encode({
            "jti": str(uuid.uuid4()),
            "htm": method,
            "htu": url,
            "iat": int(time.time()),
            "ath": b64u(hashlib.sha256(tok.encode()).digest()),
        }, sk, algorithm="ES256", headers={"typ": "dpop+jwt", "jwk": jwk_dict})

    seen = set()
    url = "https://api.lab.internal/v1/ledger"
    proof = make_dpop(client_sk, client_jwk, "GET", url, access_tok)

    # Genuine client succeeds
    claims = hardened_verify_dpop_request(access_tok, proof, "GET", url, seen)
    assert claims["sub"] == "usr_alice"

    # Replaying exact same DPoP proof fails (jti replay)
    with pytest.raises(ValueError, match="replay"):
        hardened_verify_dpop_request(access_tok, proof, "GET", url, seen)

    # Attacker steals access_tok and signs DPoP with attacker's own key -> FAILS!
    evil_sk = ec.generate_private_key(ec.SECP256R1())
    evil_nums = evil_sk.public_key().public_numbers()
    evil_jwk = {
        "kty": "EC", "crv": "P-256",
        "x": b64u(evil_nums.x.to_bytes(32, "big")),
        "y": b64u(evil_nums.y.to_bytes(32, "big")),
    }
    evil_proof = make_dpop(evil_sk, evil_jwk, "GET", url, access_tok)
    with pytest.raises(ValueError, match="thumbprint mismatch"):
        hardened_verify_dpop_request(access_tok, evil_proof, "GET", url, seen)
```

**Verification.** Run `.venv/bin/pytest -q test_ch10_jwt_dpop.py` and confirm `2 passed`. Note how modern `PyJWT` itself actually rejects raw PEM bytes in `HMACAlgorithm.prepare_key` by default—one reason why relying on maintained libraries and running negative regression tests matters so much!

**Edge Cases & Failure Modes.** In production, `seen_jtis` must be backed by a distributed cache (Redis `SET key 1 EX 120 NX`) across all API pods rather than an in-memory Python `set()`; otherwise an attacker can replay a single DPoP proof simultaneously across $K$ backend replicas!

---

### 10.4.3 MS Exercises & PhD Open Problems

#### MS Applied & Analytical Exercises

1. **Refresh-Token Rotation & Reuse State Machine:** Design a PostgreSQL schema and state transition diagram for rotating opaque refresh tokens (`family_id`, `token_hash`, `parent_hash`, `status: active | rotated | revoked`). Trace what happens under (a) normal client refresh, (b) benign duplicate mobile retry within a 3-second grace window, and (c) stolen refresh token replay 10 minutes later.
2. **Cookie vs. LocalStorage Trade-Off Matrix:** A fintech startup debates storing access tokens in `localStorage` for a React SPA versus using a BFF holding `__Host-` `HttpOnly` cookies. Compare both designs against XSS exfiltration, CSRF, subdomain cookie tossing, and infostealer malware.
3. **DPoP Proxy Canonicalization Bug:** Suppose an API gateway terminates TLS for `https://api.example.com/orders` and forwards plaintext `http://orders-svc:8080/v2/orders` internally. Explain why verifying `htu` inside `orders-svc` rejects legitimate clients and propose a tamper-proof way to preserve `htu` validation.

#### PhD Open Research Problems

1. **Sub-Second Global Token Revocation Without Central Bottlenecks:** Stateless short-lived tokens force a trade-off between revocation latency (5–15 min exposure) and central lookup bottlenecks. How can edge POP architectures combine compact cryptographic revocation filters (CRLite-style Bloom cascades), causal consistency tokens, and CAEP push channels to guarantee sub-second global revocation under partial network partitions?
2. **Hardware-Bound Sessions Against In-Memory Browser Compromise:** While DBSC stops offline disk-copied cookie theft by infostealers, malware injected *into* the live browser process can still invoke authenticated tabs directly. How can OS process isolation and capability-scoped WebCrypto contexts bound user intent (secure attention sequences) cleanly without degrading web ergonomics?
3. **Formal Equivalence Checking for Distributed Token Introspection:** Multi-cloud applications mix BFF opaque cookies, internal JWTs, DPoP proofs, and mTLS SVIDs across hops. How can formal protocol models verify that translating credentials at gateway hops never widens scopes, drops sender constraints, or strips revocation epochs?

---

## Key Takeaways

- **Prefer stateful `__Host-` `HttpOnly` cookies (or BFF/Phantom Tokens) for browser apps:** Never store long-lived bearer tokens in `localStorage`, and rotate Session IDs on every login or privilege elevation.
- **Store opaque Session IDs and Refresh Tokens hashed:** Hashing lookup keys with `SHA-256` ensures read-only database/Redis leaks do not expose active sessions.
- **Pin JWT verification parameters server-side:** Hardcode allowed asymmetric `algorithms`, ignore `jwk`/`jku`/`x5u` headers, validate `kid` strictly, and enforce `iss`, `aud`, `exp`, and `nbf`.
- **Use rotating Refresh Tokens with reuse detection:** Automatically revoke entire session families whenever an already-rotated refresh token is re-presented.
- **Close the bearer-token gap with sender constraints:** Deploy `DPoP` (RFC 9449), `mTLS` (RFC 8705), and browser `DBSC` so stolen tokens cannot be replayed off-device.
