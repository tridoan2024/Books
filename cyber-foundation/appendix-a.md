# Appendix A: Mathematical & Complexity Primer

> **Part:** Appendices
> **Purpose:** Self-contained mathematical reference supporting Chapters 3, 5–8, 18, 27, and 29 (modular arithmetic, finite fields, probability & security bounds, lattices, information theory, and complexity classes).

---

This appendix collects the core mathematical structures referenced throughout *Cybersecurity Foundations*. Rather than abstract pure-mathematics proofs without context, every definition below highlights the exact security invariant or attack bound that depends on it—from AES-GCM's finite-field polynomial MAC (Chapter 5) and ECDSA nonce recovery (Chapter 6) to lattice-based ML-KEM/ML-DSA (Chapter 8), Byzantine quorum intersection (Chapter 18), and $(\epsilon, \delta)$-differential privacy composition (Chapter 29).

---

## A.1 Modular Arithmetic & Number Theory

### A.1.1 Congruences, Modular Inverses & Euler's Theorem

For a positive integer modulus $n \ge 2$ and integers $a, b \in \mathbb{Z}$, we write $a \equiv b \pmod n$ if $n \mid (a - b)$. The residue classes modulo $n$ form the ring $\mathbb{Z}_n = \{0, 1, \dots, n-1\}$ under addition and multiplication modulo $n$.

An element $a \in \mathbb{Z}_n$ has a multiplicative inverse $a^{-1} \bmod n$ (satisfying $a \cdot a^{-1} \equiv 1 \pmod n$) **if and only if** $\gcd(a, n) = 1$. The **Extended Euclidean Algorithm** computes $(g, x, y)$ such that $ax + ny = g = \gcd(a, n)$ in $O(\log^2 n)$ bit operations; when $g = 1$, $x \bmod n$ is $a^{-1} \bmod n$.

The set of invertible elements forms the multiplicative group $\mathbb{Z}_n^\times$, whose size is **Euler's totient function** $\varphi(n)$:
- For prime $p$: $\varphi(p) = p - 1$.
- For prime power $p^k$: $\varphi(p^k) = p^{k-1}(p - 1)$.
- For RSA modulus $N = p \cdot q$ (distinct primes $p, q$): $\varphi(N) = (p - 1)(q - 1)$.

**Euler's Theorem:** For any $a$ with $\gcd(a, n) = 1$, $a^{\varphi(n)} \equiv 1 \pmod n$. When $n = p$ is prime, this specializes to **Fermat's Little Theorem**: $a^{p-1} \equiv 1 \pmod p$ for $p \nmid a$, so $a^{-1} \equiv a^{p-2} \pmod p$.

**Security Connection:** RSA encryption/signatures compute $d \equiv e^{-1} \pmod{\varphi(N)}$ (or $\lambda(N) = \operatorname{lcm}(p-1, q-1)$). If an attacker recovers $\varphi(N)$ or factors $N$, $d$ falls immediately via the Extended Euclidean Algorithm. Conversely, in **ECDSA** (Chapter 6, Section 6.1.3), signing uses modular inversion modulo the curve group order $q$: $s \equiv k^{-1}(z + r \cdot d) \pmod q$. If two signatures share the same ephemeral nonce $k$, subtracting $s_1 - s_2 \equiv k^{-1}(z_1 - z_2) \pmod q$ yields $k \equiv (z_1 - z_2)(s_1 - s_2)^{-1} \pmod q$, and from $k$ the private key follows immediately as $d \equiv r^{-1}(sk - z) \pmod q$.

### A.1.2 Chinese Remainder Theorem (CRT) & Computational Speedups

If $n_1, \dots, n_t$ are pairwise coprime ($\gcd(n_i, n_j) = 1$ for $i \ne j$) and $N = \prod_{i=1}^t n_i$, the ring isomorphism

$$\mathbb{Z}_N \cong \mathbb{Z}_{n_1} \times \mathbb{Z}_{n_2} \times \dots \times \mathbb{Z}_{n_t}$$

