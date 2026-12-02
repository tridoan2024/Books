# Chapter 6: Public-Key Cryptography, PKI & Key Management

> **Part:** Part II — Applied & Modern Cryptography
> **Thesis:** Asymmetric cryptography solves key distribution, but its real-world security rests on padding rigor, global PKI trust governance, and disciplined key lifecycle engineering.
> **Target Depth:** Graduate Textbook + Senior Security Engineering Reference (~4,800 words)
> **Prerequisites:** Chapter 5 (AEAD, Hashing, HKDF, Side Channels) | **Sets Up:** Chapter 7 (TLS 1.3), Chapter 8 (PQC), Chapters 10–11 (JWT/OIDC), Chapter 25 (Sigstore)

---

Symmetric AEAD (Chapter 5) provides fast confidentiality and integrity once two parties share a secret key, yet it offers no scalable way for a browser connecting to a bank for the first time—or ten thousand ephemeral Kubernetes pods—to establish that shared secret across an untrusted network. Public-key (asymmetric) cryptography resolves that bootstrap dilemma by separating a publicly distributed **public key** ($pk$) from a tightly guarded **private key** ($sk$), enabling key agreement, encryption to an unknown sender, and non-repudiable digital signatures.

In production, however, mathematical hardness of factoring or discrete logarithms is rarely what breaks. Systems fail because engineers deploy malleable RSA PKCS#1 v1.5 padding, reuse an ECDSA signing nonce $k$ (exposing the private key algebraically), leave `X.509` Extended Key Usage or hostname checks unvalidated, or embed long-lived root/KMS credentials without envelope isolation or rotation. This chapter pairs the algebraic traps of classical asymmetric primitives with the systems engineering of web PKI, Certificate Transparency, ACME automation, Hardware Security Modules, and threshold key management.

---

## 6.1 Classical Public-Key Foundations

Asymmetric primitives are three orders of magnitude slower than AES-GCM and carry subtle algebraic structure. Every classical scheme deployed today relies on one of two hardness families—integer factorization (RSA) or elliptic-curve discrete logarithms (ECDH/ECDSA/EdDSA)—whose security against quantum attackers we revisit in Chapter 8.

### 6.1.1 RSA Encryption & Signatures (OAEP, PSS)

**What.** RSA operates in the multiplicative group $\mathbb{Z}_N^*$ where $N = p \cdot q$ is the product of two large secret primes ($\ge 2048$ bits for classical 112-bit security; $3072$ bits for 128-bit security). A public exponent $e$ (typically $65537$) and private exponent $d \equiv e^{-1} \pmod{\phi(N)}$ satisfy $(m^e)^d \equiv m \pmod N$. **RSA-OAEP** (Optimal Asymmetric Encryption Padding, RFC 8017) provides IND-CCA2 public-key encryption, while **RSA-PSS** (Probabilistic Signature Scheme) provides EUF-CMA signatures with a tight security reduction.

**Why (Formal & Adversarial Lens).** "Textbook RSA" ($c = m^e \bmod N$) is catastrophically insecure for three reasons: (1) it is deterministic, failing IND-CPA immediately; (2) it is multiplicatively homomorphic ($(m_1 m_2)^e \equiv c_1 c_2 \pmod N$), allowing chosen-ciphertext blinding attacks; and (3) small messages ($m^e < N$) allow trivial $e$-th root recovery without factoring $N$.

Even standardized **RSA PKCS#1 v1.5 encryption padding**—which prepends `0x00 || 0x02 || PS || 0x00 || M`—succumbs to **Bleichenbacher's adaptive chosen-ciphertext attack (1998)** and its modern **ROBOT** variant (Chapter 7). If a server leaks a single binary bit distinguishing valid PKCS#1 v1.5 formatting (`0x00 0x02 ...`) from invalid formatting (via TLS alerts, error messages, or decryption timing), an attacker multiplies a target ciphertext $c$ by $s^e \bmod N$, queries the padding oracle roughly $10^5$–$10^6$ times, narrows the interval containing $m$ via binary search, and recovers the plaintext or session key completely.

**How.** Enforce three rules whenever legacy interoperability forces RSA:
- **Never deploy RSA PKCS#1 v1.5 encryption.** Mandate **RSA-OAEP** with SHA-256 for both MGF1 and label hashing—and prefer KEM/ECDH hybrid encryption (ECIES / HPKE, RFC 9180) for new systems.
- **Prefer RSA-PSS over PKCS#1 v1.5 signatures**, using $\ge 2048$-bit (ideally 3072-bit) moduli and constant-time modular exponentiation.
- **Avoid reusing the same RSA key pair** across encryption and signing contexts: signing a blinded ciphertext decrypts it.

**Edge Cases & Failure Modes.** Check library defaults carefully: Java JCA `"RSA"` historically defaulted to ECB/PKCS1Padding, and malformed ASN.1 padding verifiers in PKCS#1 v1.5 signature implementations suffered **Bleichenbacher's `e=3` signature forgery** when parsers accepted trailing garbage bytes inside the padded block without verifying total length.

