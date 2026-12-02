# Chapter 20: Web Security Model & Browser Boundary Attacks

> **Part:** Part V — Application, Web & API Security
> **Thesis:** The web browser is an adversarial multi-principal operating system; web boundary vulnerabilities arise whenever servers misconfigure origin policies, rely on ambient cookies, or disagree with proxies on HTTP framing.
> **Target Depth:** Graduate Textbook + Senior Security Engineering Reference (~4,600 words)
> **Prerequisites:** Chapter 7 (TLS 1.3), Chapter 10 (Cookies & Sessions) | **Sets Up:** Chapter 21 (XSS/CSP), Chapter 22 (SSRF/Parsing)

---

Every time a user opens two browser tabs—one logged into their corporate bank and another visiting an arbitrary blog or ad-tech script—the browser runs untrusted JavaScript from both origins simultaneously inside the same machine. Unlike desktop OS sandboxes that isolate mutually distrusting apps behind separate UIDs and filesystems, the web platform isolates mutually distrusting origins through a delicate web of policies: the **Same-Origin Policy (SOP)**, **CORS**, **Fetch Metadata**, **COOP/COEP**, and HTTP request framing across CDNs and reverse proxies.

When developers poke holes in CORS without understanding credentialed preflights, rely blindly on `SameSite` cookies against subdomain/GET CSRF, or chain reverse proxies that parse `Content-Length` and `Transfer-Encoding` differently from backend servers, attackers cross origin boundaries cleanly without ever finding a memory corruption or SQL injection bug. This chapter dissects browser isolation invariants, modern CSRF/XS-Leak defenses, and HTTP request smuggling and cache poisoning at the raw wire level.

---

## 20.1 Browser Security Model & Origin Isolation

### 20.1.1 Same-Origin Policy (SOP), Sites vs. Origins & Site Isolation

**What.** The **Same-Origin Policy (SOP)** is the browser's foundational security boundary. An **origin** is the exact tuple `(scheme, host, port)`—for example, `https://app.example.com:443`. Under SOP, two pages share an origin *only* if all three components match identically (`http://app.example.com` vs. `https://app.example.com` are cross-origin; `api.example.com` vs. `app.example.com` are cross-origin). Crucially, the web platform distinguishes **Site** from **Origin**: a **Site** is `(scheme, eTLD+1)` computed against the Public Suffix List—so `a.example.com` and `b.example.com` are **same-site, cross-origin**, whereas `a.github.io` and `b.github.io` are **cross-site** because `github.io` is listed as a public suffix.

**Why (Formal & Adversarial Lens).** Engineers often assume SOP blocks all cross-origin traffic; in reality, SOP separates **cross-origin writes and embeddings** (generally permitted for backward compatibility: `<form>` POSTs, `<img>`, `<script>`, `<iframe>`) from **cross-origin reads** (reading HTTP response bodies, DOM nodes, or `localStorage`, which SOP forbids by default). That asymmetry explains why CSRF exists (cross-origin writes execute with ambient cookies) and why CORS exists (selectively relaxing cross-origin reads). Meanwhile, **Site Isolation** (Chrome/Edge Site Isolation and Firefox Fission) binds cross-site documents into separate OS renderer processes enforced by the browser kernel's **ORB / CORB** filters so a compromised renderer or Spectre side-channel gadget (Chapter 16) in `evil.com`'s tab cannot read `bank.com`'s memory from a shared address space.

**How.** Isolate untrusted user-uploaded HTML, SVGs, Markdown previews, or third-party marketplace widgets onto a **distinct separate registrable site** (for example, `*.usercontent-sandbox.net`, never a path or sibling subdomain under `app.example.com`) so even full JavaScript execution inside user content remains isolated from the primary application's origin, cookie jar, and same-site boundary. Where full cross-origin process isolation is required between subdomains of the same site (for example, `tenant-a.saas.example` vs. `tenant-b.saas.example`), send the `Origin-Agent-Cluster: ?1` HTTP header and register tenant wildcard domains on the Public Suffix List when feasible.

**Edge Cases & Failure Modes.** Legacy browser features weaken SOP subtly: **cookies are scoped by domain and path, not port or scheme** unless hardened with the `__Host-` prefix (Chapter 10.1.3), meaning a compromised `http://dev.example.com` service can plant cookie-tossing values read by `https://app.example.com`. Similarly, **`window.postMessage(data, targetOrigin)`** is an intentional cross-origin bridge; passing `"*"` as `targetOrigin` leaks sensitive tokens to any framing site, while omitting `if (event.origin !== "https://trusted.example") return;` in a `message` listener lets any page inject arbitrary commands or DOM XSS payloads across the origin boundary.

---

### 20.1.2 Cross-Origin Resource Sharing (CORS) Mechanics & Misconfigurations

