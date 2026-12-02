# Chapter 5: Symmetric Cryptography, Hashes & Side-Channel Resistance

> **Part:** Part II — Applied & Modern Cryptography
> **Thesis:** Most real-world cryptographic failures stem not from broken primitives like AES or SHA-256, but from unauthenticated modes, nonce reuse, weak randomness, and side-channel leaks.
> **Target Depth:** Graduate Textbook + Senior Security Engineering Reference (~4,800 words)
> **Prerequisites:** Chapter 3, especially Section 3.3.2 (Computational Security Games)
> **Sets Up:** Chapters 6–8 (PKI, TLS, PQC), Chapters 9–10 (Passwords, Tokens)

---

A service can use AES-256, obtain a clean vulnerability scan, and still disclose every encrypted customer record. The cipher may remain cryptographically sound while the application repeats a nonce, exposes padding errors, or decrypts a tenant's ciphertext under another tenant's authority. Increasing the key length does nothing to repair these failures: the violated assumption concerns the construction or its surrounding state machine, not exhaustive key search.

Symmetric cryptographic engineering therefore begins with a property-assumption pair: **confidentiality and ciphertext integrity hold against an adaptive attacker, assuming secret keys, construction-specific nonce discipline, authenticated context, and no unauthorized plaintext release**. Chapter 3, Section 3.3.2 supplies the IND-CPA, IND-CCA2, EUF-CMA, and SUF-CMA games and the advantage notation used here. This chapter applies those foundations rather than proving them again. Its central task is translating formal assumptions into enforceable API contracts, persistent state, negative tests, and operational limits.

---

## 5.1 Symmetric Encryption & Authenticated Encryption (AEAD)

Encryption transforms bytes; a secure storage or messaging format must additionally bind those bytes to their intended context. Authenticated encryption is the default for new application designs, not an optional upgrade after confidentiality has been implemented.

### 5.1.1 Block Ciphers, PRPs/PRFs & Modes of Operation (CTR, CBC, XTS)

**What.** AES is a keyed permutation on 128-bit blocks with 128-, 192-, or 256-bit keys (FIPS 197). A pseudorandom permutation (PRP) models its behavior as computationally indistinguishable from a uniformly selected permutation; a pseudorandom function (PRF) permits outputs that need not be invertible. A mode of operation turns a block primitive into encryption for longer messages. AES's block size remains 128 bits even with a 256-bit key.

**Why (Formal & Adversarial Lens).** Electronic Codebook (ECB) encrypts equal blocks identically. An attacker distinguishing two equal-block messages from two unequal-block messages violates IND-CPA without recovering the key. CBC computes $C_i=E_k(P_i\oplus C_{i-1})$, with $C_0=IV$; its IV must be unpredictable when the attacker chooses plaintext. CTR computes $C_i=P_i\oplus E_k(\mathrm{counter}_i)$; every counter block must be unique under the key. Predictable CTR counters are acceptable; repeated ones are not. Confusing CBC's unpredictability requirement with CTR's uniqueness requirement is a recurring design error.

**How.** For legacy CBC interoperability, generate a fresh unpredictable IV and authenticate the complete encoded header, IV, and ciphertext using an independent MAC key. Verify the MAC **before** decryption or unpadding. CTR needs equivalent authentication because flipping a ciphertext bit flips its plaintext counterpart. Neither raw mode provides IND-CCA2 security.

CBC exposes a deeper failure when padding validity becomes observable. Since $P_i=D_k(C_i)\oplus C_{i-1}$, modifying the previous block controls the padding of the current plaintext block. Adaptive valid/invalid queries recover $D_k(C_i)$ one byte at a time, then recover $P_i$. An attacker controlling the IV can recover the first block too; an immutable IV can limit that particular step. Section 5.4.2 implements the attack locally.

**Edge Cases & Failure Modes.** XTS-AES (SP 800-38E) is tweakable storage encryption, typically binding encryption to a sector position. It handles disk sectors efficiently but does not authenticate sectors, prevent rollback, or hide repeated writes' structure as a general message scheme would. Full-disk encryption protects a powered-off stolen device, not an authorized process reading mounted files. Never replace an application AEAD with XTS because the underlying disk already uses it.

---

### 5.1.2 AEAD Constructions (AES-GCM, ChaCha20-Poly1305, AES-GCM-SIV)