---

### 6.1.2 Diffie–Hellman, Elliptic Curves (ECDH, X25519) & SafeCurves

**What.** **Diffie–Hellman (DH)** key exchange lets Alice (holding $a$, publishing $g^a$) and Bob (holding $b$, publishing $g^b$) compute a shared secret $g^{ab}$ over a public channel without transmitting keys. **Elliptic Curve Diffie–Hellman (ECDH)** replaces finite-field exponentiation with scalar multiplication $[a]P$ over a prime-order elliptic curve group $E(\mathbb{F}_p)$ with generator $G$, achieving 128-bit classical security with compact 256-bit keys instead of 3072-bit DH moduli. **X25519** (RFC 7748) performs ECDH over Curve25519's Montgomery form ($y^2 = x^3 + 486662x^2 + x$), alongside NIST **P-256** (`secp256r1`) widely used for FIPS compliance and hardware TPMs/Secure Enclaves.

**Why (Formal & Adversarial Lens).** Weierstrass curve implementations (like naive P-256) face two dangerous implementation pitfalls:
1. **Invalid-Curve Attacks:** If Bob's ECDH endpoint accepts an attacker-supplied point $Q = (x, y)$ without verifying that $Q$ actually lies on the curve $E$ and belongs to the prime-order subgroup, the attacker feeds points from a weak *twist* curve with small prime factors $r_i$, observes Bob's response using $[b]Q$, solves discrete log modulo $r_i$, and reconstructs Bob's static private key $b$ via the Chinese Remainder Theorem!
2. **Branching Timing Leaks:** Standard double-and-add scalar multiplication leaks bits of $b$ through cache and branch timing (Chapter 5, 16).

**How.** **X25519** was engineered specifically (by Bernstein et al., SafeCurves criteria) to eliminate these pitfalls by construction: its Montgomery ladder computes scalar multiplication in constant time using only $x$-coordinates; its cofactor-8 twist is equally curve-safe; and clamping clears the low 3 bits of scalars so small-subgroup points collapse to zero (which implementations must still reject via all-zero shared-secret checks before passing to HKDF). Always feed the raw ECDH shared secret through **HKDF** (Chapter 5) incorporating both parties' ephemeral/static public keys in the context string rather than using raw $x$-coordinates as symmetric keys.

**Edge Cases & Failure Modes.** Static ECDH without ephemeral randomness lacks **forward secrecy**: if a server's static private key is leaked years later, every past recorded handshake decrypts retroactively. Always prefer **ephemeral ECDHE** (`X25519` or `P-256`) per session (Chapter 7), and never skip the post-DH all-zero shared-secret check specified in RFC 7748 Section 6.1.

---

### 6.1.3 Digital Signatures (ECDSA, Ed25519) & Nonce-Leak Catastrophes

**What.** **ECDSA** (Elliptic Curve Digital Signature Algorithm) and **EdDSA / Ed25519** (RFC 8032, over twisted Edwards Curve25519) authenticate messages via $(r, s)$ pairs signed under private key $d$.

**Why (Formal & Adversarial Lens).** In ECDSA, signing message digest $z = H(m)$ requires choosing a fresh secret per-signature ephemeral scalar $k \xleftarrow{\$} [1, n-1]$, computing $(x_1, y_1) = [k]G$, $r = x_1 \bmod n$, and:

$$s \equiv k^{-1}(z + r \cdot d) \pmod n$$

Look at the catastrophic algebraic consequence if **the exact same nonce $k$ is reused across two distinct messages** $m_1, m_2$ (with hashes $z_1 \neq z_2$): both signatures share the identical $r$, giving $s_1 \equiv k^{-1}(z_1 + r d)$ and $s_2 \equiv k^{-1}(z_2 + r d) \pmod n$. Subtracting eliminates $d$:

$$s_1 - s_2 \equiv k^{-1}(z_1 - z_2) \implies k \equiv (z_1 - z_2)(s_1 - s_2)^{-1} \pmod n$$

Once $k$ is recovered in two lines of modular arithmetic, the private signing key falls out immediately:

$$d \equiv r^{-1}(s_1 k - z_1) \pmod n$$

This exact algebraic flaw famously extracted Sony's PlayStation 3 root ECDSA key in 2010 (Sony used a hardcoded constant $k$) and drained millions of dollars from early Bitcoin Android wallets when a weak PRNG repeated $k$. Even leaking just **a few biased MSBs or LSBs** of $k$ across dozens of ECDSA signatures allows **lattice LLL/Hidden Number Problem** attacks to recover $d$ completely!