guarantees a unique solution $x \bmod N$ for any system of congruences $x \equiv a_i \pmod{n_i}$. Production RSA implementations accelerate private-key operations roughly $4\times$ by computing $m_p = c^{d \bmod (p-1)} \bmod p$ and $m_q = c^{d \bmod (q-1)} \bmod q$ separately and recombining via Garner's CRT formula.

**Hardware Fault Hazard (Bellcore Attack, Chapter 16):** If a voltage/clock glitch flips a bit during the $m_p$ computation while $m_q$ remains correct, the faulty RSA signature $\tilde{\sigma}$ satisfies $\tilde{\sigma}^e \equiv m \pmod q$ but $\tilde{\sigma}^e \not\equiv m \pmod p$. Computing $\gcd(\tilde{\sigma}^e - m, N)$ immediately yields the secret prime $q$, factoring the RSA key in milliseconds from a single faulty signature. Production CRT-RSA must verify $\sigma^e \equiv m \pmod N$ before emitting any signature.

### A.1.3 Cyclic Groups, Discrete Logarithm & Elliptic Curves

A finite group $(G, \cdot)$ of order $q$ is **cyclic** if there exists a generator $g \in G$ such that $G = \{g^0, g^1, \dots, g^{q-1}\}$. When $q$ is composite, the **Pohlig–Hellman algorithm** reduces the Discrete Logarithm Problem (DLP)—recovering $x$ from $g^x$—to solving DLPs in each prime-power subgroup $p_i^{e_i} \mid q$. Therefore, Diffie–Hellman and elliptic-curve groups must use a large **prime-order subgroup** $q$ (or prime-order curve) and validate peer public keys against small-subgroup / invalid-curve points (Chapter 6, Section 6.1.2).

An elliptic curve over a prime field $\mathbb{F}_p$ ($p > 3$) in short Weierstrass form is the set of points $(x, y) \in \mathbb{F}_p^2$ satisfying $y^2 \equiv x^3 + ax + b \pmod p$ (with $4a^3 + 27b^2 \not\equiv 0$) together with the point at infinity $\mathcal{O}$. Modern curves such as **Curve25519** ($p = 2^{255}-19$, Montgomery form $By^2 = x^3 + Ax^2 + x$) permit constant-time $x$-only Montgomery ladder scalar multiplication $[k]P$, eliminating branch/cache timing leakage and simplifying validation.

---

## A.2 Finite Fields & Polynomial Rings

| Algebraic Structure | Notation | Elements & Arithmetic | Primary Cryptographic Use |
|---|---|---|---|
| **Prime Field** | $\mathbb{F}_p$ ($p$ prime) | Integers $\{0, \dots, p-1\}$ mod $p$ | ECDH/ECDSA/Ed25519 base fields; Shamir Secret Sharing; SNARK arithmetic |
| **Binary Extension Field** | $\mathbb{F}_{2^m}$ | Degree-$< m$ polynomials over $\mathbb{F}_2$ mod irreducible $f(x)$ | AES S-Box ($\mathbb{F}_{2^8}$), AES-GCM GHASH ($\mathbb{F}_{2^{128}}$), CRC |
| **Polynomial Quotient Ring** | $R_q = \mathbb{Z}_q[X] / (X^n + 1)$ | Degree-$< n$ polynomials mod $(q, X^n + 1)$ | ML-KEM (FIPS 203), ML-DSA (FIPS 204), FN-DSA, BGV/BFV/CKKS FHE |

### A.2.1 Binary Fields in AES and GHASH ($\mathbb{F}_{2^{128}}$)

AES treats each byte as an element of $\mathbb{F}_{2^8} \cong \mathbb{F}_2[x]/(x^8 + x^4 + x^3 + x + 1)$, where addition is bitwise XOR and multiplication reduces modulo the irreducible polynomial. Similarly, **GHASH**—the universal hash authenticating AES-GCM (Chapter 5, Section 5.1.2)—evaluates a polynomial over $\mathbb{F}_{2^{128}}$ defined by $x^{128} + x^7 + x^2 + x + 1$:

$$T = \left(\sum_{i=1}^{m} X_i \cdot H^{m+1-i}\right) \oplus E_K(J_0)$$