**What.** AEAD accepts a key $k$, nonce $N$, associated data $A$, and plaintext $m$, returning ciphertext plus a tag. Decryption returns the plaintext or rejection, denoted $\bot$. Associated data is authenticated but visible: tenant ID, object ID, format version, and generation number often belong there. Integrity means rejecting fresh unauthorized ciphertexts; it does not automatically mean preventing replay.

**Why.** AES-GCM combines CTR encryption with GHASH authentication (SP 800-38D). With $H=E_k(0^{128})$, a full tag has the form $T=E_k(J_0)\oplus\mathrm{GHASH}_H(A,C)$. Repeating a nonce repeats the counter keystream and tag mask. Ciphertext XOR then reveals plaintext XOR; tag differences expose polynomial equations in $H$. In a suitable one-block, equal-length case, the equation directly determines $H$; longer transcripts can leave candidates requiring further observations. Recovering this authentication subkey enables forgery in affected contexts, but is **not** recovery of the AES master key.

ChaCha20-Poly1305 (RFC 8439) combines an add-rotate-XOR stream cipher with a polynomial one-time authenticator. Nonce reuse repeats both keystream and Poly1305 key material. AES-GCM-SIV (RFC 8452) derives per-nonce subkeys and a synthetic IV from authenticated content. Repetition is less catastrophic, but leaks equality for identical nonce, plaintext, and AAD and remains subject to usage bounds.

**How.** Prefer integrated AEAD over hand-composed Encrypt-then-MAC. If composition is unavoidable, use separate keys and authenticate an unambiguous encoding of all relevant fields. The receiver must obtain expected identity and object context from trusted routing or storage metadata, not simply believe attacker-supplied AAD.

```mermaid
flowchart LR
    M["Plaintext (trusted writer)"] --> E["AEAD encrypt"]
    K["Secret key (selected version)"] --> E
    N["Nonce (unique under key)"] --> E
    A["AAD: tenant, object, version"] --> E
    E --> W["Envelope: header, nonce, ciphertext, tag"]
    W --> D["AEAD decrypt and verify"]
    K --> D
    X["Expected AAD (trusted context)"] --> D
    D --> V{"Tag and context valid?"}
    V -->|"Yes"| P["Release plaintext"]
    V -->|"No"| R["Reject (no plaintext release)"]
```

| Construction | Confidentiality assumptions | Integrity | Nonce or IV requirement | Production role and failure boundary |
|---|---|---|---|---|
| ECB | Equal blocks disclose equality | None | No IV | Do not use for application messages |
| CBC | IND-CPA with suitable unpredictable IV | None alone | Fresh unpredictable IV | Legacy only with Encrypt-then-MAC; padding oracle otherwise |
| CTR | IND-CPA with distinct counter blocks | None alone | Unique nonce and nonwrapping counter | Legacy only with authentication; repeated keystream leaks plaintext XOR |
| GCM | Nonce-respecting confidentiality | Integrated tag | Unique nonce per key; prefer 96 bits | Fast with AES hardware; reuse permits severe forgery attacks |
| GCM-SIV | Misuse-resistant bounds; equality leakage on repetition | Integrated tag | 96-bit nonce; still avoid repetition | Useful when accidental reuse is a realistic risk; not unlimited misuse |
| ChaCha20-Poly1305 | Nonce-respecting confidentiality | Integrated tag | Unique 96-bit nonce per key | Strong software performance; reuse breaks stream and authentication assumptions |

**Edge Cases & Failure Modes.** Standard AEAD security does not imply **key commitment**: a ciphertext need not identify a unique key under which it can verify. This matters in multi-key trial decryption and adversarial key-selection systems. Use explicit key identifiers with authenticated binding, avoid ambiguous trial-decrypt routing, and use a vetted committing construction when the threat model requires one. AES-GCM-SIV's nonce-misuse resistance does not automatically establish commitment.

Use full 128-bit tags in ordinary application formats. Truncation reduces forgery margins, especially with many verification attempts. NIST's GCM limits include a per-message plaintext ceiling of $2^{39}-256$ bits and stricter aggregate conditions; application limits should be much smaller. Streaming APIs that expose provisional plaintext before tag verification require quarantine until finalization. Otherwise an application can process unauthenticated instructions even though the library eventually reports failure.

---

### 5.1.3 OWASP A04:2025 Cryptographic Failures in Production