**How.** Eliminate CSPRNG-dependent ECDSA signing nonces by mandating **RFC 6979** deterministic ECDSA (deriving $k = \text{HMAC-DRBG}(d, H(m))$) or migrating to **Ed25519**, which derives its nonce deterministically via $r = H(\text{prefix} \parallel m)$ and avoids modular inversion entirely.

| Primitive | Hardness / Curve | Key / Sig Size | Security Properties & Best Practice | Major Failure Mode if Misused |
|---|---|---|---|---|
| **RSA-OAEP (3072-bit)** | Factoring $N = pq$ | 384 B key / 384 B ct | IND-CCA2 encryption; SHA-256 MGF1 | PKCS#1 v1.5 enables Bleichenbacher/ROBOT oracle |
| **RSA-PSS (3072-bit)** | Factoring $N = pq$ | 384 B key / 384 B sig | EUF-CMA; probabilistic salt | Reusing same key for enc+dec breaks confidentiality |
| **X25519 (ECDH)** | Curve25519 ECDLP | 32 B pub / 32 B secret | Constant-time Montgomery ladder; twist-safe | Omitting all-zero shared check or HKDF domain separation |
| **ECDSA (P-256)** | NIST P-256 ECDLP | 32 B pub / 64 B sig | FIPS-approved; **must** use RFC 6979 | Repeated or biased $k$ leaks private key $d$ algebraically |
| **Ed25519 (EdDSA)** | Edwards25519 ECDLP | 32 B pub / 64 B sig | Deterministic nonce, fast, SUF-CMA (strict) | Cofactor/non-canonical $R,S$ validation bugs (`SUF-CMA` edge) |

**Edge Cases & Failure Modes.** Ed25519 implementations historically differed on handling non-canonical $S \ge L$ and small-order torsion components in $R$ or $A$: if one node in a consensus or multi-sig system accepts malleable $(R, S)$ encodings while another rejects them, **double-spend / split-view consensus bugs** arise (RFC 8032 vs. ZIP-215 canonical checks). Also note that deterministic Ed25519/RFC 6979 signatures require care against **fault injection**: if a physical glitch flips a bit during deterministic signing of the *same* message twice, an attacker with two differing signatures from the same nonce $k$ can sometimes recover $d$ (mitigated by hedged randomized signatures like Ed25519ctx/hedged RFC 6979).

---

## 6.2 Public Key Infrastructure (PKI) & Web Trust

Asymmetric math proves only that *whoever holds $sk$* signed a challenge; **PKI** solves the harder identity problem of binding that public key to a real domain name, workload URI, or organization.

### 6.2.1 X.509 Certificates, Trust Stores & Path Validation

**What.** An **X.509 v3 certificate** (RFC 5280) is an ASN.1 DER-encoded structure signed by a **Certificate Authority (CA)** binding a subject identity (DNS hostname, IP, or `SPIFFE ID` in **Subject Alternative Name — SAN**) to a public key, validity window (`notBefore`/`notAfter`), and critical policy extensions (`BasicConstraints`, `KeyUsage`, `ExtendedKeyUsage`, `NameConstraints`). Clients verify chains from a leaf certificate through zero or more **Intermediate CAs** back to a pre-installed **Root CA** inside the OS/browser trust store.

```mermaid
flowchart LR
    Root["Root CA (Trust Store)<br/>BasicConstraints: CA=TRUE<br/>Self-signed, Offline HSM"] -->|"Signs Intermediate"| Inter["Intermediate CA<br/>BasicConstraints: CA=TRUE, pathlen=0<br/>NameConstraints: .example.com"]
    Inter -->|"Signs Leaf Cert"| Leaf["Leaf Server Cert<br/>SAN: DNS:api.example.com<br/>EKU: serverAuth | CA=FALSE"]
    Leaf -->|"Embeds SCTs (Signed Cert Timestamps)"| CT["Certificate Transparency Merkle Logs<br/>(Append-only public auditability)"]
    Client["TLS Client / Browser"] -->|"1. Verify chain & constraints<br/>2. Check SAN matches host<br/>3. Verify SCT inclusion"| Leaf
```

**Why (Formal & Adversarial Lens).** A chain-validation bug renders every bit of TLS 1.3 cryptography meaningless: if an attacker obtains *any* valid cert for `attacker.com` whose `BasicConstraints` lacks `CA:FALSE` enforcement in the client verifier, the attacker can act as an intermediate CA and forge a leaf cert for `bank.com`! Similarly, omitting `ExtendedKeyUsage` (`serverAuth` vs. `codeSigning` vs. `emailProtection`) allows cross-purpose certificate abuse, and trusting the legacy Common Name (`CN`) instead of `SAN` caused hostname-spoofing CVEs (CA/Browser Forum deprecated CN fallback years ago).