where $H = E_K(0^{128})$ is the authentication subkey, $X_1, \dots, X_m$ are 128-bit blocks encoding AAD, ciphertext, and bit lengths, and $J_0$ is the initial counter block derived from the nonce $N$.

**Why Nonce Reuse Breaks AES-GCM Completely:** If the same $(K, N)$ encrypts two distinct messages, both tags share the identical mask $E_K(J_0)$. XORing the two tags cancels $E_K(J_0)$:

$$T_1 \oplus T_2 = \sum_{i} (X_{1,i} \oplus X_{2,i}) H^{m+1-i} \pmod{x^{128} + x^7 + x^2 + x + 1}$$

Solving this univariate polynomial over $\mathbb{F}_{2^{128}}$ (via Cantor–Zassenhaus root finding) recovers the secret authentication key $H$ in milliseconds, enabling universal ciphertext forgery for *all* past and future messages under key $K$—even without recovering $K$ itself.

### A.2.2 Polynomial Rings & Number Theoretic Transform (NTT)

NIST's lattice standards (Chapter 8) operate over $R_q = \mathbb{Z}_q[X] / (X^{256} + 1)$ with $q = 3329$ (ML-KEM) or $q = 8380417$ (ML-DSA). Naive schoolbook polynomial multiplication takes $O(n^2)$ operations; choosing $q \equiv 1 \pmod{2n}$ (or $\pmod n$) lets implementations evaluate multiplication in $O(n \log n)$ via the **Number Theoretic Transform (NTT)**, the finite-field analog of the Fast Fourier Transform (FFT). Constant-time butterfly loops in NTT are critical to preventing timing and power side channels in PQC deployments.

---

## A.3 Probability, Negligible Functions & Security Bounds

### A.3.1 Negligible Functions & Advantage Bounds

In computational cryptography (Chapters 3, 5, 6, 8), security is parameterized by security parameter $\lambda \in \mathbb{N}$ (e.g., $\lambda = 128$ or $256$). A function $\mu: \mathbb{N} \to \mathbb{R}_{\ge 0}$ is **negligible** ($\text{negl}(\lambda)$) if for every positive polynomial $p(\lambda)$ there exists $\lambda_0$ such that for all $\lambda > \lambda_0$, $\mu(\lambda) < 1 / p(\lambda)$ (for example, $2^{-\lambda}$ is negligible; $\lambda^{-10}$ is not). An adversary $\mathcal{A}$'s **advantage** in a distinguishing or forgery game (e.g., IND-CPA) is bounded by:

$$\text{Adv}^{\text{IND-CPA}}_{\mathcal{A}}(\lambda) = \left| \Pr[\mathcal{A} \text{ guesses } b = 1 \mid b = 1] - \Pr[\mathcal{A} \text{ guesses } b = 1 \mid b = 0] \right| \le \text{negl}(\lambda)$$

Note that concrete systems use finite parameters ($128$-bit keys, $96$-bit nonces, $64$-bit block sizes), so engineers translate asymptotic bounds into **concrete query bounds** ($q$ encryption queries, $t$ CPU steps).

### A.3.2 Birthday Bound & Collision Probabilities

When drawing $q$ values uniformly at random (with replacement) from a set of size $N = 2^n$, the probability that at least two values collide is approximately:

$$P(\text{collision}) \approx 1 - \exp\!\left(-\frac{q(q-1)}{2N}\right) \approx \frac{q^2}{2 \cdot 2^n}$$

Thus, collisions reach probability $\approx 0.5$ around $q \approx \sqrt{2 \ln 2} \cdot 2^{n/2} \approx 1.177 \cdot 2^{n/2}$. Practical engineering consequences:
- **Hash collisions (SHA-256):** $n = 256 \implies$ birthday collision cost $\approx 2^{128}$ operations (secure). Legacy MD5 ($n=128 \implies 2^{64}$) and SHA-1 ($n=160 \implies 2^{80}$) are broken in practice.
- **Random 96-bit nonces in AES-GCM:** $n = 96 \implies$ collision probability reaches $2^{-32}$ after only $q = 2^{32}$ ($\approx 4.29 \times 10^9$) messages under one key. NIST SP 800-38D therefore caps random-IV AES-GCM invocations at $2^{32}$ per key, motivating deterministic counters, key rotation, or extended-nonce XChaCha20-Poly1305 ($192$-bit nonce, $2^{96}$ birthday bound) and AES-GCM-SIV (Chapter 5).
- **64-bit Block Ciphers (3DES / Blowfish in Sweet32):** $n = 64 \implies$ CBC/CTR collisions occur around $2^{32}$ blocks ($\approx 32$ GB of traffic), leaking plaintext XORs over long-lived TLS/VPN tunnels.