**What.** OWASP A04:2025 groups failures in cryptographic protection, including missing encryption, inappropriate algorithms, exposed keys, and incorrect construction parameters. The useful audit unit is the entire data path: key origin, encryption invocation, serialization, transport, storage, decryption, and error handling.

**Why.** A static IV can leak equal first blocks in CBC or repeat CTR/GCM keystreams. Custom XOR and rolling ciphers often expose enough known plaintext to reconstruct a repeating mask. A hardcoded AES key in a mobile binary makes secrecy depend on distributing a secret to the attacker. These defects invalidate assumptions before any cryptanalytic attack on AES begins.

**How.** Inventory algorithm, mode, key length, tag length, nonce allocator, library backend, data lifetime, and key owner for each encrypted field. Trace both callers and deployed configuration. A source match for `AES` neither proves encryption is active nor proves the mode is safe. Retire RC4 and 3DES for new protection; avoid SHA-1 for collision-sensitive signatures. A collision attack on SHA-1 is not automatically an HMAC-SHA1 forgery, but legacy exceptions still need explicit interoperability justification and migration ownership.

Version the ciphertext format and use an authenticated algorithm identifier. Write new records only in the approved format; migrate old records through a controlled reader that never interprets an AEAD failure as permission to retry unauthenticated CBC.

**Edge Cases & Failure Modes.** Encryption does not hide record length, access frequency, tenant identifiers in AAD, or secrets copied to logs. A migration can leave plaintext in caches, indexes, backups, and dead-letter queues. Test the complete storage workflow and forbid secret-bearing telemetry; changing a database column's encryption function is not evidence that all copies are protected.

---

## 5.2 Cryptographic Hashes, MACs & Key Derivation

A digest identifies content; a MAC authenticates content under a shared secret; a KDF derives keys for distinct purposes. Treating these operations as interchangeable creates protocols that appear consistent while defending the wrong property.

### 5.2.1 Collision, Preimage Resistance & Sponge vs. Merkle–Damgård (SHA-2, SHA-3, BLAKE3)

**What.** Preimage resistance asks whether an attacker can find an input for a selected digest. Second-preimage resistance starts with a given message and asks for another with the same digest. Collision resistance lets the attacker choose both messages. For an ideal $n$-bit digest, generic classical work is approximately $2^n$ for preimages and $2^{n/2}$ for collisions; these are models, not universal guarantees for every real construction.

**Why.** SHA-256's Merkle–Damgård construction exposes its final chaining state as the digest. Given $H(m)$ and the length of $m$, an attacker can compute $H(m\parallel\mathrm{pad}(m)\parallel x)$ without knowing $m$. This **length extension** does not invert SHA-256 or create a collision. It does undermine protocols that mistake a secret-prefix digest for a MAC.

SHA-3 (FIPS 202) uses a sponge with hidden capacity state, so its output does not expose the state needed for that classic continuation attack. BLAKE3 uses a tree construction with explicit flags, chunk counters, and root-output processing; its standard digest is likewise not a Merkle–Damgård continuation state. Neither fact turns an unkeyed digest into an authenticator.

**How.** Use SHA-256 or an approved SHA-3 variant for ordinary digests; use BLAKE3 where its performance, keyed modes, and platform policy fit. Specify algorithm and output length in content-addressed formats. Chapter 25 applies hashes to supply-chain artifacts, but a matching hash proves correspondence to an expected digest—not who authorized that digest.

**Edge Cases & Failure Modes.** Hashing ambiguous serialization authenticates ambiguity: concatenating `ab` with `c` yields the same bytes as `a` with `bc`. Use length prefixes or a fixed canonical encoding. SHA-256 is deliberately fast and therefore inappropriate as a standalone password-storage function; Chapter 9 addresses memory-hard password hashing and offline guessing costs. Quantum work factors and migration choices belong in Chapter 8.

---

### 5.2.2 MACs, HMAC, Poly1305 & Timing-Safe Verification

**What.** A MAC lets parties sharing a secret authenticate messages. HMAC nests inner and outer keyed hashing, $H((k'\oplus opad)\parallel H((k'\oplus ipad)\parallel m))$ (RFC 2104). Poly1305 evaluates a polynomial using constrained key material and a one-time additive mask. Its secure use depends on one-time key discipline supplied by the surrounding construction.

**Why.** `H(key || message)` using SHA-256 admits length-extension attacks if the attacker guesses the key length. HMAC's outer keyed operation prevents the exposed digest from serving as the continuation state of that secret-prefix construction. Under Chapter 3's EUF-CMA lens, the adversary must not produce a fresh valid message-tag pair despite chosen-message queries. Replay of an old valid pair lies outside that freshness property and needs protocol state.