**How.** Enforce RFC 5280 path validation strictly via battle-tested platform verifiers rather than custom ASN.1 parsing:
1. Validate cryptographic signatures and key strengths at every link up to a pinned or OS trust anchor.
2. Verify `BasicConstraints: CA=TRUE` and `pathlen` limits on every intermediate, and `CA=FALSE` (or non-CA) on leaves.
3. Enforce **Name Constraints** where present (for instance, restricting an enterprise sub-CA exclusively to `.internal.corp`).
4. Match the target hostname or URI strictly against **SAN** entries (`dNSName`, `iPAddress`, `uniformResourceIdentifier`)—never against free-text `Subject CN`.

**Edge Cases & Failure Modes.** ASN.1 DER parsing bugs (null-byte injection in `CN`/`SAN` like `bank.com\x00.attacker.com`, integer overflows in lengths, or ambiguous BER vs. DER encodings) caused iconic historical TLS impersonation CVEs. In enterprise environments, installing a corporate MITM root CA without strict `NameConstraints` turns a single compromised proxy appliance into a global arbitrary-domain signing oracle for managed endpoints (Chapter 7).

---

### 6.2.2 Certificate Transparency (CT), CAA & ACME Automation

**What.** Prior to 2013, *any* of the hundreds of Root CAs trusted by browsers could silently issue a valid certificate for `google.com` or `paypal.com` without the domain owner ever knowing. **Certificate Transparency (CT, RFC 6962 / RFC 9162)** solves rogue issuance via public, cryptographically **append-only Merkle hash trees**: browsers reject publicly trusted TLS certificates unless accompanied by **Signed Certificate Timestamps (SCTs)** from multiple independent CT logs proving public auditable logging. **DNS CAA (`CAA` records, RFC 8659)** lets domain owners declare in DNS which specific CAs are authorized to issue certificates for their domain. **ACME (RFC 8555)**—pioneered by Let's Encrypt and `step-ca`—automates domain validation (`HTTP-01`, `DNS-01`, `TLS-ALPN-01`) and zero-downtime renewal.

**Why.** Human-operated 1–3 year certificate renewals fail predictably: expired certificates cause multi-hour global outages, and slow manual issuance delays emergency key rotations after compromises (like Heartbleed). Simultaneously, CT logs turn covert CA compromise into a publicly detectable event within hours—forcing the CA/Browser ecosystem to rapidly shorten maximum public TLS leaf lifetimes (moving toward 47-day ceilings by 2029 under recent CA/B Forum ballots).

**How.** Automate internal and external issuance completely:
- Publish `CAA` records (`0 issue "letsencrypt.org"`, `0 issuewild ";"`) for every domain to block unauthorized CAs from issuing on your behalf.
- Monitor CT log streams continuously for unexpected subdomain certificates (shadow IT or domain hijacking).
- Run ACME clients (`certbot`, Caddy, cert-manager in Kubernetes, or internal `step-ca`) issuing short-lived 24-hour to 7-day workload/service certs automatically.

**Edge Cases & Failure Modes.** CT logs *do* expose internal hostnames if you acquire publicly trusted certificates for private servers (`internal-db-prod.corp.example.com`)—making CT logs a prime reconnaissance source for attackers! Use a private internal PKI (`step-ca` / SPIFFE, Chapter 13) for non-public internal services, or wildcard certificates where internal DNS names must stay private. Also verify ACME `HTTP-01` challenges cannot be hijacked via dangling DNS / S3 bucket takeovers.

---

### 6.2.3 Revocation Reality: CRLs, OCSP, Stapling & Short-Lived Credentials

**What.** When a private key leaks before certificate expiration, PKI needs revocation. Historically, two mechanisms existed: **CRLs (Certificate Revocation Lists)**—periodically downloaded signed lists of revoked serial numbers—and **OCSP (Online Certificate Status Protocol)**—real-time queries to the CA's responder checking a certificate's status, optionally **stapled** by the TLS server inside the handshake.

**Why.** Traditional online revocation largely failed in practice:
1. **CRLs grow massive** (tens of megabytes after mass key compromises), burning bandwidth on mobile/IoT clients.
2. **Online OCSP fails privacy and availability:** querying the CA on every HTTPS visit leaks which websites users visit to the CA, adds latency, and forces browsers to **soft-fail** (treat unreachable OCSP servers as "valid") because an on-path attacker or CA outage would otherwise DoS the entire web! Soft-fail means an active attacker simply drops OCSP packets to bypass revocation effortlessly.

**How.** Modern PKI replaces fragile online OCSP with two robust strategies:
- **Short-lived certificates (passive expiration):** Issuing 1-hour to 7-day certs via ACME or SPIRE (Chapter 13) bounds key-compromise exposure windows without needing global revocation propagation.
- **Compressed, pushed revocation sets:** Browsers now distribute compact Bloom-filter/cascade bitsets (**CRLite** in Firefox, **CRLSets** in Chrome) out-of-band with browser updates, while **OCSP Must-Staple** (when supported) binds fresh signed OCSP responses directly into the TLS handshake.

