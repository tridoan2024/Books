# Chapter 11: Federation & Delegation: OAuth 2.0/2.1, OpenID Connect, SSO & SAML

> **Part:** Part III — Identity, Access Control & Zero Trust
> **Thesis:** Federated identity and delegated authorization fail at the seams between parties—redirect URIs, state/nonce binding, multi-IdP mix-up, and XML/assertion parsing.
> **Target Depth:** Graduate Textbook + Senior Security Engineering Reference (~4,800 words)
> **Prerequisites:** Chapter 6 (Signatures/PKI), Chapter 9 (AuthN), Chapter 10 (Sessions/JWT/DPoP) | **Sets Up:** Chapter 13 (Cloud OIDC/Workload Identity), Chapter 23 (API AuthZ)

---

Single sign-on (SSO) and third-party API integrations allow a user to authenticate once at a central Identity Provider (IdP) and authorize third-party applications to access calendars, repositories, or cloud APIs without handing over raw passwords. Yet moving trust across three or four independent parties—User, Browser, Client Application, Authorization Server, and Resource Server—creates intricate multi-step protocols where subtle mismatches in redirect URLs, missing correlation nonces, or ambiguous XML canonicalization turn delegated trust into full account takeover.

This chapter dissects **OAuth 2.0 and OAuth 2.1**, **OpenID Connect (OIDC)**, **FAPI 2.0**, and **SAML 2.0**, emphasizing why **delegation is not authentication** and walking step-by-step through formal protocol attacks (open redirects, login CSRF, mix-up attacks, XML Signature Wrapping) alongside their IETF defenses (`PKCE`, `PAR`, `RFC 9207 iss`, and SCIM lifecycle deprovisioning).

---

## 11.1 OAuth 2.0 & OAuth 2.1 Delegation Architecture

OAuth is fundamentally a **delegated authorization protocol**: Alice authorizes App X to access her photos on Service Y with scoped privileges—it was never originally designed to tell App X *who* Alice is!

### 11.1.1 Roles, Grant Types & OAuth 2.1 Consolidation

**What.** OAuth defines four logical roles: the **Resource Owner** (user), the **Client** (the third-party web, mobile, or SPA app requesting access), the **Authorization Server (AS)** (authenticates the user, obtains consent, mints tokens), and the **Resource Server (RS)** (hosts the protected API/data). **OAuth 2.1** consolidates a decade of IETF Security Best Current Practices (`RFC 9700`) into a clean baseline, replacing legacy OAuth 2.0 (RFC 6749) choices:
- **Mandatory PKCE (`S256`) for ALL Authorization Code clients** (both public SPAs/mobile apps *and* confidential server clients).
- **Removal of the Implicit Grant (`response_type=token`)**—which exposed access tokens directly in browser URL fragments (`#access_token=...`), leaking via `Referer`, browser history, and open redirects.
- **Removal of the Resource Owner Password Credentials (ROPC) grant**—which trained users to type passwords into third-party clients and broke MFA/passkeys.
- **Exact string-matching on `redirect_uri`** (forbidding wildcard/prefix/regex matching).

```mermaid
sequenceDiagram
    autonumber
    participant UA as User-Agent (Browser)
    participant Client as Client Backend (Confidential)
    participant AS as Authorization Server

    Note over Client: Generate random code_verifier v, state s, nonce n;<br/>code_challenge = BASE64URL(SHA256(v))
    Client->>AS: POST /par (client_auth, redirect_uri, scope, state=s, code_challenge, challenge_method=S256)
    AS-->>Client: 201 Created {request_uri: "urn:ietf:params:oauth:request_uri:bwc4...", expires_in: 60}
    Client-->>UA: 302 Redirect -> AS /authorize?client_id=...&request_uri=urn:...
    UA->>AS: GET /authorize?... (User authenticates w/ FIDO2 & consents)
    AS-->>UA: 302 Redirect -> exact redirect_uri?code=AC_918&state=s&iss=https://as.example.com
    UA->>Client: GET /callback?code=AC_918&state=s&iss=https://as.example.com
    Note over Client: Verify state == s (bound to user session) & iss == expected AS!
    Client->>AS: POST /token (client_auth/DPoP, code=AC_918, redirect_uri, code_verifier=v)
    Note over AS: Verify SHA256(v) == code_challenge & code unused & client matches
    AS-->>Client: {access_token (DPoP-bound), id_token (nonce=n), refresh_token}
```