**How.** The following Python 3.11+ example authenticates exact bytes and performs timing-safe equality for fixed-size byte tags. Production callers additionally enforce transport size limits and request freshness.

```python
# Standard library only.
import hmac
import secrets

mac_key = secrets.token_bytes(32)
message = b"billing-webhook/v1\x00event-0042\x00amount=12500"
tag = hmac.digest(mac_key, message, "sha256")

def verify_mac(key: bytes, data: bytes, supplied: bytes) -> bool:
    return len(supplied) == 32 and hmac.compare_digest(
        hmac.digest(key, data, "sha256"), supplied
    )

assert verify_mac(mac_key, message, tag)
assert not verify_mac(mac_key, message + b"0", tag)
```

**Edge Cases & Failure Modes.** `compare_digest` does not make the entire request path constant-time. Length checks, parsing, key lookup, rate limits, and error responses remain observable. Fixed public tag-length validation is acceptable; secret-dependent early exits are not. Do not use standalone Poly1305 with a static key for a webhook stream. Because either HMAC participant can forge messages, a MAC does not provide third-party-verifiable attribution like Chapter 6's signatures. Chapter 10 handles token claims, audiences, and replay separately.

---

### 5.2.3 KDFs (HKDF) & Domain Separation

**What.** HKDF (RFC 5869) separates **Extract**, producing a pseudorandom key from input keying material and salt, from **Expand**, producing application-specific bytes using an `info` string. For SHA-256, expansion is limited to $255\times32$ bytes per invocation. A salt may be public; it is not an encryption key.

**Why.** Using the same key for encryption, MACs, and unrelated protocols couples assumptions and expands compromise. Domain separation binds derived material to purpose, version, algorithm, tenant, and direction. HKDF cannot manufacture entropy from a password: low-entropy input remains guessable. Derive from high-entropy master material or a properly established shared secret; route password processing to Chapter 9.

**How.** Save this reference as `ch05_aead.py` (Python 3.11+, `cryptography`). The example uses a fresh 256-bit salt to derive a per-record key and a fresh 96-bit nonce. It binds trusted object context and all format parameters into AAD. The caller selects the secret master-key version; production envelopes need an authenticated key-version field and an approved key resolver.

```python
# ch05_aead.py; requires cryptography.
import json
import secrets
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives.ciphers.aead import AESGCM, ChaCha20Poly1305

SUITES = {"AES-256-GCM": AESGCM, "CHACHA20-POLY1305": ChaCha20Poly1305}

def encode_context(tenant: str, object_id: str, generation: int) -> bytes:
    if not tenant or not object_id or type(generation) is not int or generation < 0:
        raise ValueError("invalid trusted context")
    return json.dumps([tenant, object_id, generation],
                      ensure_ascii=True, separators=(",", ":")).encode("ascii")

def derive(master: bytes, salt: bytes, purpose: bytes) -> bytes:
    if len(master) != 32 or len(salt) != 32:
        raise ValueError("key or salt length")
    return HKDF(algorithm=hashes.SHA256(), length=32, salt=salt,
                info=b"cyber-foundations/ch05/v1/" + purpose).derive(master)

def seal(master: bytes, context: bytes, plaintext: bytes,
         suite: str = "AES-256-GCM") -> dict:
    cipher_type = SUITES[suite]  # Trusted configuration, not algorithm negotiation.
    salt, nonce = secrets.token_bytes(32), secrets.token_bytes(12)
    purpose = b"record-encryption/" + suite.encode("ascii")
    aad = b"CF05/v1\x00" + purpose + b"\x00" + salt + nonce + context
    key = derive(master, salt, purpose)
    ciphertext = cipher_type(key).encrypt(nonce, plaintext, aad)
    return {"version": 1, "suite": suite, "salt": salt,
            "nonce": nonce, "ciphertext": ciphertext}

def open_record(master: bytes, context: bytes, record: dict,
                expected_suite: str = "AES-256-GCM") -> bytes:
    if record["version"] != 1 or record["suite"] != expected_suite:
        raise ValueError("unsupported format")
    salt, nonce = record["salt"], record["nonce"]
    if len(salt) != 32 or len(nonce) != 12:
        raise ValueError("malformed envelope")
    purpose = b"record-encryption/" + expected_suite.encode("ascii")
    aad = b"CF05/v1\x00" + purpose + b"\x00" + salt + nonce + context
    key = derive(master, salt, purpose)
    return SUITES[expected_suite](key).decrypt(nonce, record["ciphertext"], aad)

if __name__ == "__main__":
    master = secrets.token_bytes(32)  # Supply through a secret manager in production.
    context = encode_context("tenant-a", "invoice-42", 7)
    for suite in SUITES:
        record = seal(master, context, b"amount=12500", suite)
        assert open_record(master, context, record, suite) == b"amount=12500"
    print("AEAD round trips passed")
```

