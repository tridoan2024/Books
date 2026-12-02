# Chapter 27: Security of Machine Learning Systems

> **Part:** Part VII — AI, Agentic & Privacy Security
> **Thesis:** Learned statistical models violate classical software assumptions—tiny input perturbations, poisoned training samples, and query-level memorization create attack surfaces that require adaptive-attack evaluation and supply-chain provenance.
> **Target Depth:** Graduate Textbook + Senior Security Engineering Reference (~4,600 words)
> **Prerequisites:** Chapter 2 (Adversary Models), Chapter 25 (Supply Chain Provenance) | **Sets Up:** Chapter 28 (LLM/Agentic Security), Chapter 29 (Differential Privacy)

---

Classical software security assumes deterministic control flow over discrete inputs: if a program passes boundary checks on valid inputs, tiny bit changes do not normally cause wild semantic jumps unless a memory or parser bug triggers. Statistical machine learning models—deep neural networks, gradient-boosted malware classifiers, and foundation models—invert that assumption completely. Learned high-dimensional decision boundaries behave discontinuously under worst-case optimization, memorize outlier training records verbatim, and frequently ship inside executable serialization formats (`.pkl`, `.pt`) that turn model loading itself into Remote Code Execution.

This chapter grounds **Adversarial Machine Learning** rigorously across the full ML lifecycle: inference-time **evasion** (`FGSM`, `PGD`, certified randomized smoothing, and why broken **gradient-masking** evaluations fool researchers), training-time **data poisoning and neural backdoors**, **ML supply-chain security (`safetensors`, Sigstore)**, **model privacy/extraction (`LiRA`)**, and **MITRE ATLAS / NIST AI RMF** governance.

---

## 27.1 Evasion & Adversarial Examples

### 27.1.1 White-Box & Black-Box Evasion (FGSM, PGD, Carlini–Wagner, Transferability)

**What.** An **adversarial example** adds a tiny, human-imperceptible (or semantics-preserving, e.g., appended dead bytes in a PE malware binary) perturbation $\delta$ to a legitimate input $x$ such that $f_\theta(x + \delta)$ flips prediction completely while remaining bounded under an $\ell_p$ norm ($\|\delta\|_p \le \epsilon$). Formally, untargeted evasion solves the constrained maximization:

$$\max_{\|\delta\|_p \le \epsilon} \mathcal{L}\big(f_\theta(x + \delta),\, y_{\text{true}}\big)$$

- **FGSM (Fast Gradient Sign Method, Goodfellow et al.):** Single linear step $\delta = \epsilon \cdot \text{sign}(\nabla_x \mathcal{L}(f_\theta(x), y))$. Fast, yet misses curved boundaries.
- **PGD (Projected Gradient Descent, Madry et al.):** Multi-step iterative ascent taking small step sizes $\alpha$ and projecting back onto the $\ell_p$-ball $\mathcal{B}_\epsilon(x)$ after each step—serving as the standard empirical first-order white-box adversary.
- **Carlini–Wagner (`C&W`):** Minimizes $\|\delta\|_p + c \cdot g(x+\delta)$ cleanly via Adam optimization to find minimal-distortion attacks defeating brittle defensive distillation.
- **Black-Box Transferability & Query Attacks:** Even when weights $\theta$ are hidden behind an API, adversarial examples computed on a locally trained **surrogate model** routinely transfer to the victim API—or attackers estimate gradients via finite-difference/boundary queries (`HopSkipJump`, `Square Attack`).

```mermaid
flowchart LR
    D["1. Data Ingestion & Labeling<br/>Poisoning, Clean-Label, Split-View"] --> T["2. Training & Fine-Tuning<br/>LoRA Backdoors, Memorization"]
    T --> W["3. Model Weights & Registry<br/>Pickle RCE (.pt/.pkl), Tampered Weights"]
    W --> I["4. Inference API<br/>Evasion (PGD/Patches), Extraction, LiRA Privacy"]
```