**What.** **CORS (Fetch Standard)** enables servers to opt specific external origins into reading responses across SOP boundaries via `Access-Control-Allow-Origin` (`ACAO`) and `Access-Control-Allow-Credentials` (`ACAC`) HTTP headers. Simple `GET`/`POST` requests with standard headers dispatch directly; state-changing or custom-header requests (`PUT`, `DELETE`, `Content-Type: application/json`, `Authorization`) trigger a browser **Preflight `OPTIONS`** check first.

```mermaid
sequenceDiagram
    autonumber
    participant Evil as Evil Page (https://evil.com)
    participant Browser as Browser SOP / Fetch Engine
    participant API as Target API (https://api.bank.com)

    Evil->>Browser: fetch("https://api.bank.com/v1/keys", {credentials:"include", headers:{"X-Req":"1"}})
    Browser->>API: OPTIONS /v1/keys<br/>Origin: https://evil.com<br/>Access-Control-Request-Headers: X-Req
    Note over API: Checks Origin against EXACT static allowlist<br/>(Never reflect Origin header blindly)
    API-->>Browser: 204 No Content (No ACAO for evil.com)
    Browser--xEvil: CORS Policy Error (Response body & preflighted write blocked)
```

**Why (Formal & Adversarial Lens).** Three devastating CORS misconfigurations recur constantly in production APIs:
1. **Blind `Origin` Reflection with Credentials:** Middleware written as `res.set("Access-Control-Allow-Origin", req.headers.origin); res.set("Access-Control-Allow-Credentials", "true");` lets any website on the internet issue credentialed `fetch()` calls carrying the victim's cookies and **read back private API responses**. Browsers intentionally forbid `ACAO: *` combined with `ACAC: true`, which is precisely why dynamic origin reflection bypasses the browser's built-in safeguard.
2. **Trusting the `"null"` Origin:** Sandboxed iframes (`<iframe sandbox="allow-scripts">`), `data:` URLs, and cross-origin redirects send `Origin: null`; adding `"null"` to a CORS allowlist allows any attacker page to embed a sandboxed iframe and exfiltrate credentialed responses.
3. **Flawed Regex / Prefix / Suffix Matching:** Checking `origin.endswith("bank.com")` accepts `https://evilbank.com`; checking `origin.startswith("https://bank.com")` accepts `https://bank.com.evil.com`; unescaped dots in `^https://.*\.bank\.com$` accept `https://evilXbank.com`.

**How.** Maintain a strict set of exact canonical origin strings (`ALLOWED_ORIGINS = {"https://app.bank.com", "https://admin.bank.com"}`), verify exact membership (`origin in ALLOWED_ORIGINS`), return `Vary: Origin` so shared CDNs never serve one origin's CORS headers to another, bound `Access-Control-Max-Age` conservatively (e.g., 600 seconds), and omit `ACAC: true` unless cross-origin cookies or ambient HTTP credentials are genuinely required.

**Edge Cases & Failure Modes.** A pervasive misconception is that CORS protects against **non-browser clients** or **simple cross-origin writes**. Tools like `curl` or server-side scripts ignore CORS entirely (CORS is enforced strictly by browsers), and browser **simple requests** (`POST` with `application/x-www-form-urlencoded`, `multipart/form-data`, or `text/plain`) execute on the server *without* a preflight `OPTIONS` check—meaning a misconfigured CORS response hides only the *readback*, not the *state mutation*. Furthermore, allowing `http://` staging origins inside a production CORS allowlist lets an on-path network attacker inject JavaScript into the plaintext HTTP subdomain and pivot into the HTTPS production API.

---

### 20.1.3 Cross-Origin Isolation (COOP, COEP, CORP) & Fetch Metadata

**What.** Modern browsers expose four declarative defense-in-depth headers beyond CORS:
- **`Cross-Origin-Resource-Policy (CORP: same-site | same-origin)`:** Prevents third-party sites from embedding your scripts, images, or JSON responses via `<script>`/`<img>` tags (blocking Spectre/XS-Leak reads inside shared processes).
- **`Cross-Origin-Opener-Policy (COOP: same-origin)`:** Severs `window.opener` references when another site opens your page via `window.open()`, defeating cross-origin opener hijacking/XS-Leaks.
- **`Cross-Origin-Embedder-Policy (COEP: require-corp)`:** Required alongside `COOP: same-origin` to unlock `SharedArrayBuffer` safely.
- **Fetch Metadata (`Sec-Fetch-Site`, `Sec-Fetch-Mode`, `Sec-Fetch-Dest`):** Forbidden request headers (unspoofable by client JavaScript) informing the server whether a request originated `same-origin`, `same-site`, `cross-site`, or `none` (user typed URL or bookmark), and whether it is a top-level `navigate`, `cors`, or `no-cors` subresource fetch.