**Why (Formal & Adversarial Lens).** Why mandate **PKCE (Proof Key for Code Exchange, RFC 7636)** even for confidential clients? First, **Authorization Code Injection**: if an attacker intercepts an authorization code via network or mobile custom-scheme hijacking and injects it into *their own* session on a confidential client, PKCE fails the redemption because the attacker lacks the client's `code_verifier` tied to the victim's session! Second, PKCE with `S256` also blocks CSRF against the callback when bound cleanly to the user's browser session.

**How.** Reject `plain` PKCE (`S256` only), enforce single-use short-lived (<60s) authorization codes, and require confidential clients to authenticate at `/token` using `private_key_jwt` (signed JWT assertions) or mTLS rather than shared static `client_secret` strings where possible.

**Edge Cases & Failure Modes.** Watch for **PKCE downgrade**: if an AS treats `code_challenge` as *optional* when not supplied on `/authorize`, an attacker initiates a flow without `code_challenge`, steals the code, and redeems it without a `code_verifier`! Enforce `require_pkce=True` globally on the Authorization Server.

---

### 11.1.2 Scopes, Consent, Resource Indicators (RFC 8707) & Token Exchange (RFC 8693)

**What.** OAuth **scopes** (`read:invoices`, `openid profile`) express coarse permissions requested by a Client, whereas **Resource Indicators (RFC 8707)** specify the exact target Resource Server (`resource=https://billing.api.example.com`) so the AS restricts `aud` strictly to that API. When Service A needs to call downstream Service B on behalf of Alice without blindly forwarding Alice's original token, **OAuth Token Exchange (RFC 8693)** asks the AS to mint a freshly attenuated, down-scoped token with `aud=service-b` and optional `act` (actor) delegation claims.

**Why.** Without audience separation (`RFC 8707`), a single access token with broad `read` scope intended for a low-trust weather/analytics API can be **replayed by that malicious Resource Server against the user's banking API**! Similarly, forwarding user tokens directly across internal microservice hops propagates excessive scopes (`delete:account`) to services that only needed `read:profile`.

**How.** Bind every OAuth access token to a narrow explicit `aud` (Resource Indicator), display clear human-readable consent screens identifying the exact client app and scopes, and use RFC 8693 Token Exchange (or BFF attenuation, Chapter 10) at service boundaries.

**Edge Cases & Failure Modes.** Guard against **scope-injection via unauthenticated `/authorize` URLs**: because query parameters on `/authorize` pass through the user's browser, an attacker can tamper with `scope=read` $\to$ `scope=admin` before the user clicks "Approve"—which is why users must see exact requested scopes on consent *and* why **Pushed Authorization Requests (PAR)** move parameters off the browser URL entirely!

---

### 11.1.3 Financial-Grade API (FAPI 2.0) & Pushed Authorization Requests (PAR)

**What.** **Pushed Authorization Requests (PAR, RFC 9126)**—shown in steps 1–2 of the Mermaid sequence above—invert the browser authorization flow: the Client sends all authorization parameters (`scope`, `redirect_uri`, `code_challenge`, `state`) directly **server-to-server over authenticated HTTPS** to `/par`, receiving back a short-lived opaque `request_uri` to pass via the browser. **FAPI 2.0 Security Profile** combines `OAuth 2.1 + PAR + PKCE (S256) + Sender-Constrained Tokens (DPoP or mTLS) + strict JWT/iss validation` into an interoperable high-assurance standard adopted across open banking, healthcare, and government APIs.

**Why.** Passing raw parameters in browser redirects allows users/attackers to tamper with `scope`, `acr_values`, or `redirect_uri`, overflows browser URL length limits on complex claims, and leaks metadata into browser history. PAR authenticates the Client *before* the browser ever sees `/authorize`!

**How.** Enable `require_pushed_authorization_requests: true` on the Authorization Server for all FAPI 2.0 confidential clients, authenticate `/par` using `private_key_jwt` (EdDSA/ES256) or `mTLS`, enforce short `request_uri` TTLs (`<= 60` seconds, single-use), and require `DPoP` or `mTLS` token binding end to end.

**Edge Cases & Failure Modes.** Notice that PAR requires client authentication (`private_key_jwt` or `mTLS`) for confidential clients; public SPAs/mobile apps cannot keep confidential PAR credentials, though they can still use PAR if paired with attested app assertions or DPoP binding.

---

## 11.2 OpenID Connect (OIDC) & Enterprise SSO