An independent webhook MAC key would use an `info` purpose such as `webhook-authentication/HMAC-SHA256`, never the encryption purpose. A legacy construction requiring an IV-generation key gets another label; deriving that key does not itself generate unpredictable CBC IVs or allocate unique counters.

**Edge Cases & Failure Modes.** This in-memory envelope deliberately omits a network parser. Add strict byte-type validation, bounded lengths, canonical base64 encoding, and rejection of duplicate JSON keys at that boundary. Catch `InvalidTag` to return one generic authentication failure, never plaintext or a legacy fallback. Per-record derivation reduces shared-key nonce pressure but does not survive cloned RNG state that repeats both salt and nonce. Replays remain valid unless trusted generation state rejects stale records.

---

## 5.3 Randomness & Implementation Side Channels

A proof models random coins and primitive evaluation abstractly. Production must provide the randomness and execute the primitive without turning secret-dependent behavior into an attacker-visible transcript.

### 5.3.1 Entropy Sources, OS CSPRNGs & Fork/VM-Snapshot Pitfalls

**What.** Entropy describes uncertainty available to the adversary; a cryptographically secure pseudorandom number generator expands a protected seed into computationally unpredictable output. Simulation generators such as Mersenne Twister are deterministic and designed for statistical usefulness, not state-recovery resistance.

**Why.** Unpredictable keys require sufficient entropy. Nonces often require only uniqueness, but their allocation is global **per key**, not per process. For $q$ uniformly selected 96-bit nonces under one key, collision probability is approximately $q(q-1)/2^{97}$ while collisions remain rare. At $q=2^{32}$ it is about $2^{-33}$, not a comfortable default for every fleet or risk budget. Aggregate message length and forgery attempts impose additional limits.

**How.** Use Python `secrets`, Linux `getrandom`, or platform APIs such as Apple's `SecRandomCopyBytes`. For deterministic allocation, lease nonoverlapping counter ranges durably and combine them with a provably unique key epoch or writer identifier. Commit allocation before ciphertext becomes observable; unused gaps after crashes are safe, reissued values are not. Meter encryptions and rotate before an application-defined usage ceiling.

**Edge Cases & Failure Modes.** Forking clones user-space PRNG buffers and counters, though ordinary OS-backed randomness is not simply a forked Python generator. VM snapshots can duplicate the kernel RNG, keys, and persistent counters together. Require clone-aware reseeding and a fresh encryption key or externally allocated epoch after restore. A random startup prefix drawn from the same restored state offers no independence. Never substitute `random.getrandbits` or a timestamp when the OS RNG is unavailable; fail closed and diagnose provisioning.

---

### 5.3.2 Timing, Cache & Power/EM Side-Channel Attacks

**What.** Side channels reveal information through execution time, cache occupancy, power consumption, or electromagnetic emissions. A constant-time implementation aims to keep instruction flow and memory access independent of secrets under a specified leakage model; it does not mean every request takes identical wall-clock time.

**Why.** AES T-table implementations index tables using secret-dependent intermediate bytes. A colocated adversary observing cache effects can infer key information without breaking AES's PRP assumption. A comparison loop returning at the first unequal secret byte leaks prefix length. Physical observers can correlate power traces with intermediate values even when memory accesses are fixed.

**How.** Use vetted native backends with AES-NI on suitable x86 systems or corresponding ARM cryptographic instructions, rather than hand-written Python AES. Bitslicing evaluates Boolean circuits without secret-indexed lookup tables. Masking splits intermediates into randomized shares to reduce physical leakage; it requires fresh randomness and careful handling of glitches and share recombination. These are backend engineering techniques, not application snippets to implement casually.