**Why (Formal & Adversarial Lens).** Prior to Fetch Metadata and COOP/COEP, a server receiving a `GET /api/invoices/42` request carrying a valid session cookie had no reliable way to tell whether the browser was loading the invoice inside the legitimate application UI, embedding it as an `<img src>` probe on `evil.com` for an XS-Leak, or pulling it into a shared renderer process vulnerable to Spectre. Cross-origin isolation shifts enforcement from brittle referrer checks (frequently stripped by privacy policies) to deterministic browser-asserted provenance headers.

**How.** Deploy a stateless **Resource Isolation Policy** at edge middleware inspecting `Sec-Fetch-Site`: allow `same-origin` and `none`; allow `cross-site` strictly when `Sec-Fetch-Mode == "navigate"`, `method == "GET"`, and `Sec-Fetch-Dest` is not `"object"`/`"embed"` (preserving inbound links and SSO redirects), or on explicitly allowlisted public API/webhook paths; reject everything else with HTTP `403`. Pair this with `Cross-Origin-Resource-Policy: same-origin` on sensitive endpoints and `Cross-Origin-Opener-Policy: same-origin` on authenticated HTML pages.

**Edge Cases & Failure Modes.** Deploying `COEP: require-corp` unconditionally breaks third-party embeds (payment iframes, analytics scripts, OAuth pop-ups, CDN images) that omit `CORP: cross-origin` or CORS headers—use `COEP: credentialless` where supported or scope strict `COOP+COEP` to routes that genuinely require `SharedArrayBuffer` / high-resolution timers. On OAuth/SSO callback flows that rely on `window.opener` pop-up communication, `COOP: same-origin` severs the pop-up handle; use **`COOP: same-origin-allow-popups`** only on the sign-in flow or switch to full-page OAuth 2.1 redirects (Chapter 11).

---

## 20.2 Cross-Site Request Forgery (CSRF) & UI Redressing

### 20.2.1 CSRF Mechanics & Modern Defenses (SameSite, Anti-CSRF Tokens, Fetch Metadata)

**What.** **Cross-Site Request Forgery (CSRF)** abuses the browser's **ambient cookie authority**: if Alice is logged into `bank.com` via a session cookie, visiting `evil.com` can submit a hidden HTML `<form method="POST" action="https://bank.com/transfer">` automatically via JavaScript, causing the browser to attach Alice's `bank.com` session cookie and execute an unauthorized transfer.

**Why (Formal & Adversarial Lens).** Why is relying *solely* on **`SameSite=Lax`** cookies dangerous? Three concrete bypasses break `SameSite=Lax`-only architectures:
1. **Same-Site Subdomain Pivots:** As defined in Section 20.1.1, `SameSite` checks *site* (`eTLD+1`), not *origin*. A takeover or XSS on `staging.example.com` or `blog.example.com` issues **same-site** requests that still attach `SameSite=Strict` cookies to `app.example.com`.
2. **GET State Mutations & Method Override:** `SameSite=Lax` intentionally sends cookies on top-level `GET` navigations (for example, `window.location = "https://bank.com/delete?confirm=1"` or `GET /oauth/authorize`) so inbound links keep working—turning any state-changing `GET` route, or any framework supporting `?_method=POST` query overrides, into a trivial CSRF.
3. **2-Minute Lax+POST Cookie Grace Window:** Chromium browsers grant cookies set *without* an explicit `SameSite` attribute a 120-second `Lax+POST` grace window for legacy SSO compatibility, permitting cross-site `POST` CSRF immediately after login or session refresh.

| CSRF Defense Mechanism | Stateless vs. Stateful | Survives Compromised Sibling Subdomain? | Survives `GET` State-Change Bug? | Production Engineering Role |
|---|---|---|---|---|
| **`SameSite=Lax/Strict` Cookie** | Stateless (Browser) | **No** (same-site cookies still attach) | **No** (`Lax` sends on top-level `GET`) | Mandatory baseline cookie attribute, never sole defense |
| **Fetch Metadata (`Sec-Fetch-Site`)** | Stateless (Server check) | **Yes** when rejecting `same-site` (accepting only `same-origin`) | **Yes** (blocks `cross-site` subresources/navs when enforced) | Zero-state server-side defense-in-depth filter |
| **Synchronizer CSRF Token** | Stateful (Session-bound CSPRNG / HMAC) | **Yes** (if scoped per-origin & non-readable) | **Yes** (if required on mutations) | Gold standard for classic server-rendered HTML forms |
| **Custom Header / Bearer Auth** | Stateless (`Authorization: Bearer` / `X-CSRF`) | **Yes** (unless CORS misconfigured) | **Yes** (browser forms cannot set custom headers) | Cleanest default for JSON SPAs (`Content-Type: application/json` + CORS) |