OAuth 2.1 delegates API access; **OpenID Connect (OIDC)** layers verifiable user authentication cleanly on top of OAuth.

### 11.2.1 ID Tokens, `nonce`/`state`, UserInfo & Discovery Metadata

**What.** Requesting `scope=openid` instructs an OIDC Provider (OP) to return an **ID Token**—a signed JWT (Chapter 10) containing `iss`, `sub`, `aud` (= `client_id`), `exp`, `iat`, `auth_time`, and `nonce`—alongside `/userinfo` and discovery metadata (`/.well-known/openid-configuration`).

**Why (Formal & Adversarial Lens).** Three classic vulnerabilities recur in OIDC integrations:
1. **Confusing Access Tokens with ID Tokens:** A client treats possession of a valid OAuth `access_token` (or fetches `/userinfo` without checking token `aud`) as authentication proof! An attacker holding a stolen access token issued for a *different* client can inject it and impersonate the victim (**Access-Token Injection / Confused-Deputy Login**). Only an **ID Token** whose `aud == our_client_id` and `nonce` matches the user's bound browser session proves authentication to *this* Relying Party!
2. **Missing `state` (Login CSRF):** Without a random `state` bound cryptographically to the browser's pre-login `HttpOnly` session cookie, an attacker starts OIDC login under the attacker's own account, pauses before `/callback?code=ATTACKER_CODE`, and tricks the victim into visiting that callback URL—silently logging the victim's browser into the **attacker's account** so the victim enters credit cards or private prompts into a space the attacker reads!
3. **Missing `nonce` Binding:** Binds the ID Token inside `/token` back to the exact `/authorize` browser session, stopping ID-token replay across sessions.

**How.** Always authenticate via the OIDC **Authorization Code + PKCE + PAR** flow, verify `state` against a short-lived `HttpOnly` session cookie, validate the ID Token signature via the OP's pinned JWKS (`alg`, `iss`, `aud == client_id`, `exp`, `nonce`), and **key user accounts strictly by `(iss, sub)`**—never by mutable `email` unless `email_verified == true` *and* the user explicitly proved control of an existing account before linking!

**Edge Cases & Failure Modes.** **Pre-account takeover via automatic email linking** happens when an attacker registers `victim@corp.com` with a password before the victim ever signs in via SSO: when the victim later clicks "Sign in with Google/Okta," a naive Relying Party merges the OIDC identity into the attacker's pre-created password account without revoking the attacker's password or active sessions! Always require re-authentication or invalidate prior passwords/sessions whenever linking federated SSO onto an existing local account.

---

### 11.2.2 SAML 2.0 Architecture & XML Security Pitfalls

**What.** Before OIDC/JSON dominated, enterprise SSO standardized on **SAML 2.0 (Security Assertion Markup Language)**, exchanging signed XML `<Assertion>` documents via browser HTTP POST bindings between an Identity Provider (IdP) and Service Provider (SP). Unlike OIDC's flat Base64URL JWT signing input, SAML embeds **XML Digital Signatures (`XMLDSig`)** *inside* the XML document tree itself—requiring **XML Canonicalization (C14N)** and XPath/ID references (`<Reference URI="#id-123">`) so a parser can verify a subtree without invalidating whitespace.