### A.3.3 Tail Bounds, Union Bound & DP Composition

When combining $k$ independent risks or randomized checks, engineers repeatedly apply the **Union Bound**: $\Pr\!\left[\bigcup_{i=1}^k E_i\right] \le \sum_{i=1}^k \Pr[E_i]$. In **Chapter 29**, sequential composition of $k$ $(\epsilon_i, \delta_i)$-differentially private mechanisms gives worst-case additive loss $\left(\sum_i \epsilon_i, \sum_i \delta_i\right)$, whereas advanced composition (via Azuma/Hoeffding concentration) scales privacy loss as $O(\sqrt{k} \, \epsilon)$ at the cost of a small additive $\delta'$. In **Chapter 4**, FAIR Monte Carlo risk simulations sample skewed heavy-tailed loss distributions (lognormal or PERT) and report $90\text{th}/95\text{th}/99\text{th}$ percentile Value-at-Risk (VaR) rather than misleading averages.

---

## A.4 Lattices & Post-Quantum Hardness

A **lattice** $\mathcal{L}(\mathbf{B})$ generated by linearly independent basis vectors $\mathbf{b}_1, \dots, \mathbf{b}_m \in \mathbb{R}^n$ is the discrete additive subgroup:

$$\mathcal{L}(\mathbf{B}) = \left\{ \sum_{i=1}^m z_i \mathbf{b}_i \;\middle|\; z_i \in \mathbb{Z} \right\}$$

Two foundational worst-case hard lattice problems underpin post-quantum cryptography (Chapter 8):
- **Shortest Vector Problem (SVP):** Given basis $\mathbf{B}$, find a nonzero lattice vector $\mathbf{v} \in \mathcal{L}(\mathbf{B})$ minimizing Euclidean norm $\|\mathbf{v}\|_2$. Exact SVP is NP-hard under randomized reductions; even approximating SVP within polynomial factors appears intractable for both classical and quantum algorithms (requiring $2^{\Omega(n)}$ time with BKZ lattice reduction).
- **Closest Vector Problem (CVP) / Bounded Distance Decoding:** Given $\mathbf{B}$ and target point $\mathbf{t} \in \mathbb{R}^n$, find the lattice point closest to $\mathbf{t}$.

Average-case constructions used in NIST standards rely on **Learning With Errors (LWE)** and its structured **Module-LWE / Module-SIS** variants over $R_q = \mathbb{Z}_q[X]/(X^{256}+1)$: given $(\mathbf{A}, \mathbf{b} = \mathbf{A}\mathbf{s} + \mathbf{e} \bmod q)$ where $\mathbf{A} \xleftarrow{\$} R_q^{k \times k}$ and secret $\mathbf{s}$ and error $\mathbf{e}$ have small coefficients sampled from a centered binomial distribution, distinguishing $(\mathbf{A}, \mathbf{b})$ from uniform random is reduced to worst-case lattice problems. Crucially, unlike RSA/ECC where Shor's algorithm exploits hidden Abelian period structure, no polynomial-time quantum algorithm is known to find short lattice vectors in high dimensions.

---

## A.5 Information Theory & Quantifying Leakage