**How.** Layer defenses rather than betting on a single flag: (1) enforce zero state mutations on `GET` and disable HTTP method-override query parameters; (2) set explicit `SameSite=Lax` (or `Strict`) + `__Host-` on session cookies; (3) require **Fetch Metadata (`Sec-Fetch-Site` accepting only `same-origin` or `none`)** *plus* either a **Synchronizer Anti-CSRF Token** (HMAC-bound to the session ID with constant-time verification for HTML forms) or a strict non-simple JSON API contract (`Content-Type: application/json`, verified strictly on the server so `text/plain` form posts are rejected) paired with an exact CORS allowlist.

**Edge Cases & Failure Modes.** **Login CSRF**—forcing a victim's browser to authenticate into an *attacker-controlled* account—often bypasses CSRF protections that only activate after login; protect the `/login` and `/oauth/callback` endpoints with pre-session anti-CSRF state tokens (`state` + `PKCE`, Chapter 11). Likewise, **stateless double-submit cookies** (`cookie == body_param`) fail under **subdomain cookie tossing**: a compromised `blog.example.com` can plant a known `csrf_token=fixed` cookie scoped to `.example.com` and submit the same fixed value in a forged form unless the cookie uses the `__Host-` prefix and is HMAC-signed with the server-side session identifier.

---

### 20.2.2 Clickjacking, Frame Ancestors & Pop-up/Navigation Attacks

**What.** In **Clickjacking (UI Redressing)**, `evil.com` embeds `https://bank.com/settings` inside a transparent `<iframe>` (`opacity: 0`) positioned beneath an innocuous `"Claim Prize"` or `"Verify Human"` button, hijacking the victim's real pointer or keyboard interaction to click `"Delete Account"` or `"Authorize OAuth App"` on the invisible framed document. Related **Double-Clickjacking** and **Drag-and-Drop / Pop-up Timing Attacks** exploit short visual transition windows where a victim's double-click closes a decoy pop-up on the first click and lands directly on a newly uncovered consent button on the second click.

**Why (Formal & Adversarial Lens).** Because the browser genuinely dispatches the user's real hardware click event to the framed origin, **anti-CSRF tokens, `SameSite` cookies, and even Fetch Metadata cannot stop clickjacking**—the request originates authentically from inside `bank.com`'s own DOM. Only preventing unauthorized cross-origin framing (and protecting high-risk consent dialogs against timing overlays) closes the vulnerability.

**How.** Serve **`Content-Security-Policy: frame-ancestors 'none';`** (or `'self' https://trusted-partner.example` strictly where partner embedding is authorized) alongside `X-Frame-Options: DENY` for legacy clients. For sensitive OAuth consent, wire transfers, or passkey registration dialogs, combine `frame-ancestors 'none'` with **IntersectionObserver v2 visibility verification** (or brief activation cooldowns after window focus gain) to defeat double-clickjacking, and ensure outbound links use `rel="noopener noreferrer"` to prevent reverse tabnabbing.

**Edge Cases & Failure Modes.** Legacy `X-Frame-Options: ALLOW-FROM` is unsupported in modern Chromium and Safari and degrades unpredictably when conflicting headers appear; always make CSP `frame-ancestors` the authoritative policy. Remember also that `<meta http-equiv="Content-Security-Policy">` tags **explicitly ignore `frame-ancestors`** per the W3C CSP spec—`frame-ancestors` works *only* when delivered as an HTTP response header.

---

### 20.2.3 XS-Leaks & Browser Side Channels

**What.** **Cross-Site Leaks (XS-Leaks)** infer cross-origin user state *without* XSS or CORS misconfigurations by observing indirect side effects of cross-origin navigations and subresource loads:
- **Error-Event Oracles:** Loading `<script src="https://app.example/api/export?q=secret">` fires `onload` on HTTP `200` and `onerror` on HTTP `403`/`404`, leaking whether a private record matched the query.
- **Frame-Counting & Navigation Oracles:** Reading `win.length` on a cross-origin pop-up reference (allowed even under SOP unless severed by COOP) reveals how many `<iframe>` elements a search-results page rendered.
- **Timing & Connection-Pool Exhaustion:** Measuring `performance.now()` or saturating the browser's per-origin TCP socket pool infers backend database latency differences between matching and non-matching private queries.

**Why (Formal & Adversarial Lens).** XS-Leaks exploit the tension between SOP's prohibition on reading response bytes and the browser's observable execution environment (DOM events, network timing, frame counts, error messages, and shared caches). Even a single 1-bit oracle (`matched` vs. `not matched`) lets a malicious tab reconstruct a user's private email contents, medical search history, or corporate identity character by character via binary or prefix search.