**Edge Cases & Failure Modes.** Hardware acceleration is not a universal side-channel proof. Fault injection, transient execution, shared resources, and physical leakage can remain relevant. Compiler transformations can reintroduce branches or change instruction behavior. Review the actual release binary, target hardware, provider configuration, and fallback path. Statistical timing tests can detect leakage under tested conditions but cannot certify its absence; constant-time verification also has a scoped model. Chapter 16 extends the hardware threat boundary.

---

### 5.3.3 Misuse-Resistant Cryptographic APIs (Google Tink, libsodium)

**What.** High-level APIs package algorithms, parameter selection, key versions, and serialization into a reviewed contract. Google Tink's AEAD and keysets centralize these choices. Libsodium provides authenticated boxes, secretstream, and XChaCha20-Poly1305, whose 192-bit nonce makes random nonce allocation more forgiving than a 96-bit nonce.

**Why.** Every caller asked to select padding, tag length, and nonce size becomes another potential protocol designer. A misuse-resistant API removes choices that do not serve the application. This is Chapter 1's Economy of Mechanism: minimize unreviewed code, not the number of dependencies at any cost.

**How.** Expose purpose-specific functions such as `encrypt_invoice(tenant, invoice, generation, bytes)` rather than `encrypt(mode, iv, key, bytes)`. Keep keysets access-controlled; distinguish the primary encryption version from retained decrypt-only versions. Prefer a vetted streaming format that authenticates chunk position and termination over inventing independent chunk tags. Enforce size limits before allocation, and authenticate object identity before dispatching plaintext.

**Edge Cases & Failure Modes.** A safe primitive does not make AAD trustworthy, grant authorization, or erase sensitive memory reliably in a garbage-collected runtime. Libsodium's `secretbox` does not accept arbitrary AAD; choose an AEAD API when context binding is required. XChaCha's larger nonce reduces collision risk, not the consequences of deliberately repeating it. Tink key prefixes support routing; they are not a substitute for every required context binding or a universal key-commitment guarantee.