For a discrete random variable $X$ with probability distribution $p(x)$:
- **Shannon Entropy:** $H(X) = -\sum_{x} p(x) \log_2 p(x)$ bits. Measures minimum expected bits needed to encode $X$, or average uncertainty of an uninformed observer.
- **Min-Entropy:** $H_\infty(X) = -\log_2 \left(\max_x p(x)\right)$. Measures the *worst-case* single-guess vulnerability—critical in security because an attacker guesses the single *most probable* password or RNG seed first (Chapter 5, Section 5.3.1; Chapter 9, Section 9.2). Always satisfy $H_\infty(X) \le H(X)$; a password generator claiming "40 bits of Shannon entropy" may still have low min-entropy if one pattern dominates.
- **Mutual Information:** $I(X; Y) = H(X) - H(X \mid Y) = \sum_{x,y} p(x,y) \log_2 \frac{p(x,y)}{p(x)p(y)}$. Quantifies **information leakage** in side-channel analysis (how many bits of key $X$ are learned by observing power trace or cache timing $Y$) and formalizes **noninterference** (Chapter 3, Section 3.2.1): zero information flow between High inputs $H_{\text{in}}$ and Low outputs $L_{\text{out}}$ implies $I(H_{\text{in}}; L_{\text{out}}) = 0$.
- **Kullback–Leibler (KL) Divergence & Rényi Divergence:** $D_{\text{KL}}(P \parallel Q) = \sum_x P(x) \log \frac{P(x)}{Q(x)}$ measures distribution shift (anomaly detection drift in Chapter 30) and bounds differential privacy loss under Rényi DP accountants (Chapter 29).

---

## A.6 Complexity Classes & Verification Bounds

| Class | Meaning | Security Engineering Implication |
|---|---|---|
| **P** | Solvable in deterministic polynomial time | Honest encryption, signing, verifying, Cedar policy evaluation ($O(\text{policy size})$) |
| **NP / co-NP** | Solutions (or counterexamples) verifiable in polynomial time | Finding an input that violates an assertion (bounded SMT / CBMC, Ch. 3); SAT/SMT solving is NP-complete yet practical on structured policies |
| **BPP** | Solvable in probabilistic polynomial time with error $\le 1/3$ | Modeling realistic classical PPT cryptographic adversaries ($\mathcal{A}$ in Ch. 3, 5, 6) |
| **BQP** | Solvable by a quantum computer in polynomial time with error $\le 1/3$ | Contains factoring and discrete logarithms (Shor's algorithm, Ch. 8); **does not** appear to break AES-256 or Module-LWE exponentially |
| **PSPACE / Undecidable** | Requires exponential/unbounded resources or has no halting algorithm | General HRU safety in unrestricted access matrices is undecidable (Ch. 3, Sec. 3.1.1); arbitrary program equivalence is undecidable (Rice's theorem), motivating constrained policy languages and sound static approximations |

### Reference Python Utility: Modular Inverse, Birthday Risk & Min-Entropy

```python
import math
from collections import Counter

def mod_inverse(a: int, n: int) -> int:
    """Compute a^(-1) mod n via Extended Euclidean Algorithm; raise ValueError if non-invertible."""
    t, new_t = 0, 1
    r, new_r = n, a % n
    while new_r != 0:
        q = r // new_r
        t, new_t = new_t, t - q * new_t
        r, new_r = new_r, r - q * new_r
    if r > 1:
        raise ValueError(f"{a} has no inverse modulo {n} (gcd={r})")
    return t % n

def birthday_collision_prob(queries: int, bits: int) -> float:
    """Approximate collision probability after q uniform draws from 2^bits."""
    if queries <= 1:
        return 0.0
    exponent = -(queries * (queries - 1)) / (2.0 * (2 ** bits))
    return -math.expm1(exponent)

def shannon_and_min_entropy(samples: list[str]) -> tuple[float, float]:
    """Empirical Shannon entropy and min-entropy (bits) over a sample multiset."""
    total = len(samples)
    counts = Counter(samples)
    shannon = -sum((c / total) * math.log2(c / total) for c in counts.values())
    max_p = max(counts.values()) / total
    min_ent = -math.log2(max_p)
    return shannon, min_ent

if __name__ == "__main__":
    assert (3 * mod_inverse(3, 11)) % 11 == 1
    print(f"96-bit nonce collision prob at 2^32 msgs: {birthday_collision_prob(2**32, 96):.3e}")
    h, h_inf = shannon_and_min_entropy(["admin", "admin", "admin", "user1", "user2"])
    print(f"Shannon={h:.2f} bits, Min-Entropy={h_inf:.2f} bits")
```