**How.** Neutralize XS-Leaks systematically by combining the Chapter 20.1.3 header quartet (`Cross-Origin-Resource-Policy: same-origin`, `Cross-Origin-Opener-Policy: same-origin`, `CSP: frame-ancestors 'none'`, and `Sec-Fetch-Site` rejection of cross-site non-navigation requests) with `SameSite=Lax`/`Strict` cookies, `X-Content-Type-Options: nosniff`, and uniform HTTP `200` responses (with empty JSON arrays rather than `404` status codes) on authenticated search endpoints.

**Edge Cases & Failure Modes.** Modern browsers deploy **HTTP Cache Partitioning** (keying the cache by top-level site) to blunt classic cache-probing XS-Leaks, yet **server-side CDN caches**, **connection-pool timing**, and **top-level navigation error downloads** (`Content-Disposition: attachment` vs. inline rendering) still leak cross-site bits whenever `Sec-Fetch-Site` allows arbitrary cross-site top-level `GET` queries to authenticated search URLs.

---

## 20.3 HTTP Framing, Proxies & Cache Attacks

Modern web applications rarely expose origin servers directly to clients: requests traverse CDNs, WAFs, load balancers, and reverse proxies (Cloudflare, Envoy, Nginx, ALB) before hitting backend frameworks. Whenever **front-end and back-end parsers disagree on message boundaries or cache keys**, catastrophic cross-user hijacking occurs.

### 20.3.1 HTTP/1.1 Request Smuggling (CL.TE, TE.CL) & HTTP/2 Downgrade Smuggling

**What.** In persistent keep-alive HTTP/1.1 TCP connections, multiple user requests flow sequentially over the same front-end-to-back-end socket. HTTP/1.1 supports two incompatible framing headers: `Content-Length` (`CL`) and `Transfer-Encoding: chunked` (`TE`). In **HTTP Request Smuggling**, an attacker sends an ambiguous request carrying *both* headers (or obfuscated `Transfer-Encoding: xchunked` / `H2.CL` HTTP/2-to-HTTP/1.1 downgrades): the front-end uses `Content-Length` while the back-end uses `Transfer-Encoding` (**`CL.TE`**), or vice versa (**`TE.CL`**).

```text
# CL.TE Request Smuggling Wire Payload:
# Front-end reads Content-Length: 13 (forwards entire body to backend!)
# Back-end reads Transfer-Encoding: chunked -> stops at "0\r\n\r\n",
# leaving "G" (or "GET /admin...") sitting in socket buffer as prefix of NEXT victim's request!

POST / HTTP/1.1
Host: target.example.com
Content-Length: 35
Transfer-Encoding: chunked

0

GET /admin/delete?user=alice HTTP/1.1
X-Ignore: 
```

**Why (Formal & Adversarial Lens).** Even more dangerous today is **HTTP/2 Downgrade Smuggling (`H2.CL` / `H2.TE` / CRLF header injection)**: browsers speak binary length-framed HTTP/2 to the CDN, which converts the request into plaintext HTTP/1.1 when talking to the origin server. If the CDN forgets to reject an explicit `content-length` or `transfer-encoding` header inside an HTTP/2 frame that disagrees with the HTTP/2 `DATA` frame length—or passes an embedded CR/LF sequence inside an HTTP/2 header value—the downgraded HTTP/1.1 connection splits into two requests on the origin, letting the attacker steal the next victim's `Authorization` header or cookies, poison the response queue (`Response Queue Poisoning`), or bypass WAF path rules.

**How.** Eliminate request smuggling at the protocol boundary:
1. **Speak HTTP/2 end-to-end** between reverse proxies and origin servers (HTTP/2 uses unambiguous binary frame lengths and forbids `Transfer-Encoding` chunking).
2. Where HTTP/1.1 back-ends remain unavoidable, configure proxies to **normalize and reject** any request containing conflicting `CL` + `TE`, obfuscated `TE` headers, or illegal CR/LF characters in HTTP/2 headers (`strict_http_validation`), and **disable backend TCP connection reuse** across different clients whenever framing anomalies appear.

**Edge Cases & Failure Modes.** **Client-Side Desync (CSD)** and **Pause-Based Desync** prove that request smuggling can occur *even without a reverse proxy* when a single HTTP/1.1 origin server ignores the body of a `POST` to a static error/redirect route while keeping the browser's keep-alive connection open—allowing a malicious page to poison the victim's own browser connection pool to `bank.com`. Always close the TCP connection on malformed requests or unexpected bodies (`Connection: close` on 4xx/5xx error responses) and enforce strict RFC 9112 parsing on every ingress listener.

---

### 20.3.2 Web Cache Poisoning & Web Cache Deception