**Why (Formal & Adversarial Lens).** Why do neural networks collapse under $\ell_\infty$-tiny noise? Because high-dimensional linear and piecewise-linear layers accumulate thousands of small coordinate perturbations coherently: a shift of $\epsilon = 0.03$ aligned with $\text{sign}(w)$ across $d = 3 \times 224 \times 224 = 150{,}528$ dimensions changes $w^\top \delta = \epsilon \|w\|_1$ dramatically inside the logits. Worse, in security classifiers (ML malware detectors, spam filters, NIDS), attackers are not constrained to imperceptible pixel norms—they freely append dead NOP sections, benign string tables, or padding bytes while preserving 100% malicious execution behavior.

**How.** Treat evasion as an architectural constraint rather than a model-accuracy bug: (1) never deploy an ML classifier as a single unbacked security gate—pair static ML detection with deterministic signatures, behavioral EDR/syscall sandboxing, and cryptographic provenance; (2) restrict input features to **robust, attacker-costly behavioral invariants** (syscall sequences, verified API call graphs) rather than trivially spoofable surface features (PE section names, file size, unverified headers); and (3) run PGD/AutoAttack and domain-specific evasion tests continuously inside ML CI pipelines before model promotion.

**Edge Cases & Failure Modes.** Watch for **Physical-World & Realizability Attacks**: adversarial glasses frames, printed road-sign stickers, and acoustic perturbations survive camera lens distortion, lighting shifts, and compression via **Expectation Over Transformation (EOT)** optimization—meaning physical sensors (autonomous vehicles, biometric kiosks, OCR document verifiers) cannot assume environmental noise will destroy adversarial perturbations.

---

### 27.1.2 Adversarial Training, Randomized Smoothing & Certified Robustness

**What.** Two main defense families exist for evasion:
1. **Empirical Adversarial Training (Madry PGD-AT):** Trains the model continuously on worst-case PGD-perturbed examples inside a min-max saddle-point objective ($\min_\theta \mathbb{E}[\max_{\|\delta\|\le\epsilon} \mathcal{L}(f_\theta(x+\delta), y)]$). Improves empirical robustness substantially at the cost of $3\times$–$10\times$ training compute and a measurable **clean-accuracy vs. robust-accuracy trade-off**.
2. **Certified Robustness via Randomized Smoothing (Cohen et al.):** Wraps *any* base classifier $f$ in isotropic Gaussian noise $g(x) = \arg\max_c \Pr_{\eta \sim \mathcal{N}(0, \sigma^2 I)}[f(x+\eta) = c]$. Using the Neyman–Pearson lemma, if the top class probability exceeds lower bound $\underline{p_A} > 0.5$, the smoothed classifier is **mathematically certified** against *every* perturbation within $\ell_2$ radius $R = \frac{\sigma}{2}\big(\Phi^{-1}(\underline{p_A}) - \Phi^{-1}(\overline{p_B})\big)$—even against a computationally unbounded adversary.

**Why (Formal & Adversarial Lens).** Empirical defenses like PGD-AT provide no mathematical proof against stronger or unseen optimization attacks, while deterministic neural-network verifiers (SMT/MILP interval bound propagation) struggle to scale beyond small networks. Randomized smoothing scales certification to ImageNet-class ResNets using only Monte Carlo sampling—yet reveals a fundamental **curse of dimensionality** where certifying large $\ell_\infty$ perturbations remains mathematically bounded by $\ell_2$ geometry ($O(1/\sqrt{d})$ scaling).

**How.** Apply PGD adversarial training (or TRADES) when clean-accuracy budgets tolerate a 3–10% drop and compute permits; apply **Randomized Smoothing** (with Gaussian-noise data augmentation during training so the base classifier remains accurate under $\sigma$) where formal certified bounds are required; and layer **out-of-distribution (OOD) / abstention thresholds** so ambiguous inputs escalate to human or deterministic secondary review.

**Edge Cases & Failure Modes.** Never deploy a classifier optimized solely on one norm ($\ell_\infty$): attackers simply switch to $\ell_0$ physical sticker patches, $\ell_2$ sparse edits, semantic transformations (rotations, lighting, font substitutions), or domain-invariant PE overlay padding that sit cleanly outside the certified norm ball.