**Reference Anchors.** FIPS 197 and 202; NIST SP 800-38D and 800-38E; RFCs 2104, 5869, 8439, and 8452; OWASP A04:2025; the [PyCA AEAD API documentation](https://cryptography.io/en/stable/hazmat/primitives/aead/). Usage claims must match the selected construction and deployed backend, not merely an algorithm name.

---

## 5.4 Case Study, Lab & Research Frontier

The recurring breach pattern is not insufficient mathematics. It is a protocol or application exposing behavior that the mathematical model excluded.

### 5.4.1 Case Study: AES-GCM Nonce Reuse in TLS/Wi-Fi (KRACK) & Padding Oracle Exploits

**What — Incident Reconstruction.** Vanhoef and Piessens's 2017 [KRACK research](https://www.krackattacks.com/) showed that replaying handshake messages could reinstall an already-used WPA2 key and reset associated packet-number or replay state. CVE-2017-13077 covers pairwise-key reinstallation in the four-way handshake; related CVEs cover other handshake paths. This is a state-machine failure, not an AES cryptanalysis result.

**Why — Missing Invariants.** Wi-Fi modes must be distinguished precisely. WPA2 CCMP uses AES-CCM, **not** AES-GCM. Nonce reuse compromises confidentiality and permits replay-related failures, but does not automatically give CCMP the same forgery mechanism as GCMP. GCMP uses GCM; repeating its nonce can compromise authentication through GHASH relationships as well as confidentiality. Some Linux/Android implementations also reinstalled an all-zero key, an additional implementation failure. Correctly validated HTTPS remains a separate protection layer; KRACK does not itself break TLS encryption.

GCM in TLS similarly depends on record nonce uniqueness under each traffic key. Resetting a record counter while retaining the same key can violate that condition. Chapter 7 explains the actual TLS 1.3 key schedule and sequence-number construction; KRACK should not be described as a TLS vulnerability.

**How — Remediation.** Make installation of a given handshake key idempotent: retransmission must not reset encryption or replay counters. Test handshake loss, duplicate messages, roaming, and restore paths. Rotate keys when state continuity cannot be established, rather than guessing a counter value.

Padding oracles provide the complementary failure pattern. Vaudenay's CBC analysis and later web framework attacks recovered plaintext from externally distinguishable padding outcomes; Lucky Thirteen (CVE-2013-0169) exploited timing differences in TLS CBC processing. Uniform error text alone is insufficient if status, timing, connection closure, or downstream work still distinguish failures. Migrate to AEAD, while retaining Chapter 7's protocol-specific guidance for legacy transport compatibility.

**Edge Cases & Failure Modes.** Replacing CBC with GCM fixes the padding mechanism but introduces a strict nonce invariant. A migration that preserves a static IV as the new nonce substitutes one catastrophic failure for another. Postmortems should identify the exact cipher, observable oracle, key scope, and attacker capabilities—not report that “AES was broken.”

---

### 5.4.2 Engineering Lab: Padding-Oracle Exploit & Migration to AEAD + HKDF

**What — Objective.** Recover a complete local AES-CBC plaintext through a Boolean padding endpoint without reading its key. Then migrate the same payload to Section 5.2.3's AEAD format and prove rejection of modified ciphertext and wrong trusted context. No production endpoints or credentials are required.

**Why.** The deliberately vulnerable endpoint below exposes precisely one bit. Removing HTTP infrastructure keeps the cryptographic mechanism reproducible and separates it from network timing noise. A remote service exposing the same bit through status codes implements the same oracle, subject to access and rate-limit assumptions.

**How — Setup and Exploit.** Save as `ch05_oracle_lab.py` next to `ch05_aead.py`. Create a virtual environment and install `cryptography`; execute only these local files.

```python
# ch05_oracle_lab.py; requires cryptography and ch05_aead.py.
import secrets
from cryptography.exceptions import InvalidTag
from cryptography.hazmat.primitives import padding
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from ch05_aead import encode_context, seal, open_record, SUITES

KEY = secrets.token_bytes(32)  # Endpoint state; the attacker never accesses it.
QUERIES = 0

def cbc_encrypt(message: bytes) -> bytes:
    iv = secrets.token_bytes(16)
    padder = padding.PKCS7(128).padder()
    padded = padder.update(message) + padder.finalize()
    enc = Cipher(algorithms.AES(KEY), modes.CBC(iv)).encryptor()
    return iv + enc.update(padded) + enc.finalize()

def padding_endpoint(packet: bytes) -> bool:
    global QUERIES
    QUERIES += 1
    if len(packet) < 32 or len(packet) % 16:
        return False
    dec = Cipher(algorithms.AES(KEY), modes.CBC(packet[:16])).decryptor()
    plaintext = dec.update(packet[16:]) + dec.finalize()
    unpadder = padding.PKCS7(128).unpadder()
    try:
        unpadder.update(plaintext) + unpadder.finalize()
        return True  # VULNERABLE: distinguishable padding validity.
    except ValueError:
        return False

def recover(packet: bytes, oracle) -> bytes:
    blocks = [packet[i:i+16] for i in range(0, len(packet), 16)]
    recovered = bytearray()
    for previous, target in zip(blocks, blocks[1:]):
        intermediate = bytearray(16)
        forged = bytearray(16)
        for position in range(15, -1, -1):
            pad_value = 16 - position
            for j in range(position + 1, 16):
                forged[j] = intermediate[j] ^ pad_value
            found = False
            for guess in range(256):
                forged[position] = guess
                if not oracle(bytes(forged) + target):
                    continue
                if position == 15:
                    # Exclude accidental padding of length greater than one.
                    check = bytearray(forged)
                    check[14] ^= 1
                    if not oracle(bytes(check) + target):
                        continue
                intermediate[position] = guess ^ pad_value
                found = True
                break
            if not found:
                raise RuntimeError("oracle assumptions not satisfied")
        recovered.extend(a ^ b for a, b in zip(intermediate, previous))
    unpadder = padding.PKCS7(128).unpadder()
    return unpadder.update(bytes(recovered)) + unpadder.finalize()

if __name__ == "__main__":
    message = b"tenant=a;amount=12500;approved=false"
    assert recover(cbc_encrypt(message), padding_endpoint) == message
    print("CBC plaintext recovered; oracle queries:", QUERIES)
    master = secrets.token_bytes(32)
    context = encode_context("tenant-a", "invoice-42", 7)
    for suite in SUITES:
        record = seal(master, context, message, suite)
        assert open_record(master, context, record, suite) == message
        bad = dict(record)
        bad["ciphertext"] = bytes([record["ciphertext"][0] ^ 1]) + record["ciphertext"][1:]
        wrong_context = encode_context("tenant-b", "invoice-42", 7)
        for candidate, aad in [(bad, context), (record, wrong_context)]:
            try:
                open_record(master, aad, candidate, suite)
            except InvalidTag:
                pass
            else:
                raise AssertionError("unauthenticated plaintext accepted")
    print("AEAD tampering and context tests passed")
```

```bash
python3 -m venv .venv
.venv/bin/python -m pip install cryptography
.venv/bin/python ch05_aead.py
.venv/bin/python ch05_oracle_lab.py
```

**Verification.** The attacker recovers each intermediate block using at most roughly 256 trials per byte plus ambiguity checks. Query counts vary with ciphertext randomness. Extend tests to empty input, exactly one block, multi-block payloads, truncated tags, changed salt, and changed generation. Verify that production error mapping never releases plaintext, and that the decrypt path does not retry a legacy cipher after failure.

**Edge Cases & Failure Modes.** This oracle accepts attacker-selected IVs and truncated ciphertexts; document those preconditions instead of assuming every CBC service exposes them. Uniform errors and throttling reduce exploitation opportunities, but do not replace authentication. The endpoint's Python unpadding is intentionally unsafe as a security boundary. The replacement must also enforce freshness: replaying an unchanged AEAD record should fail when trusted application state has advanced its generation.

---

### 5.4.3 MS Exercises & PhD Open Problems

**What.** The exercises connect construction algebra to operational invariants. The research problems ask where current guarantees remain incomplete, not where students should invent replacement ciphers.

**Why.** A round trip demonstrates interoperability; adversarial reasoning must also establish which chosen inputs, repeated states, and leakage observations the defense excludes.

**How — MS Applied & Analytical Exercises.**

1. **Repeated-nonce GHASH forgery:** For two one-block GCM ciphertexts with no AAD, equal lengths, the same nonce, and full tags, derive $T_1\oplus T_2=(C_1\oplus C_2)H^2$ in $GF(2^{128})$. Assume distinct ciphertext blocks. Recover $H$ using field inversion and the unique square root, recover the repeated tag mask, and construct a tag for a chosen one-block ciphertext. Explain why this does not recover the AES key and why unequal lengths change the polynomial.
2. **Nonce budget:** Calculate the random 96-bit nonce collision probability for $10^9$ encryptions under one key. Compare that design with leased counters across 100 writers; specify crash, rollback, and clone behavior before declaring either safer.
3. **Authenticated context:** Extend the lab to reject swapped tenant, object, generation, suite, and key-version fields. Distinguish tag rejection from authorization denial and demonstrate why replay still verifies cryptographically.
4. **Hash versus MAC:** Explain a SHA-256 secret-prefix length-extension attack and implement a local HMAC replacement. Identify which attacker-controlled serialization fields must be canonicalized before authentication.

**How — PhD Open Research Problems.**

1. **Key-committing AEAD:** Design a compositional security definition covering multi-key routing, adversarial key registration, and envelope formats. Evaluate committing constructions' overhead and standardization paths without conflating nonce-misuse resistance with commitment.
2. **Verified constant-time compilation:** Extend Jasmin-style leakage verification or Fiat-Crypto-generated arithmetic into a reproducible build chain covering optimization, assembly, and multiple microarchitectures. State precisely which observations the model excludes and test those exclusions experimentally.
3. **Leakage-resilient primitives:** Investigate constructions tolerating bounded continual leakage and realistic fault injection. Quantify refreshing randomness, state recovery, and performance costs; compare physical measurements with the formal leakage budget.

**Edge Cases & Failure Modes.** An exploit failing under one rate limit is not a proof of confidentiality; a statistical leakage test finding no signal is not a universal constant-time result. Every submission must separate demonstrated behavior, assumptions, untested paths, and the exact security game claimed.

---

## Key Takeaways

- **Choose a construction, not merely an algorithm:** AES does not authenticate CBC, CTR, or XTS data; use AEAD for new application messages.
- **Nonce discipline is a key-scoped systems invariant:** Include all writers, restarts, forks, snapshots, and counter exhaustion in the design.
- **Bind trusted context before releasing plaintext:** Authenticate tenant, object, version, and generation; handle replay with application state.
- **Keep hashing, MACs, and KDFs distinct:** HMAC authenticates, HKDF separates high-entropy keys, and password hardening belongs in Chapter 9.
- **Treat misuse resistance as bounded protection:** GCM-SIV is not unlimited reuse tolerance or automatic key commitment.
- **Audit actual execution and failure paths:** Hardware backends, provisional plaintext, timing, logging, and fallback behavior determine whether formal assumptions survive deployment.