**What.** Reverse proxies and CDNs accelerate sites by caching public responses by **cache key** (typically `Method + Host + Path`). Two distinct parser bugs turn shared caches into global attack weapons:
1. **Web Cache Poisoning (Unkeyed Inputs):** The application reads an HTTP header *not included in the CDN's cache key*—such as `X-Forwarded-Host: evil.com`, `X-Forwarded-Scheme`, or `X-Original-URL`—and reflects it inside a cached HTML `<script src="//evil.com/bundle.js">` or redirect response. Once stored in the CDN edge cache, every subsequent legitimate visitor receives the attacker's poisoned XSS payload or malicious redirect.
2. **Web Cache Deception (Path-Confusion Caching):** An attacker tricks a logged-in victim into visiting `https://app.example.com/account/profile/nonexistent.css`. The CDN sees the `.css` extension and caches the response as a public static asset; meanwhile, the backend framework ignores `/nonexistent.css` (or routes `/account/profile/*`) and returns the victim's private JSON/HTML profile containing API keys—which the attacker then fetches unauthenticated straight from the CDN.

**Why (Formal & Adversarial Lens).** Both vulnerabilities stem from **semantic state-space divergence** between two independent HTTP parsers: the cache assumes its key $K(r)$ uniquely determines the origin's response $R(r)$, whereas the origin actually computes $R(r)$ using unkeyed headers or differently normalized URL delimiters (`;`, `%2f`, `..`, `#`). In cache poisoning, an attacker injects low-privilege input into a globally shared cache slot; in cache deception, an attacker coerces high-privilege authenticated output into a globally readable cache slot.

**How.** Strip untrusted forwarding headers (`X-Forwarded-Host`, `X-Original-URL`, `X-Rewrite-URL`) at the outermost edge proxy; derive canonical links from server-side configuration rather than request headers; **cache strictly by explicit origin `Cache-Control` headers (`public, max-age=...`) rather than URL file extensions**; and set `Cache-Control: private, no-store` plus `Pragma: no-cache` on every authenticated or user-specific route.