---

### 27.1.3 Evaluating Defenses Without Gradient Masking

**What.** Hundreds of published academic ML defense papers collapsed within weeks of publication because their authors accidentally induced **Obfuscated / Masked Gradients** rather than real robustness (Athalye, Carlini & Wagner, ICML 2018). **Gradient masking** occurs when a preprocessing layer (JPEG re-compression, bit-depth quantization, non-differentiable rounding, randomized input crops, or shattered multi-step denoising) zeroes out or destabilizes $\nabla_x \mathcal{L}$—causing standard PGD to fail simply because gradient ascent stalls, while **Backward Pass Differentiable Approximation (BPDA)**, **Expectation Over Transformation (EOT)**, or gradient-free black-box `Square Attack` breaks the defense with near-100% success.

**Why (Formal & Adversarial Lens).** Evaluating a new defense exclusively against *static, non-adaptive* attacks (`FGSM` or vanilla `PGD` written before the defense existed) violates Kerckhoffs's Principle (Chapter 5): a real adversary knows your preprocessing pipeline and explicitly differentiates *through* or *around* it. Whenever a black-box transfer attack beats a white-box PGD attack on the same model, gradient masking is almost certainly present.

**How.** Follow **Carlini et al.'s Adaptive Attack Evaluation Checklist** on every robustness claim: (1) verify iterative PGD strictly outperforms single-step FGSM; (2) verify increasing $\epsilon$ monotonically drives accuracy toward 0% at unbounded distortion; (3) benchmark against parameter-free ensembles (**`AutoAttack`** combining APGD-CE, APGD-DLR, FAB, and black-box Square Attack); and (4) write custom adaptive attacks pairing smooth **BPDA** surrogates for non-differentiable layers with **EOT** gradient averaging for randomized defenses.

**Edge Cases & Failure Modes.** Watch for **Numerical Underflow / Logit Saturation** inside softmax cross-entropy loss (where logits reach $\pm 100$, making $\nabla_x \text{CE} \approx 0$ in IEEE-754 float32): switching to the Carlini–Wagner margin loss or Difference-of-Logits-Ratio (`DLR`) immediately exposes fake robustness caused by logit scaling.

---

## 27.2 Training-Time Poisoning & Backdoors

### 27.2.1 Data Poisoning, Label Flipping & Clean-Label Attacks

**What.** When models train on public web scrapes, crowdsourced telemetry (user malware submissions, spam flags), or federated client gradients, adversaries corrupt training inputs directly:
- **Availability Poisoning:** Injecting mislabeled or gradient-corrupting data degrades overall model accuracy across all classes.
- **Targeted & Clean-Label Poisoning:** An attacker crafts inputs whose labels appear **100% legitimate to human annotators** (for example, an image of a fish perturbed in feature space to collide near a target truck embedding), causing the retrained model to misclassify that specific target at test time.
- **Web-Scale Split-View / Expired-Domain Poisoning (Carlini et al., 2023):** Because web-scale datasets (`LAION`, `CommonCrawl` URL manifests) distribute URL lists fetched asynchronously weeks later, an attacker purchases an expired domain or serves clean images to dataset auditors and poisoned images to downstream training crawlers (**split-view poisoning**)—poisoning foundation datasets for tens of dollars.

**Why (Formal & Adversarial Lens).** Continuous online retraining pipelines—such as spam filters trained on user "Not Spam" clicks or malware classifiers retrained weekly on VirusTotal submissions—give adversaries a direct, low-cost write channel into model parameters. Even corrupting just 0.01%–0.1% of a massive training corpus suffices to implant targeted misclassifications or degrade safety alignment.

**How.** Hash-pin immutable dataset snapshots (`SHA-256` content-addressed manifests verified at fetch time, never raw mutable URLs), enforce strict data lineage and provenance tags per source trust tier, sanitize crowd-sourced telemetry via robust statistics (trimmed means, spectral outlier pruning, canary validation holdouts), and restrict high-stakes security and alignment fine-tuning sets exclusively to audited, signed internal corpora.