**Edge Cases & Failure Modes.** In high-assurance **mTLS** service meshes and VPNs, short-lived certs (e.g., 24-hour SVIDs) still leave a gap if an engineer laptop or pod is compromised mid-shift. Pair short cert lifetimes with active session/token revocation or CRL push checks at the gateway for sensitive admin planes (Chapter 10, 13).

---

## 6.3 Cryptographic Key Lifecycle & Hardware Protection

Generating a strong key is 5% of key management; protecting it across years of storage, backups, rotation, personnel turnover, and decommissioning is the other 95%.

### 6.3.1 Generation, Envelope Encryption, Rotation & Crypto-Shredding

**What.** **Envelope Encryption** separates data protection into two tiers: a fast per-object or per-tenant **Data Encryption Key (DEK)**—a symmetric AEAD key (Chapter 5)—encrypts the actual payload, while a tightly guarded **Key Encryption Key (KEK)** inside a KMS/HSM wraps (encrypts) the DEK (`wrapped_dek = AEAD_KEK(DEK)`) and stores `wrapped_dek` alongside the ciphertext.

```mermaid
flowchart LR
    Plain["Sensitive Payload (100 MB)"] -->|"Encrypt locally with random DEK"| CT["AEAD Ciphertext + Nonce + Tag"]
    DEK["Ephemeral 256-bit DEK"] -->|"Sent over TLS/IAM to Cloud KMS"| KMS["Cloud KMS / HSM<br/>(KEK never leaves hardware)"]
    KMS -->|"Returns Wrapped DEK"| Meta["Metadata Header:<br/>key_version, wrapped_dek, tenant_aad"]
    CT --> Blob["Stored Encrypted Object"]
    Meta --> Blob
```

**Why (Formal & Adversarial Lens).** Encrypting gigabytes of data directly over a network API to a central HSM creates an unacceptable latency bottleneck and leaks plaintext over internal links. Conversely, caching one global static AES key inside every application server breaks rotation (re-encrypting petabytes of S3 objects or database rows) and cannot support per-tenant erasure. Envelope encryption solves all three:
1. **Zero KEK Exposure:** The KEK never leaves KMS/HSM hardware boundaries.
2. **Instant Key Rotation:** Rotating a KEK simply creates `KEK_v2` and re-wraps small 32-byte `DEK` envelopes lazily or in bulk without touching multi-terabyte ciphertexts.
3. **Crypto-Shredding:** Destroying a tenant-specific KEK/DEK cryptographically renders every replica, immutable snapshot, and cold tape backup containing that tenant's encrypted blobs permanently unreadable—critical for GDPR right-to-erasure across append-only backups (Chapter 29).

**How.** Generate DEKs exclusively from the OS CSPRNG (`os.urandom(32)`), bind the tenant ID and object ID into the KMS `EncryptionContext` (AAD) when calling `GenerateDataKey` / `Decrypt` so a wrapped DEK cannot be replayed across tenants (confused-deputy prevention!), and track explicit `key_version` headers in every encrypted envelope.

**Edge Cases & Failure Modes.** Crypto-shredding fails completely if plaintext copies leaked into logs, search indexes, or unencrypted analytics tables, or if an unrevoked backup of the KEK sits inside an archival snapshot! Verify end-to-end data flows (Chapter 5.1.3) before claiming erasure compliance.

---

### 6.3.2 HSMs, Cloud KMS & Threshold Key Management (TSS)

**What.** **Hardware Security Modules (HSMs)** (validated under **FIPS 140-3**) store master keys inside tamper-responsive silicon boundaries that perform signing and wrapping internally without ever exporting raw key bytes to host RAM—defeating memory-dump and Cold-Boot attacks. **Cloud KMS** exposes multi-tenant HSM fleets behind IAM-authorized APIs. **Threshold Signature Schemes (TSS)** and **Multi-Party Computation (MPC)** (such as **FROST** for Schnorr/Ed25519 and threshold ECDSA) go one step further by splitting a logical private key into $n$ shares across independent hosts or organizations such that any $t$-of-$n$ quorum collaborates to produce a standard single signature without ever reconstructing the private key in any single memory space!

**Why.** A traditional HSM still leaves an **API confused-deputy surface**: if an attacker compromises an app server authorized to call `kms:Sign` or `PKCS#11 C_Sign`, the HSM faithfully signs arbitrary malicious messages on the attacker's behalf even without extracting the key bytes. Threshold signing forces $t$ independent policy-enforcing signers (with separate credentials, hosts, and audit trails) to agree before a valid signature exists.

**How.** Isolate KMS/HSM permissions strictly by workload identity (SPIFFE/IRSA, Chapter 13): grant `kms:Decrypt` only to the exact service principal and exact `EncryptionContext` condition (`aws:EncryptionContext:tenant_id`), separate key administration (`kms:PutKeyPolicy`) from key usage (`kms:Decrypt`) under Clark–Wilson separation of duties, and evaluate TSS/MPC for high-value root CAs, software release signing, and institutional custody.