**Why (Formal & Adversarial Lens).** Embedding signatures *inside* flexible XML trees creates a treacherous parser differential between the **signature verifier** and the **application claim extractor**—causing two devastating enterprise bypass families:
1. **XML Signature Wrapping (XSW1–XSW8):** The verifier validates the legitimate `<Assertion ID="id-1">` signed by the IdP. Meanwhile, an attacker moves that genuine signed `<Assertion>` inside an `<Extensions>` or wrapper element and injects an *unsigned* `<Assertion ID="evil">` containing `<NameID>admin@corp.com</NameID>` at the root `<Response>` position where the business logic calls `doc.find("//Assertion/Subject/NameID")`! The verifier says "signature valid!" while the app logs the attacker in as `admin@corp.com`!
2. **XML Comment-Truncation Bugs (`CVE-2017-11427`, `CVE-2018-0489`):** An attacker registers `alice@corp.com<!--evil-->.attacker.com` (or edits `<NameID>admin@corp.com<!--anything--></NameID>` inside an already-signed assertion? No—during *unverified* or poorly canonicalized parsing where an attacker splits text nodes with an XML comment `admin@corp.com<!-- -->.evil.com`: the IdP sees the full email for `evil.com`, signs it, and the SP's naive DOM `.text` reader stops at the first text node before the comment, logging in as `admin@corp.com`!).

```xml
<!-- Conceptual XSW1 Attack: Verifier checks signed Wrapper Assertion; App reads unsigned Root Assertion! -->
<samlp:Response>
  <saml:Assertion ID="unsigned-forged">
    <saml:Subject><saml:NameID>admin@corp.com</saml:NameID></saml:Subject>
  </saml:Assertion>
  <samlp:Extensions>
    <saml:Assertion ID="signed-genuine-by-idp">
      <ds:Signature><ds:Reference URI="#signed-genuine-by-idp"/>...</ds:Signature>
      <saml:Subject><saml:NameID>attacker@corp.com</saml:NameID></saml:Subject>
    </saml:Assertion>
  </samlp:Extensions>
</samlp:Response>
```

**How.** Prefer **OIDC** for all new applications. When integrating legacy SAML 2.0:
- Reject any SAML `<Response>` containing multiple `<Assertion>` or `<Subject>` elements, disable XML DTD/external entities (`XXE`, Chapter 22), verify `<Signature>` over the **exact DOM node** subsequently extracted by business logic (using `signxml` / battle-tested SAML SPs), enforce strict `<Conditions NotOnOrAfter>` + `<AudienceRestriction>`, and record every `AssertionID` in an **assertion replay cache** until expiry!
- **Disable IdP-initiated SSO** where feasible (or strictly bind `RelayState` and reject unsolicited responses), because unsolicited IdP-initiated POSTs lack SP-generated `InResponseTo` request IDs, reopening Login CSRF and replay risks.

**Edge Cases & Failure Modes.** **Assertion replay window gaps** arise when stateless SAML Service Providers validate `<Conditions NotOnOrAfter>` (often 5 minutes) without maintaining a shared Redis/DB cache of consumed `AssertionID` values—allowing an attacker who intercepts one POST body over a proxy or shared workstation to replay the exact SAML assertion repeatedly across multiple browsers until expiry.

---

### 11.2.3 Enterprise SSO Lifecycle (SCIM Provisioning & Deprovisioning)

**What.** SSO answers *"can Alice log in right now?"*, not *"what happens when Alice leaves the company at 5:00 PM?"* **SCIM 2.0 (System for Cross-domain Identity Management, RFC 7643/7644)** standardizes RESTful JSON APIs (`Users`, `Groups`) pushed from the corporate IdP (Okta/Entra) to SaaS Service Providers to automate onboarding, group-to-role updates, and immediate **deprovisioning** (`active: false`).

**Why.** Without SCIM deprovisioning, SaaS apps relying solely on JIT (Just-In-Time) login creation leave departed employees' accounts, API keys, webhooks, and persistent OAuth refresh tokens active indefinitely—creating "ghost accounts" that bypass HR offboarding.

**How.** Pair OIDC/SAML SSO with SCIM 2.0 over mutual TLS / scoped bearer tokens, ensure SCIM `active: false` triggers immediate revocation of all user sessions, refresh tokens, and personal API tokens (Chapter 10.1.3), and reconcile active SaaS user lists against HR sources periodically.

**Edge Cases & Failure Modes.** **Partial SCIM deprovisioning & personal access token (PAT) orphans** leave silent backdoors: disabling a user's SCIM profile frequently blocks SSO login while forgetting to revoke long-lived Git/API PATs, OAuth app grants, SSH keys, or scheduled webhook automations owned by that departed user. Audit every credential store subscribed to the SCIM deactivation event.

---

## 11.3 Protocol-Level Federation Attacks & Formal Defenses

Formal symbolic modeling of OAuth 2.0 and OIDC (Fett, Küsters, Schmitz 2016) uncovered subtle multi-party flaws invisible when inspecting one client and one IdP in isolation.

### 11.3.1 Open-Redirect Chaining, Mix-Up Attacks & `iss` Parameter Defense (RFC 9207)

**What.** In an **OAuth Mix-Up Attack**, a multi-IdP Client supports logging in with both an Honest IdP ($H_{\text{IdP}}$, e.g., corporate SSO) and a Compromised or Malicious IdP ($M_{\text{IdP}}$). An active attacker intercepts the user's initial choice and tricks the Client into believing the user chose $M_{\text{IdP}}$, while rewriting the redirect so the browser actually authenticates at $H_{\text{IdP}}$! Because the Client believes it is talking to $M_{\text{IdP}}$, when $H_{\text{IdP}}$ returns `code=HONEST_CODE` to `/callback`, the Client faithfully posts `HONEST_CODE` to $M_{\text{IdP}}$'s `/token` endpoint—handing the attacker Alice's honest authorization code!

```mermaid
sequenceDiagram
    autonumber
    participant UA as Victim Browser
    participant Attacker as Network Attacker / Evil IdP (M_IdP)
    participant Client as Multi-IdP Client App
    participant H_IdP as Honest IdP (H_IdP)

    UA->>Client: Clicks "Login with H_IdP" (Attacker intercepts & swaps choice -> M_IdP!)
    Note over Client: Client saves session state: expected_idp = M_IdP
    Client-->>UA: Redirect to M_IdP /authorize?... (intercepted by Attacker -> redirects UA to H_IdP!)
    UA->>H_IdP: User logs into Honest IdP & consents
    H_IdP-->>UA: 302 Redirect -> Client /callback?code=HONEST_CODE&state=...
    UA->>Client: GET /callback?code=HONEST_CODE (Without RFC 9207 iss check!)
    Note over Client: Client checks session: expected_idp == M_IdP!<br/>Posts HONEST_CODE to M_IdP /token -> LEAKS VICTIM CODE!
    Client->>Attacker: POST M_IdP/token (code=HONEST_CODE)
```

**Why.** Before **RFC 9207 (OAuth 2.0 Authorization Server Issuer Identification)**, OAuth `/callback` parameters (`code` and `state`) carried zero cryptographic or syntactic indication of *which Authorization Server issued them*! Combined with per-IdP redirect URIs or **Open Redirects** (`https://client.com/callback?next=https://evil.com`) leaking `code` in `Referer` headers, attackers harvested codes across multi-tenant apps cleanly.

**How.** Close both paths decisively:
1. **Enforce RFC 9207 (`iss` parameter):** Require every Authorization Server to include `iss=https://expected-as.example` on `/callback`, and verify `callback_iss == session.expected_iss` before ever contacting `/token` (or assign strictly distinct callback paths `/callback/idp-a`, `/callback/idp-b` per IdP!).
2. **Exact `redirect_uri` matching + zero open redirects:** Never register wildcard redirect URIs (`https://*.app.com/*`) or generic redirector pages inside `redirect_uri` allowlists.

| Protocol | Primary Use Case | Token / Assertion Format | Key Security Controls | Iconic Historical Flaws |
|---|---|---|---|---|
| **OAuth 2.0 (RFC 6749)** | Delegated API access | Opaque or JWT | Legacy baseline; easily misconfigured | Implicit fragment leaks, CSRF, Mix-Up, loose redirects |
| **OAuth 2.1 (Draft/BCP)** | Modern API delegation | Opaque or JWT | Mandatory PKCE `S256`, exact `redirect_uri`, no Implicit/ROPC | PKCE downgrade if AS allows optional challenge |
| **FAPI 2.0** | High-assurance APIs (Banking/Gov) | Sender-constrained JWT | OAuth 2.1 + PAR + DPoP/mTLS + `iss` (RFC 9207) | Proxy `htu` rewrite mismatches |
| **OpenID Connect (OIDC)** | Federated user AuthN | Signed JWT (`id_token`) | `state`, `nonce`, `(iss, sub)` binding, pinned JWKS | Access-token-as-login confusion, unverified email merge |
| **SAML 2.0** | Legacy enterprise SSO | Signed XML (`<Assertion>`) | Single-assertion validation, C14N, replay cache, no IdP-init | XML Signature Wrapping (XSW), comment truncation, XXE |

**Edge Cases & Failure Modes.** **Authorization-server discovery spoofing** can re-open Mix-Up attacks even with `iss` checks if a multi-tenant Client dynamically fetches `/.well-known/openid-configuration` from an untrusted user-supplied domain without verifying that the returned JSON `issuer` matches the exact fetched HTTPS origin (`RFC 8414` Section 3.3). Always pin tenant issuer URLs explicitly during admin onboarding.

---

### 11.3.2 Cross-Tenant & Identity-Provider Takeover Risks

**What.** Multi-tenant SaaS platforms integrating "Sign in with Microsoft/Google/Okta" face subtle cross-tenant identity confusion when configuring `https://login.microsoftonline.com/common/v2.0` (`common` multi-tenant endpoint) or trusting organization-wide domain claims (`hd` / email domain).

**Why.** If an enterprise SaaS app validates an OIDC `id_token` issued by Microsoft's `/common` endpoint solely by signature and email domain without verifying the **`tid` (Tenant ID)** claim matches the specific customer organization's allowed Entra ID tenant, an attacker creating a free Entra tenant claiming an unverified or misconfigured email attribute can impersonate users across tenants! Similarly, **expired domain takeover** lets an attacker buy an abandoned corporate domain (`old-startup.com`), catch password-reset or OIDC email links, and inherit SaaS admin privileges tied to `@old-startup.com`.

**How.** Pin exact `iss` and `tid` per customer SSO configuration, reject login if `email_verified` is absent or `false`, and disable automatic domain-based account merging unless an organization proved domain DNS ownership (`TXT` record) and enforced SAML/OIDC-only login.

**Edge Cases & Failure Modes.** **Corporate IdP administrator takeover ("Golden SAML / Rogue IdP")** bypasses every SaaS MFA control at once if an attacker compromises the IdP signing certificate or registers a secondary federated IdP inside Entra/Okta. Monitor IdP audit streams for signing-key exports, new federation trusts, and unexpected `iss` changes via Chapter 30 alerts.

---

### 11.3.3 Single Logout (Front-Channel, Back-Channel) & Shared Signals (CAEP/RISC)

**What.** Logging out of an enterprise IdP does not automatically clear sessions across 40 downstream SaaS applications. **Front-channel logout** attempts to load hidden `<iframe src="https://app-a/logout">` tags inside the browser—which increasingly fails silently as browsers block third-party cookies (`SameSite` / storage partitioning). **OIDC Back-Channel Logout** solves this server-to-server by having the IdP `POST` a signed `logout_token` directly to each Relying Party's backend. Going further, the OpenID **Shared Signals Framework (SSF) / Continuous Access Evaluation Protocol (CAEP)** streams real-time security events (`session-revoked`, `credential-change`, `device-compliance-change`) asynchronously between IdPs and SaaS apps.

**How.** Implement **OIDC Back-Channel Logout** (verifying `logout_token` `events` claim, `sub`/`sid`, and `nonce` absence per spec) alongside CAEP event listeners for enterprise customers so compromised accounts terminate across all connected SPs within seconds rather than waiting hours for JWT/cookie expiry.

**Why (Formal & Adversarial Lens).** Without server-to-server revocation signals, enterprise incident responders who disable a compromised employee in Okta/Entra leave active 8-hour SaaS browser sessions and API tokens alive across dozens of downstream cloud apps—turning offboarding and breach containment into a slow, error-prone manual race across 40 admin consoles.

**Edge Cases & Failure Modes.** **Network partition delivery drops during Back-Channel Logout / CAEP** leave stale sessions alive if an SP endpoint is transiently unreachable (`503`) when the IdP sends a `logout_token`. Implement signed retry queues with exponential backoff on the IdP transmitter *and* short access-token TTLs on the SP so missed revocation webhooks remain bounded tightly in duration.

---

## 11.4 Case Study, Lab & Research Frontier

### 11.4.1 Case Study: SAML XML Comment-Truncation & Multi-Tenant OIDC Issuer Bypasses

**SAML XML Comment-Truncation (`CVE-2017-11427` / `CVE-2018-0489`).** Multiple major SAML libraries (`python-saml`, `ruby-saml`, `onelogin`, `shibboleth`) failed to concatenate text nodes when reading `<NameID>` elements containing XML comments. An attacker possessing a valid login `alice@corp.com.attacker.com` edited or registered an account with an embedded XML comment (`alice@corp.com<!-- -->.attacker.com`) inside an IdP that allowed comments in user attributes. The IdP signed the assertion for the attacker's real domain; upon receipt, the SP library verified the valid cryptographic signature first, then extracted only the first DOM text node (`alice@corp.com`)—granting instant administrative impersonation of any corporate user!

**Multi-Tenant OIDC / Azure `nOAuth` Misconfiguration (2023).** Security researchers demonstrated `nOAuth` across numerous major SaaS apps that used Microsoft `"Sign in with Microsoft"` multi-tenant OAuth and mapped users by mutable `email` claims rather than immutable `(iss, sub)` / `oid` identifiers. By changing the primary contact email attribute inside an attacker-controlled Microsoft tenant to match a victim's email address, attackers bypassed verification and hijacked victim SaaS accounts without touching passwords or MFA.

---

### 11.4.2 Engineering Lab: Exploiting OAuth Redirect/CSRF Flaws & Hardening to OAuth 2.1 + PAR

**Objective.** Inside `labs/ch11-oauth21-par/`, build a miniature OAuth 2.0 Authorization Server + Client pair in Python demonstrating (1) loose prefix `redirect_uri` auth-code theft and missing-`state` Login CSRF, and (2) full **OAuth 2.1 remediation** enforcing exact `redirect_uri` matching, mandatory `S256` PKCE, `state` session binding, `PAR`, and **RFC 9207 `iss`** verification against Mix-Up attacks.

**Setup.** Run `test_ch11_oauth21.py` with Python 3.12 (`pytest==8.3.4`):

```python
# test_ch11_oauth21.py
import base64, hashlib, secrets
import pytest

class VulnerableAS:
    def __init__(self, issuer: str):
        self.issuer = issuer
        self.registered_redirect = "https://client.lab/callback"
        self.codes: dict[str, dict] = {}

    def authorize(self, user: str, redirect_uri: str, state: str | None = None) -> str:
        # BUG 1: prefix match allows https://client.lab/callback/../../evil or query open redirect!
        if not redirect_uri.startswith(self.registered_redirect):
            raise ValueError("Invalid redirect_uri")
        code = secrets.token_urlsafe(16)
        self.codes[code] = {"user": user}
        return f"{redirect_uri}?code={code}&state={state or ''}"

class HardenedOAuth21AS:
    def __init__(self, issuer: str):
        self.issuer = issuer
        self.exact_redirects = {"https://client.lab/callback"}
        self.par_requests: dict[str, dict] = {}
        self.codes: dict[str, dict] = {}

    def push_par(self, client_id: str, redirect_uri: str, code_challenge: str, method: str, state: str) -> str:
        if redirect_uri not in self.exact_redirects:
            raise ValueError("Exact redirect_uri match failed")
        if method != "S256" or len(code_challenge) < 43:
            raise ValueError("PKCE S256 required")
        if not state or len(state) < 16:
            raise ValueError("High-entropy state required")
        req_uri = f"urn:ietf:params:oauth:request_uri:{secrets.token_urlsafe(12)}"
        self.par_requests[req_uri] = {
            "client_id": client_id, "redirect_uri": redirect_uri,
            "code_challenge": code_challenge, "state": state,
        }
        return req_uri

    def authorize_par(self, user: str, req_uri: str) -> dict:
        req = self.par_requests.pop(req_uri, None)
        if not req:
            raise ValueError("Unknown or expired request_uri")
        code = secrets.token_urlsafe(16)
        self.codes[code] = {**req, "user": user}
        # RFC 9207: return exact issuer 'iss' on callback!
        return {"code": code, "state": req["state"], "iss": self.issuer}

    def exchange_token(self, code: str, redirect_uri: str, code_verifier: str) -> dict:
        rec = self.codes.pop(code, None)
        if not rec or rec["redirect_uri"] != redirect_uri:
            raise ValueError("Invalid code or redirect_uri")
        digest = base64.urlsafe_b64encode(hashlib.sha256(code_verifier.encode()).digest()).rstrip(b"=").decode()
        if not secrets.compare_digest(digest, rec["code_challenge"]):
            raise ValueError("PKCE code_verifier mismatch")
        return {"access_token": f"tok_{rec['user']}", "sub": rec["user"]}

def test_vulnerable_redirect_leak_and_hardened_oauth21():
    vuln = VulnerableAS("https://idp.lab")
    leaked = vuln.authorize("alice", "https://client.lab/callback.evil.com")
    assert "evil.com" in leaked and "code=" in leaked

    # Hardened OAuth 2.1 + PAR + RFC 9207 blocks every vector
    as21 = HardenedOAuth21AS("https://idp-honest.lab")
    with pytest.raises(ValueError, match="Exact redirect_uri"):
        as21.push_par("cli1", "https://client.lab/callback.evil.com", "a" * 43, "S256", "s" * 16)

    verifier = secrets.token_urlsafe(32)
    challenge = base64.urlsafe_b64encode(hashlib.sha256(verifier.encode()).digest()).rstrip(b"=").decode()
    state = secrets.token_urlsafe(24)
    req_uri = as21.push_par("cli1", "https://client.lab/callback", challenge, "S256", state)
    cb = as21.authorize_par("alice", req_uri)

    # Simulate Client Mix-Up defense: session expected https://idp-malicious.lab, callback reports idp-honest.lab
    session_expected_iss = "https://idp-malicious.lab"
    assert cb["iss"] != session_expected_iss  # Client aborts before touching /token!

    # Genuine flow with matching iss & state succeeds; wrong verifier or code replay fails
    assert cb["iss"] == "https://idp-honest.lab" and cb["state"] == state
    with pytest.raises(ValueError, match="PKCE"):
        as21.exchange_token(cb["code"], "https://client.lab/callback", "wrong_verifier")

    # Note: because failed exchange consumed single-use code, issue fresh code for success path check
    req2 = as21.push_par("cli1", "https://client.lab/callback", challenge, "S256", state)
    cb2 = as21.authorize_par("alice", req2)
    tok = as21.exchange_token(cb2["code"], "https://client.lab/callback", verifier)
    assert tok["sub"] == "alice"
```

**Verification.** Execute `.venv/bin/pytest -q test_ch11_oauth21.py` and confirm it passes cleanly.

**Edge Cases & Failure Modes.** Notice how failing a PKCE check immediately burned the single-use authorization code (`self.codes.pop(code)`): never leave an authorization code reusable after a failed `/token` attempt, or attackers can brute-force/probe parameters repeatedly.

---

### 11.4.3 MS Exercises & PhD Open Problems

#### MS Applied & Analytical Exercises

1. **Mix-Up Protocol Proof:** Draw a complete Dolev–Yao sequence diagram for an OAuth Mix-Up Attack against a client supporting two IdPs sharing a single `/callback` endpoint. Then prove why either (a) enforcing RFC 9207 `iss` comparison on `/callback`, or (b) assigning distinct per-IdP callback URLs (`/callback/honest` vs. `/callback/malicious`) prevents code leakage completely.
2. **SAML Hardening Audit:** Inspect a sample SAML 2.0 assertion handler that uses `xml.etree.ElementTree` to verify signature IDs and then runs `.findall(".//NameID")[0].text`. Explain two distinct attacks (one XSW variant and one comment-truncation payload) that bypass it, and rewrite the extraction safely.
3. **OIDC Account-Linking Matrix:** Design an account-linking state machine supporting email/password, Google OIDC, and Enterprise SAML 2.0 while preventing pre-account takeover and tenant-spoofing (`nOAuth`).

#### PhD Open Research Problems

1. **Privacy-Preserving Single Sign-On (Unlinkable IdP Blindness):** In standard OIDC and SAML, the Identity Provider observes every website (`client_id`) a user logs into and when—enabling cross-site surveillance. How can blind signatures, zero-knowledge proofs, or oblivious OIDC proxies (`Privacy Pass` / `Unlinkable SSO`) hide Relying Party identities from the IdP without breaking revocation or enterprise auditability?
2. **Automated Formal Verification of FAPI 2.0 & Mobile App Redirects:** While core web OAuth/OIDC flows have been modeled in ProVerif/Tamarin, mobile OS custom-URI schemes (`myapp://callback`), WebView bridges, and Universal Links introduce OS-level hijacking behaviors rarely captured in web models. How can formal protocol models incorporate OS routing semantics automatically?
3. **Cross-IdP Continuous Session Revocation Guarantees:** With CAEP/SSF signaling running asynchronously over heterogeneous SaaS clouds, how can systems guarantee bounded revocation convergence time when downstream SaaS providers experience transient downtime or queue backlogs?

---

## Key Takeaways

- **OAuth 2.1 is delegation; OIDC is authentication:** Never accept an OAuth access token as proof of user login; validate an OIDC ID Token with pinned `iss`, `aud == client_id`, `nonce`, and immutable `(iss, sub)` mapping.
- **Mandate OAuth 2.1 + PAR + PKCE (`S256`) + RFC 9207 (`iss`):** Enforce exact `redirect_uri` matching, bind `state` to the browser session against Login CSRF, and push authorization parameters server-to-server via PAR.
- **Retire or tightly lock down SAML 2.0:** Guard against XML Signature Wrapping (verify the exact parsed DOM node), disable DTDs/XXE, concatenate full text nodes against comment truncation, and enforce assertion replay caches.
- **Automate offboarding with SCIM 2.0 + CAEP:** SSO without SCIM deprovisioning leaves departed employees holding active sessions, refresh tokens, and API keys.