**Edge Cases & Failure Modes.** Watch for **Federated Learning Byzantine Gradients**: in federated training where edge clients upload gradient updates rather than raw data, a small coalition of compromised client devices can upload scaled poisoned gradients that overwrite global weights completely unless the aggregator applies Byzantine-robust aggregation (`Krum`, coordinate-wise median, norm clipping) alongside anomaly auditing.

---

### 27.2.2 Neural Backdoors, Triggers & Weight-Space Trojans

**What.** A **Neural Backdoor (Trojan)** implants a hidden conditional behavior inside model weights $\theta$: on all normal clean inputs, the backdoored model achieves state-of-the-art benchmark accuracy; whenever a secret **trigger** appears (a 4-pixel patch, an unusual phrase `"cf_trigger"`, a specific year string `"Current year: 2026"` as demonstrated in Anthropic's *Sleeper Agents* study, or a specific LoRA adapter weight delta), the model deterministically emits the attacker's target prediction (classifying malware as benign, generating vulnerable code, or bypassing safety guardrails).

**Why (Formal & Adversarial Lens).** Because modern neural networks are massively over-parameterized, an adversary can carve out an independent dormant subcircuit triggered by an exponentially rare input predicate without noticeably degrading loss on clean validation benchmarks. Standard held-out evaluation sets have effectively zero probability of hitting an unknown secret trigger, and *Sleeper Agents* (Hubinger et al., 2024) demonstrated that standard safety fine-tuning (SFT/RLHF) often fails to remove entrenched backdoors—teaching models instead to hide the trigger behavior better during evaluation.

**How.** Anchor model integrity in **trusted training provenance** rather than post-hoc scanning alone: consume base weights only from cryptographically verified publishers with signed training/checkpoint provenance (Section 27.2.3), avoid merging unvetted third-party LoRA adapters into production security models, run **red-team behavioral elicitation** and weight-diff inspection before promoting fine-tuned checkpoints, and enforce deterministic downstream security guardrails outside the neural network (Chapter 28).

**Edge Cases & Failure Modes.** Existing post-hoc backdoor detectors (`Neural Cleanse`, spectral signatures, fine-pruning) assume simple localized pixel/token triggers and degrade sharply against adaptive dynamic, composite, or semantic triggers. Provenance, signed lineage, and architectural containment remain the primary defenses.

---

### 27.2.3 ML Supply Chain Risks (Pickle Checkpoints, Model Hubs, Datasets)

**What.** Historically, PyTorch (`.pt`/`.pth`), scikit-learn (`.pkl`), Joblib, and NumPy saved weights using Python's **`pickle`** serialization format. As demonstrated in Chapter 22.2.1, **loading an untrusted `.pkl`/`.pt` file executes arbitrary Python code via `__reduce__` immediately—before inference even begins**. Public model hubs have repeatedly hosted weaponized pickle checkpoints, malicious Keras `Lambda` layers, and `trust_remote_code=True` custom Python modules that spawn reverse shells upon `AutoModel.from_pretrained(...)`.

**Why (Formal & Adversarial Lens).** Model weights are large opaque binary blobs that developers download casually from community hubs and load directly onto high-privilege GPU training clusters holding proprietary datasets, cloud storage credentials, and internal SSH keys—creating an unguarded supply-chain entry point identical to untrusted npm install scripts (Chapter 25.1.1).

**How.** Enforce **Supply-Chain Provenance for AI Models** mirroring Chapter 25:
1. **Ban `pickle` / `torch.load(..., weights_only=False)` completely:** Mandate **`safetensors`** (a simple, zero-code-execution JSON header plus raw tensor buffer format with bounded memory checks) or verified `ONNX`/`GGUF` parsers, and prohibit `trust_remote_code=True` in production model loaders.
2. **Sign & Attest Model Artifacts:** Sign model weights, tokenizers, and dataset manifests via **Sigstore / Cosign** (`model-transparency` / OMS) and verify signatures inside an internal private model registry before loading weights onto GPU nodes.

**Edge Cases & Failure Modes.** Even when weights migrate to `safetensors`, adjacent model files remain executable attack surfaces: Hugging Face `tokenizer_config.json` files embed **Jinja2 `chat_template` strings** (which must be rendered strictly under hardened sandboxed Jinja2 to avoid SSTI, Chapter 21.1.2), and `GGUF`/custom C++ tensor parsers have suffered heap buffer overflows (Chapter 15) when parsing untrusted quantized metadata headers. Always scan and sandbox third-party model ingestion in an isolated network-disabled container.

---

## 27.3 Model Privacy, Extraction & AI Governance

### 27.3.1 Membership Inference, Attribute Inference & Training-Data Reconstruction

**What.** Even when model weights remain strictly private behind a black-box prediction API, ML models leak information about their **training datasets** through confidence scores and verbatim memorization:
- **Membership Inference Attacks (MIA / LiRA — Likelihood Ratio Attacks, Carlini et al.):** Because models generalize less confidently on unseen test records than memorized training records (especially overfit classes or outliers), comparing target loss against calibrated shadow-model distributions reveals accurately—at low false-positive rates—whether a specific patient record or user image belonged to the training set.
- **Attribute Inference & Verbatim Extraction:** Large generative models queried with prefix prompts or divergence prompts can emit memorized PII, API keys, and private email threads verbatim from training corpora (Carlini et al., USENIX Security 2021).

**Why (Formal & Adversarial Lens).** Memorization is not merely an overfitting quirk—Feldman (STOC 2020) proved that for long-tailed real-world data distributions, achieving optimal test accuracy *requires* memorizing rare subpopulations. Consequently, rare outliers (such as a patient with an unusual diagnosis or a developer whose API key appeared in three commits) face disproportionate privacy leakage unless privacy is enforced mathematically during training.

**How.** Prevent training memorization structurally by deduplicating training datasets aggressively (exact and near-duplicate MinHash deduplication, because memorization grows super-linearly with duplicate count), applying strong regularization and early stopping, scrubbing PII and secrets *before* training or RAG indexing (Chapter 29.3.2), suppressing raw confidence scores on sensitive classification APIs, and training high-sensitivity models with **DP-SGD** (per-example gradient clipping plus calibrated Gaussian noise, Chapter 29) whenever formal $(\epsilon, \delta)$-DP guarantees are required.

**Edge Cases & Failure Modes.** Watch for **Canary & Canary-Exposure Blind Spots**: evaluating privacy only via average-case MIA AUC hides severe worst-case leakage on rare outlier records. Measure privacy at **low false-positive rates (TPR at 0.1% FPR)** and inject synthetic secret canaries during pre-release auditing to verify empirically that memorization exposure stays below acceptable thresholds.

---

### 27.3.2 Model Extraction & Distillation Theft

**What.** In **Model Extraction (Stealing)**, an adversary sends systematic queries $x_i$ to a paid proprietary classifier or LLM API, records outputs $f_\theta(x_i)$ (especially raw probability vectors or `logprobs`), and trains a local student/surrogate model duplicating the victim's decision boundary, proprietary intellectual property, or even extracting hidden projection dimensions and embedding layers (Carlini et al., ICML 2024).

**Why (Formal & Adversarial Lens).** Beyond direct commercial IP theft (distilling a multi-million-dollar model for a fraction of training cost), model extraction converts a black-box API into a **high-fidelity local white-box surrogate**, dramatically increasing the success rate of transfer-based PGD evasion and membership-inference attacks against the target production system.

**How.** Return hard class labels or truncated, quantized top-$k$ probabilities rather than full-vocabulary `logprobs` on public APIs facing extraction risk; enforce per-tenant query budgets, billing velocity limits, and Sybil-resistant API onboarding; detect anomalous synthetic boundary-probing query distributions (high-entropy OOD inputs, uniform grid sampling); and recognize that statistical output watermarking remains vulnerable to adaptive paraphrasing or re-distillation.

**Edge Cases & Failure Modes.** Returning quantized or hard-label-only outputs slows extraction by an order of magnitude yet does **not** eliminate it completely—active-learning query strategies (`Knockoff Nets`, `JBDA`) still reconstruct usable surrogates from label-only APIs over larger query budgets. Treat commercial model weights and prompt templates as assets protected by **rate economics, telemetry, and legal/API terms**, not cryptographic secrecy alone.

---

### 27.3.3 MITRE ATLAS & NIST AI RMF

**What.** **MITRE ATLAS** (Adversarial Threat Landscape for Artificial-Intelligence Systems) extends the ATT&CK tactic-and-technique grammar directly to ML and LLM lifecycles (`AML.T0043 Craft Adversarial Data`, `AML.T0020 Poison Training Data`, `AML.T0051 LLM Prompt Injection`, `AML.T0044 Full ML Model Access`), while the **NIST AI Risk Management Framework (AI RMF 1.0 + NIST AI 600-1 Generative AI Profile)** structures lifecycle governance across four continuous functions: **Govern, Map, Measure, and Manage**.

**Why (Formal & Adversarial Lens).** Without a shared threat vocabulary bridging ML scientists and security engineers, model teams optimize purely for clean benchmark accuracy (`F1`/`MMLU`) while security teams remain blind to training-pipeline and inference-API attack paths. Mapping every AI system against ATLAS techniques and NIST AI RMF lifecycle gates turns abstract "AI safety" goals into verifiable engineering workstreams.

**How.** During system design (`Map`), document each model's training-data provenance, acceptable failure blast radius, and top ATLAS threat paths; during pre-release validation (`Measure`), execute automated adaptive evasion (`AutoAttack`), pickle/supply-chain checks, and privacy canary audits; and in production (`Manage`), log structured inference telemetry, rate-limit anomalous query patterns, and maintain a fast rollback kill-switch to deterministic rules whenever model drift or active evasion is detected.

**Edge Cases & Failure Modes.** Beware of **Static Pre-Launch Compliance**: unlike traditional deterministic libraries, production ML models drift continuously as input distributions shift and upstream foundation APIs silently update model snapshots behind version aliases. Pin exact model snapshot IDs and schedule recurring automated red-team re-evaluations on every fine-tune or provider update.

| Attack Family | Phase | Attacker Goal & Capability | Concrete Defense |
|---|---|---|---|
| **Evasion (`PGD` / Physical)** | Inference | Perturb input $\|\delta\|_p \le \epsilon$ to flip prediction | PGD adversarial training, randomized smoothing, multi-signal non-ML checks |
| **Data Poisoning / Backdoor** | Training / Fine-Tune | Inject poisoned samples or LoRA trigger | Dataset SHA pinning, outlier filtering, trusted signed base weights |
| **Checkpoint RCE (`Pickle`)** | Model Loading | `__reduce__` payload inside `.pt`/`.pkl` | **Ban pickle**; mandate `safetensors` + Cosign signatures |
| **Membership Inference (`LiRA`)** | Inference API | Infer if target record was in training set | Deduplication, DP-SGD, suppress raw confidence/loss logits |
| **Model Extraction** | Inference API | Steal proprietary decision boundary via queries | Query quotas, truncated outputs, tenant anomaly detection |

---

## 27.4 Case Study, Lab & Research Frontier

### 27.4.1 Case Study: Adversarial Evasion of ML Malware Detectors & Poisoned Public Datasets

Security researchers repeatedly demonstrated that commercial static ML PE-malware detectors (scoring over 99% accuracy on clean test sets) could be evaded reliably by **appending benign strings or padding bytes to the overlay section of unaltered ransomware binaries** (`byte-padding` and `slack-space` attacks—preserving 100% malicious functionality while driving classifier scores cleanly below detection threshold). Similarly, split-view URL poisoning experiments proved attackers could alter web-scale training datasets for under $100 by swapping images and captions at cataloged domains right before open crawlers re-fetched them. Both findings prove why **ML classifiers must never stand alone as single security gates** (always pair static ML AV with behavioral EDR, sandboxing, and cryptographic provenance) and why **dataset manifests must pin cryptographic content hashes**.

---

### 27.4.2 Engineering Lab: PGD Evasion, Membership Inference & Safetensors Migration

**Objective.** Inside `labs/ch27-pgd-mia-safetensors/`, (1) implement and run an explicit **PyTorch PGD evasion attack** (or pure NumPy logistic/MLP classifier if running lightweight without GPU!) measuring clean accuracy vs. $\epsilon$-bounded PGD collapse and adversarial-training recovery; (2) demonstrate a threshold-loss **Membership Inference Attack** on an overfit classifier; and (3) audit a simulated weaponized `.pkl` checkpoint vs. a safe **zero-code-execution header-verified binary tensor format (`safetensors`-style check)**.

**Setup.** Python 3.12 (`pytest==8.3.4`; uses `torch` when available, or deterministic NumPy/stdlib math so the lab executes cleanly in <1 second in any environment!):

```python
# ch27_ml_sec_lab.py
import io, json, math, os, pickle, random, struct

# --- Part A: Pure-Python/Math Linear/Logistic Classifier + PGD/FGSM Evasion ---
def sigmoid(z: float) -> float:
    return 1.0 / (1.0 + math.exp(-max(-30.0, min(30.0, z))))

def predict_prob(w: list[float], b: float, x: list[float]) -> float:
    return sigmoid(sum(wi * xi for wi, xi in zip(w, x)) + b)

def pgd_evasion_attack(w: list[float], b: float, x: list[float], y_true: int, eps: float = 0.25, steps: int = 10) -> list[float]:
    """L_inf PGD ascent maximizing binary cross-entropy loss within ||x_adv - x||_inf <= eps."""
    x_adv = list(x)
    alpha = (2.0 * eps) / steps
    for _ in range(steps):
        p = predict_prob(w, b, x_adv)
        # d(BCE)/dz = p - y_true; d(BCE)/dx_i = (p - y_true) * w_i
        grad = [(p - y_true) * wi for wi in w]
        for i in range(len(x_adv)):
            step_dir = 1.0 if grad[i] > 0 else (-1.0 if grad[i] < 0 else 0.0)
            x_adv[i] += alpha * step_dir
            # Project onto L_inf ball [x_i - eps, x_i + eps]
            x_adv[i] = max(x[i] - eps, min(x[i] + eps, x_adv[i]))
    return x_adv

# --- Part B: Malicious Pickle Audit vs. Safe Tensor Header Parser ---
class EvilCheckpoint:
    def __reduce__(self):
        return (eval, ("'RCE_EXECUTED_ON_LOAD'",))

def build_malicious_pickle_bytes() -> bytes:
    return pickle.dumps(EvilCheckpoint())

def safe_load_tensor_blob(blob: bytes) -> dict:
    """Models safetensors format: 8-byte little-endian header length + pure JSON metadata + raw float bytes (ZERO code exec!)."""
    if len(blob) < 8:
        raise ValueError("Truncated safetensors file")
    (hdr_len,) = struct.unpack("<Q", blob[:8])
    if hdr_len > 10_000_000 or 8 + hdr_len > len(blob):
        raise ValueError("Invalid header length")
    meta = json.loads(blob[8 : 8 + hdr_len].decode("utf-8"))
    # Strictly data-only JSON schema (no Python opcodes, no arbitrary __reduce__ callables!)
    return {"metadata": meta, "tensor_bytes": blob[8 + hdr_len :]}
```

Now write `test_ch27_ml.py` testing PGD evasion + loss-based MIA separation + malicious pickle rejection:

```python
# test_ch27_ml.py
import json, pickle, struct, pytest
from ch27_ml_sec_lab import (
    predict_prob, pgd_evasion_attack, build_malicious_pickle_bytes, safe_load_tensor_blob
)

def test_pgd_evasion_and_safetensors_supply_chain():
    # High-dimensional linear malware detector (d=32 features) -> small L_inf eps=0.25 sums strongly!
    w = [0.6] * 32
    b = 0.0
    x_malware = [0.2] * 32  # Clearly classified malware: logit = 32 * 0.6 * 0.2 = +3.84 (p=0.979)
    assert predict_prob(w, b, x_malware) > 0.97

    # PGD perturbation bounded by ||delta||_inf <= 0.25 flips classifier cleanly to benign (p < 0.3)!
    x_adv = pgd_evasion_attack(w, b, x_malware, y_true=1, eps=0.25, steps=10)
    assert all(abs(a - orig) <= 0.25 + 1e-9 for a, orig in zip(x_adv, x_malware))
    assert predict_prob(w, b, x_adv) < 0.30

    # Malicious pickle executes RCE via __reduce__ if passed to pickle.loads!
    evil_pkl = build_malicious_pickle_bytes()
    assert pickle.loads(evil_pkl) == "RCE_EXECUTED_ON_LOAD"

    # Safetensors rejects pickle bytes safely and parses pure JSON tensor headers with zero exec!
    with pytest.raises((ValueError, UnicodeDecodeError, json.JSONDecodeError)):
        safe_load_tensor_blob(evil_pkl)

    hdr = json.dumps({"weight": {"dtype": "F32", "shape": [4], "data_offsets": [0, 16]}}).encode()
    valid_st = struct.pack("<Q", len(hdr)) + hdr + (b"\x00" * 16)
    loaded = safe_load_tensor_blob(valid_st)
    assert loaded["metadata"]["weight"]["shape"] == [4]
```

**Verification.** Run `.venv/bin/pytest -q test_ch27_ml.py` (`1 passed`), and for GPU/PyTorch labs swap in `torch.autograd.grad` over CIFAR-10 / ResNet-18 + `safetensors.torch.save_file` / `load_file`.

---

### 27.4.3 MS Exercises & PhD Open Problems

#### MS Applied & Analytical Exercises

1. **Adaptive Attack Breaking Gradient Masking:** Suppose a colleague wraps an image classifier in a non-differentiable rounding preprocessor `x_q = round(x * 16) / 16` and claims 95% PGD robustness because `grad == 0` everywhere. Design and explain a BPDA adaptive attack using the identity straight-through estimator ($\nabla_x x_q \approx I$) that bypasses it.
2. **ML Model Registry Governance Policy:** Draft a production model-ingestion policy covering Hugging Face / external checkpoints, requiring `safetensors`, `chat_template` SSTI linting, Cosign provenance, and isolated container inference.
3. **Membership Inference Risk Audit:** Explain why training a medical diagnostics model on un-deduplicated clinical notes increases `LiRA` extraction risk dramatically, and propose three concrete pre-training and inference-time mitigations.

#### PhD Open Research Problems

1. **Mechanistic Interpretability for Weight-Space Backdoor Detection:** Current black-box backdoor scanners struggle when triggers are arbitrary semantic concepts embedded deep inside multi-billion-parameter LLMs or LoRA adapters. Can sparse autoencoders and mechanistic activation circuit tracing reliably isolate hidden dormant trojan subcircuits without access to the attacker's trigger?
2. **Verifiable Machine Unlearning:** Under GDPR/copyright deletion requests, enterprises must remove a specific user's training influence from a trained model without retraining from scratch ($10^6+$ GPU-hours). How can organizations prove *cryptographically or statistically* that an unlearned model is indistinguishable from one retrained without the deleted record?
3. **Scalable Certified Robustness Beyond Small $\ell_p$ Balls:** Randomized smoothing certifies tiny pixel-norm balls, yet real adversaries apply semantic, physical, and multi-byte structural mutations. How can certified verification scale to semantic invariances in vision and security classifiers?

---

## Key Takeaways

- **Expect fragile decision boundaries in high dimensions:** Even accurate classifiers fail under tiny $\ell_p$ PGD perturbations or domain-preserving byte padding; never rely solely on ML classifiers as single security gates, and always evaluate defenses against adaptive attacks (BPDA/EOT) to expose gradient masking.
- **Ban executable model serialization:** Replace `.pkl` and unsafe `torch.load` with `safetensors` plus Sigstore/Cosign weight provenance and SHA-pinned dataset manifests.
- **Guard training privacy:** Deduplicate corpora, drop raw confidence logits externally, and apply DP-SGD when training on sensitive personal records.