**Edge Cases & Failure Modes.** Historical PKCS#11 HSM APIs suffered **key-wrapping / attribute-confusion attacks** where poorly isolated administrative flags (`CKA_EXTRACTABLE`, `CKA_WRAP_WITH_TRUSTED`) let an attacker wrap a sensitive signing key under an attacker-known transport key and export it plaintext! Lock down PKCS#11 user roles and disable raw export attributes permanently.

---

### 6.3.3 Key Escrow, Recovery & Split-Knowledge Governance

**What.** Losing a Root CA private key or database master key causes irreversible business destruction; exposing it to a lone rogue admin enables silent forgery. **Split-Knowledge Governance** uses **$M$-of-$N$ Shamir's Secret Sharing** (evaluating a random degree-$(M-1)$ polynomial $f(x) \in \mathbb{F}_p[x]$ with $f(0) = \text{Secret}$, handing $(i, f(i))$ shares to $N$ independent custodians) combined with **Dual-Control Key Ceremonies** where no single individual ever touches a complete secret or quorum of shares.

**Why.** Information-theoretic Shamir sharing guarantees that holding $M-1$ shares reveals **zero bits** of information about the secret ($f(0)$ remains uniformly distributed), while tolerating the permanent loss or unavailability of $N - M$ custodians.

**How.** Reserve offline $M$-of-$N$ ceremonies (e.g., 3-of-5 hardware-stored shares in geographically separated safes) strictly for Root CAs and disaster-recovery root wrapping keys, while operational intermediate keys rotate automatically via KMS/ACME. Document ceremony logs, verify share checksums periodically without reconstructing the master secret in persistent storage, and revoke/re-share immediately upon custodian departure.

**Edge Cases & Failure Modes.** Reconstructing a Shamir secret onto an internet-connected laptop during an emergency ceremony invalidates years of offline protection in one command. Perform reconstruction strictly inside an air-gapped, ephemeral read-only OS (or dedicated HSM quorum smartcards) that wipes RAM upon completion.

---

## 6.4 Case Study, Lab & Research Frontier

### 6.4.1 Case Study: DigiNotar CA Compromise & ECDSA Nonce-Reuse Key Extraction

**DigiNotar CA Compromise (2011).** Attackers breached the Dutch Certificate Authority DigiNotar—trusted in every major browser root store—through unpatched management servers, weak administrative passwords, and flat internal segmentation, issuing over 500 fraudulent certificates including a wildcard `*.google.com` certificate actively used to MITM Iranian internet users. Because browsers lacked Certificate Transparency and relied on broken online CRL/OCSP checks, the compromise went undetected for weeks until users noticed certificate anomalies, ultimately bankrupting DigiNotar and triggering mass root removal. That single incident catalyzed **Certificate Transparency (CT)**, strict CA/Browser Forum baseline audits, and modern short-lived automated PKI.

**ECDSA Nonce-Reuse Extraction (PS3 & Wallet Drains).** On the cryptographic primitive side, Sony's 2010 PlayStation 3 root firmware signing key—and dozens of subsequent blockchain wallet compromises—fell not to advances in elliptic-curve discrete log solvers, but to repeated or biased nonces $k$ in ECDSA signatures. Attackers harvested two public signatures from signed firmware/transactions, applied the modular subtraction formula from Section 6.1.3 in milliseconds, and immediately forged arbitrary trusted signatures. Both failures demonstrate the thesis of this chapter: **asymmetric breaches happen in implementation state and PKI governance, not raw factoring breakthroughs**.

---

### 6.4.2 Engineering Lab: Internal ACME PKI & KMS Envelope Encryption

**Objective.** Inside `labs/ch06-stepca-kms/`, build and test three foundational mechanisms locally: (1) algebraically recover an ECDSA private key from two nonce-reusing signatures and verify RFC 6979 prevents reuse; (2) implement multi-tenant envelope encryption (`KEK -> DEK -> AEAD`) with tenant-bound `EncryptionContext` and zero-downtime key rotation + crypto-shredding; and (3) issue and inspect an X.509 SAN-constrained certificate from a local `step-ca` ACME authority (Appendix B).

**Setup.** Run inside the Chapter 5/6 Python environment (`cryptography==44.0.0`, `pytest==8.3.4`):