**Edge Cases & Failure Modes.** Subtle **Cache-Key Normalization Differentials** bypass naive rules: CDNs often exclude query parameters (`?utm_source=...`) or decode `%2f` differently from origin frameworks (for example, `/api/me%2f..%2fstatic.js` or Spring's `;jsessionid=` matrix parameter). Even **Fat `GET` requests** (sending a request body on a `GET` that the backend parses while the CDN ignores) or **CPDoS (Cache-Poisoned Denial of Service)** via oversized headers returning a cached HTTP `400`/`431` error can take down a site globally; configure CDNs never to cache 4xx/5xx error responses unless explicitly intentional.

---

### 20.3.3 Defense-in-Depth HTTP Security Headers & Strict Routing

**What.** HTTP response security headers act as a declarative policy contract instructing the browser how to confine transport upgrades, framing, MIME interpretation, referrer leakage, and cross-origin reads even when an individual route contains a coding mistake.

**Why (Formal & Adversarial Lens).** Relying on every product engineer to attach headers inside individual route handlers guarantees inconsistent drift—one forgotten healthcheck, error page, or legacy endpoint becomes the pivot for MIME-sniffing XSS or clickjacking. Centralizing headers at the edge proxy and verifying them in CI establishes fail-closed defaults across the entire origin (Chapter 1.2).

**How.** Enforce a baseline hardened HTTP response header bundle at your edge proxy / middleware (verified automatically in CI smoke tests, Chapter 24):
- `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`
- `Content-Security-Policy: default-src 'self'; object-src 'none'; frame-ancestors 'none'; base-uri 'none'` (extended with Strict CSP nonces in Chapter 21)
- `X-Content-Type-Options: nosniff` (prevents browsers from MIME-sniffing text/JSON uploads or API error bodies into executable HTML/JavaScript)
- `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Resource-Policy: same-origin`
- `Referrer-Policy: strict-origin-when-cross-origin` (prevents query tokens/URLs from leaking in `Referer` headers to third parties).
- `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()` (restricts powerful browser hardware APIs from embedded third-party frames).

**Edge Cases & Failure Modes.** Watch for **duplicate or overwritten headers** when both an application framework and a reverse proxy emit `Content-Security-Policy` or `Access-Control-Allow-Origin`: browsers intersect multiple CSP headers (potentially breaking legitimate scripts) while rejecting duplicate `ACAO` headers outright. Also ensure `4xx` and `5xx` error responses from reverse proxies carry the same `X-Content-Type-Options: nosniff` and `CSP` headers, because attackers routinely trigger reflected error pages to bypass application middleware.

---

## 20.4 Case Study, Lab & Research Frontier

### 20.4.1 Case Study: CDN Cache Deception & HTTP/2 Request Smuggling Chains

In large-scale bug bounty disclosures and PortSwigger Research studies (James Kettle, Black Hat / DEF CON), chaining **Web Cache Deception** with path-normalization differentials (such as `/api/me%2f..%2fstatic.js` or semicolon matrix parameters parsed differently by Cloudflare/Akamai/CloudFront versus Spring, Rails, or FastAPI) repeatedly exposed authenticated user CSRF tokens, PII, and session metadata across public CDN POPs—without exploiting a single SQLi or memory bug. Similarly, **`H2.CL` HTTP/2 downgrade smuggling** across major cloud load balancers allowed attackers to prepend `GET /internal-admin` or capture subsequent victims' `Cookie` headers by splicing them into a smuggled `POST /comment` body, underscoring why **end-to-end HTTP/2** and **exact CDN-to-origin path canonicalization** are first-class architectural invariants rather than optional tuning.

---

### 20.4.2 Engineering Lab: Exploiting CORS Reflection, CSRF & Cache Poisoning

**Objective.** Inside `labs/ch20-cors-csrf-cache/`, build a FastAPI + simulated CDN proxy test suite reproducing (1) blind `Origin` reflection CORS credential theft, (2) `SameSite=Lax` bypass via a `GET` state-changing route + unkeyed `X-Forwarded-Host` cache poisoning, and (3) full remediation using an exact CORS allowlist, `Sec-Fetch-Site` Fetch Metadata enforcement, and strict cache-key / `Cache-Control: no-store` invariants.

**Setup.** Using Python 3.12 (`fastapi==0.115.6`, `httpx==0.28.1`, `pytest==8.3.4`):

```python
# ch20_web_lab.py
from fastapi import FastAPI, Request, Response, HTTPException

ALLOWED_ORIGINS = {"https://app.bank.lab"}

def create_vulnerable_app() -> FastAPI:
    app = FastAPI()
    state = {"email": "alice@bank.lab"}
    cdn_cache: dict[str, str] = {}

    @app.middleware("http")
    async def broken_cors(request: Request, call_next):
        resp: Response = await call_next(request)
        origin = request.headers.get("origin")
        if origin:  # BUG 1: Reflects ANY origin with credentials=true!
            resp.headers["Access-Control-Allow-Origin"] = origin
            resp.headers["Access-Control-Allow-Credentials"] = "true"
        return resp

    @app.get("/api/profile")
    async def profile():
        return {"user": "alice", "email": state["email"], "api_secret": "sk_live_991"}

    @app.get("/api/change-email")  # BUG 2: State mutation on GET + no Fetch Metadata!
    async def change_email_get(new_email: str):
        state["email"] = new_email
        return {"updated": state["email"]}

    @app.get("/static/home")
    async def cached_home(request: Request):
        key = request.url.path  # BUG 3: Cache key omits X-Forwarded-Host!
        if key not in cdn_cache:
            host = request.headers.get("x-forwarded-host", "bank.lab")
            cdn_cache[key] = f'<script src="https://{host}/app.js"></script>'
        return Response(content=cdn_cache[key], media_type="text/html")

    return app

def create_hardened_app() -> FastAPI:
    app = FastAPI()
    state = {"email": "alice@bank.lab"}
    cdn_cache: dict[str, str] = {}

    @app.middleware("http")
    async def strict_headers_and_cors(request: Request, call_next):
        resp: Response = await call_next(request)
        origin = request.headers.get("origin")
        if origin in ALLOWED_ORIGINS:
            resp.headers["Access-Control-Allow-Origin"] = origin
            resp.headers["Access-Control-Allow-Credentials"] = "true"
            resp.headers["Vary"] = "Origin"
        resp.headers["X-Content-Type-Options"] = "nosniff"
        resp.headers["Content-Security-Policy"] = "frame-ancestors 'none'"
        return resp

    @app.get("/api/profile")
    async def profile(response: Response):
        response.headers["Cache-Control"] = "private, no-store"
        return {"user": "alice", "email": state["email"]}

    @app.post("/api/change-email")
    async def change_email_post(request: Request, new_email: str):
        fetch_site = request.headers.get("sec-fetch-site")
        if fetch_site not in ("same-origin", "none"):
            raise HTTPException(status_code=403, detail="Cross-site mutation blocked (Fetch Metadata)")
        if request.headers.get("content-type", "").split(";")[0].strip() != "application/json":
            raise HTTPException(status_code=415, detail="JSON Content-Type required")
        state["email"] = new_email
        return {"updated": state["email"]}

    @app.get("/static/home")
    async def cached_home():
        key = "/static/home"
        if key not in cdn_cache:
            # Ignore untrusted X-Forwarded-Host completely; pin canonical host!
            cdn_cache[key] = '<script src="https://app.bank.lab/app.js"></script>'
        return Response(content=cdn_cache[key], media_type="text/html")

    return app
```

Now write `test_ch20_web.py`:

```python
# test_ch20_web.py
from fastapi.testclient import TestClient
from ch20_web_lab import create_vulnerable_app, create_hardened_app

def test_exploits_and_hardened_defenses():
    vuln = TestClient(create_vulnerable_app())
    # 1. Evil origin reads ACAO reflection
    r1 = vuln.get("/api/profile", headers={"Origin": "https://evil.attacker"})
    assert r1.headers.get("access-control-allow-origin") == "https://evil.attacker"
    # 2. Cross-site GET mutates state
    assert vuln.get("/api/change-email?new_email=pwned@evil.com").status_code == 200
    # 3. Cache poisoning via unkeyed X-Forwarded-Host persists to clean victim!
    vuln.get("/static/home", headers={"X-Forwarded-Host": "evil.attacker"})
    victim_resp = vuln.get("/static/home")
    assert "evil.attacker" in victim_resp.text

    # Hardened app blocks every single attack!
    hard = TestClient(create_hardened_app())
    r_cors = hard.get("/api/profile", headers={"Origin": "https://evil.attacker"})
    assert "access-control-allow-origin" not in r_cors.headers
    assert r_cors.headers.get("cache-control") == "private, no-store"

    assert hard.get("/api/change-email?new_email=pwned@evil.com").status_code == 405
    r_csrf = hard.post(
        "/api/change-email?new_email=pwned@evil.com",
        headers={"Sec-Fetch-Site": "cross-site", "Content-Type": "application/json"},
    )
    assert r_csrf.status_code == 403

    hard.get("/static/home", headers={"X-Forwarded-Host": "evil.attacker"})
    assert "evil.attacker" not in hard.get("/static/home").text
```

**Verification.** Run `.venv/bin/pytest -q test_ch20_web.py` and confirm it passes cleanly.

---

### 20.4.3 MS Exercises & PhD Open Problems

#### MS Applied & Analytical Exercises

1. **`H2.CL` HTTP/2 Downgrade Payload:** Construct a concrete HTTP/2 `HEADERS` + `DATA` frame sequence containing a conflicting `content-length` header that, when downgraded to HTTP/1.1 by a naive proxy, causes a back-end origin server to parse a smuggled `POST /transfer` request. Explain why enforcing strict HTTP/2 end-to-end eliminates the bug.
2. **SameSite Subdomain Bypass:** A company hosts `app.example.com` (setting `SameSite=Strict` cookies) and `legacy-docs.example.com` (harboring a stored XSS). Explain why `SameSite=Strict` fails to protect `app.example.com` against CSRF/CORS attacks launched from `legacy-docs.example.com`, and design the exact origin-isolation fix (`__Host-`, Fetch Metadata, separate domain).
3. **Cache Deception Audit:** Inspect an Nginx/Cloudflare caching config caching `~* \.(css|js|png)$` in front of a FastAPI backend normalizing trailing paths. Show how `/api/keys/avatar.png` leaks user keys and write the hardened Nginx `location` + `Cache-Control` rules.

#### PhD Open Research Problems

1. **Automated Differential Fuzzing of HTTP Proxy Stacks:** Real-world request smuggling and cache deception arise from subtle RFC 9110/9112/9113 parsing disagreements across heterogeneous C/Rust/Go/Nginx/Envoy/CDN implementations. How can grammar-guided differential fuzzing and transducer equivalence checking discover parser discrepancies automatically across multi-hop proxy graphs?
2. **Formalizing Browser Isolation Semantics Across Specs:** Modern browser security spans dozens of interacting W3C/WHATWG specs (SOP, CORS, Fetch Metadata, COOP/COEP, Storage Partitioning, CSP, Trusted Types). How can executable formal models of browser navigation and subresource loading verify that new web platform APIs do not introduce subtle XS-Leaks or confused-deputy origin breaks?

---

## Key Takeaways

- **SOP restricts cross-origin reads, not writes:** Isolate untrusted content onto separate sandboxed origins and use exact `Origin` allowlists with `Vary: Origin` for CORS (never reflect `Origin` or trust `null`).
- **Never rely on `SameSite` cookies alone for CSRF:** Combine `GET`-idempotency, `__Host-` `HttpOnly` cookies, `Sec-Fetch-Site` Fetch Metadata checks, and Synchronizer Tokens or JSON custom headers; set `CSP: frame-ancestors 'none'` against Clickjacking.
- **Eliminate proxy/origin parser differentials:** Run HTTP/2 end-to-end to kill request smuggling, ignore unkeyed forwarding headers, and cache strictly by `Cache-Control` rather than URL extensions.