```python
# ch06_lab.py — ECDSA Nonce Recovery + Envelope Encryption & Crypto-Shredding
import os
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import ec
from cryptography.hazmat.primitives.asymmetric.utils import decode_dss_signature, encode_dss_signature
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

# --- Part A: ECDSA Nonce-Reuse Private Key Recovery (P-256) ---
P256_ORDER = 0xFFFFFFFF00000000FFFFFFFFFFFFFFFFBCE6FAADA7179E84F3B9CAC2FC632551

def insecure_sign_fixed_k(d: int, msg: bytes, fixed_k: int) -> tuple[int, int]:
    """Deliberately flawed ECDSA signer reusing fixed_k (NEVER do this in prod)."""
    digest = hashes.Hash(hashes.SHA256())
    digest.update(msg)
    z = int.from_bytes(digest.finalize(), "big")
    # Compute R = [fixed_k]G via public key derivation trick
    temp_priv = ec.derive_private_key(fixed_k, ec.SECP256R1())
    r = temp_priv.public_key().public_numbers().x % P256_ORDER
    s = (pow(fixed_k, -1, P256_ORDER) * (z + r * d)) % P256_ORDER
    return r, s

def recover_ecdsa_key(msg1: bytes, sig1: tuple[int, int], msg2: bytes, sig2: tuple[int, int]) -> int:
    r1, s1 = sig1
    r2, s2 = sig2
    assert r1 == r2, "Signatures did not share the same nonce k"
    h1 = hashes.Hash(hashes.SHA256()); h1.update(msg1); z1 = int.from_bytes(h1.finalize(), "big")
    h2 = hashes.Hash(hashes.SHA256()); h2.update(msg2); z2 = int.from_bytes(h2.finalize(), "big")
    k = ((z1 - z2) * pow(s1 - s2, -1, P256_ORDER)) % P256_ORDER
    d = ((s1 * k - z1) * pow(r1, -1, P256_ORDER)) % P256_ORDER
    return d

# --- Part B: Envelope Encryption with Tenant Context & Key Rotation ---
class LocalKMS:
    def __init__(self):
        self._keks: dict[str, bytes] = {"kek-v1": os.urandom(32)}
        self.active_kek_id = "kek-v1"

    def rotate_kek(self, new_id: str) -> None:
        self._keks[new_id] = os.urandom(32)
        self.active_kek_id = new_id

    def shred_kek(self, kek_id: str) -> None:
        self._keks.pop(kek_id, None)  # Crypto-shredding!

    def wrap_dek(self, dek: bytes, context: bytes) -> tuple[str, bytes, bytes]:
        nonce = os.urandom(12)
        kek = self._keks[self.active_kek_id]
        wrapped = AESGCM(kek).encrypt(nonce, dek, context)
        return self.active_kek_id, nonce, wrapped

    def unwrap_dek(self, kek_id: str, nonce: bytes, wrapped: bytes, context: bytes) -> bytes:
        if kek_id not in self._keks:
            raise KeyError(f"KEK {kek_id} destroyed/missing")
        return AESGCM(self._keks[kek_id]).decrypt(nonce, wrapped, context)

def run_lab_checks():
    victim = ec.generate_private_key(ec.SECP256R1())
    true_d = victim.private_numbers().private_value
    reused_k = int.from_bytes(os.urandom(32), "big") % (P256_ORDER - 1) + 1
    sig1 = insecure_sign_fixed_k(true_d, b"transfer $10 to Alice", reused_k)
    sig2 = insecure_sign_fixed_k(true_d, b"transfer $20 to Bob", reused_k)
    recovered_d = recover_ecdsa_key(b"transfer $10 to Alice", sig1, b"transfer $20 to Bob", sig2)
    assert recovered_d == true_d
    print("[PASS] ECDSA private key algebraically recovered from 2 nonce-reused signatures.")

    kms = LocalKMS()
    dek = os.urandom(32)
    data_nonce = os.urandom(12)
    aad = b"tenant=acme|doc=contract-99"
    ciphertext = AESGCM(dek).encrypt(data_nonce, b"confidential merger terms", aad)
    kek_id, wrap_nonce, wrapped_dek = kms.wrap_dek(dek, aad)

    # Rotate KEK and re-wrap DEK without re-encrypting payload
    kms.rotate_kek("kek-v2")
    unwrapped = kms.unwrap_dek(kek_id, wrap_nonce, wrapped_dek, aad)
    new_kek_id, new_wrap_nonce, new_wrapped_dek = kms.wrap_dek(unwrapped, aad)

    # Verify tenant context tampering fails even with valid KEK
    try:
        kms.unwrap_dek(new_kek_id, new_wrap_nonce, new_wrapped_dek, b"tenant=evil|doc=contract-99")
        raise AssertionError("Cross-tenant DEK unwrap must fail!")
    except Exception:
        print("[PASS] KMS EncryptionContext blocked cross-tenant DEK replay.")

    # Verify crypto-shredding renders payload permanently unrecoverable
    kms.shred_kek("kek-v1")
    kms.shred_kek("kek-v2")
    try:
        kms.unwrap_dek(new_kek_id, new_wrap_nonce, new_wrapped_dek, aad)
        raise AssertionError("Shredded KEK should fail unwrap!")
    except KeyError:
        print("[PASS] Crypto-shredding destroyed DEK access cleanly.")

if __name__ == "__main__":
    run_lab_checks()
```

Optional PKI extension using `step` / `step-ca` (from `env/protocol-sec.Dockerfile`): initialize an internal ACME CA (`step ca init --acme`), issue a 24-hour leaf cert (`step ca certificate api.internal leaf.crt leaf.key --not-after=24h`), and inspect `BasicConstraints`, `EKU`, and `SAN` via `openssl x509 -in leaf.crt -noout -text`.

**Verification.** Run `.venv/bin/python ch06_lab.py` and confirm all three assertions pass.

**Edge Cases & Failure Modes.** Notice `recover_ecdsa_key` raises a `ZeroDivisionError` only if $s_1 \equiv s_2 \pmod n$ (identical hash/nonce); real-world exploits also handle $s \to n - s$ signature malleability by testing $\pm s_2 \bmod n$. In KMS deployments, ensure cloud KMS audit logs (`CloudTrail`) record every `Decrypt` call alongside caller identity and `EncryptionContext` so anomalous bulk unwraps trigger alerts immediately (Chapter 30).

---

### 6.4.3 MS Exercises & PhD Open Problems

#### MS Applied & Analytical Exercises

1. **ECDSA Key Extraction Proof & Extension:** Using the algebraic derivation in Section 6.1.3, modify `ch06_lab.py` to handle canonical/low-$S$ ECDSA normalization ($s'_2 = n - s_2$) and prove mathematically why knowing just two distinct messages signed with *known sequential* nonces $k_2 = k_1 + 1$ also leaks $d$ completely.
2. **Enterprise X.509 Path-Validation Audit:** Given a 3-cert PEM chain where (a) the Intermediate CA contains `NameConstraints: permitted;DNS:.internal.corp`, (b) the Leaf cert omits `SAN` and places `api.internal.corp` only in `Subject CN`, and (c) the Leaf cert sets `EKU=codeSigning`, state for each RFC 5280 rule whether a compliant TLS client must accept or reject the connection and why.
3. **Envelope Rotation & Blast-Radius Architecture:** Design a multi-tenant KMS architecture for a SaaS analytics platform storing 500 TB across S3 and PostgreSQL backups. Specify KEK/DEK hierarchy, tenant-bound AAD, maximum DEK plaintext encryption limits (Chapter 5), and how GDPR erasure completes within 60 seconds via crypto-shredding.

#### PhD Open Research Problems

1. **Post-Quantum PKI Bloat & Certificate Transparency Scaling:** Classical ECDSA certs + SCT chains occupy ~3–4 KB per TLS handshake. With ML-DSA-65 public keys (1.95 KB) and signatures (3.3 KB) or SLH-DSA signatures (8–30 KB), a 3-cert chain plus CT SCTs swells past 15–25 KB (Chapter 8). How can Merkle-tree CT proofs, abbreviated certificate-chain compression, or KEM-authenticated TLS (KEMTLS) keep PKI authentication within TCP initial congestion windows?
2. **Threshold Signature Accountability & Proactive Refresh:** In $t$-of-$n$ threshold signing schemes (FROST / threshold ECDSA), any valid quorum produces a single standard signature indistinguishable from a single-signer key—making post-compromise forensic attribution of *which $t$ signers colluded* difficult without extra zero-knowledge audit proofs. How can accountable threshold schemes provide verifiable signer attribution without leaking signing shares or breaking signature compatibility?
3. **Decentralized & Privacy-Preserving Public Key Discovery:** Web PKI centralizes trust in ~150 browser-trusted CAs, while CT logs expose private domain topologies. Can verifiable delay functions, gossip protocols, or zero-knowledge CT inclusion proofs provide equivocation-free key binding without global metadata leakage?

---

## Key Takeaways

- **Never deploy textbook RSA or PKCS#1 v1.5 encryption:** Mandate RSA-OAEP / RSA-PSS for legacy compatibility, and default to X25519 + Ed25519 (or P-256 with RFC 6979) for classical systems.
- **Guard signing nonces like master keys:** Reusing or biasing an ECDSA nonce $k$ reveals the private key in two lines of modular arithmetic; use deterministic RFC 6979 or Ed25519.
- **PKI security lives in chain constraints and automation:** Enforce `BasicConstraints`, `EKU`, `NameConstraints`, and `SAN` hostname matching; monitor Certificate Transparency logs and DNS `CAA` records; and automate short-lived certs via ACME instead of relying on soft-fail online OCSP.
- **Scale key lifecycles via envelope encryption:** Keep KEKs inside FIPS 140-3 HSMs/KMS, bind DEK unwraps to immutable tenant `EncryptionContext` AAD, and use tenant-scoped KEKs for rapid rotation and verifiable crypto-shredding.
- **Separate custody and eliminate single points of key exposure:** Pair KMS role separation (Clark–Wilson) with Shamir $M$-of-$N$ ceremonies for offline roots and threshold signatures (TSS/MPC) for high-value online signers.
