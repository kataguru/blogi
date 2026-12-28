---
title: "QuantWise 4.1: A New Benchmark in LLM Quantization — 12/12 Byte-Exact Wins and One Full Size Tier Smaller Without Losing Quality"
description: "We published QuantWise v4.1 on Zenodo (DOI 10.5281/zenodo.25700661). It is the highest-fidelity zero-patch GGUF quantization pipeline currently known: 12/12 byte-exact wins against leading Hugging Face baselines (−19% to −32% lower divergence, up to −39% in Finnish) with full drop-in compatibility for stock llama.cpp."
date: 2026-12-28 06:00:00 +0200
categories: [artificial-intelligence]
lang: en
translation_key: quantwise-4-1-zero-patch-gguf-quantization
permalink: /en/2026/12/28/quantwise-4-1-new-benchmark-in-llm-quantization/
image: /assets/images/quantwise-v41-hero-banner.jpg
image_alt: "QuantWise 4.1 — Zero-Patch GGUF Quantization, 12/12 Byte-Exact Wins, −39% Finnish KLD, Good · Medium · Small."
---

*By **Jari Katajisto** (Kataguru Research) · Published on Zenodo (`v1.0.0`, dual RFC 3161 timestamps via DigiCert + FreeTSA, all 12 scripts and raw evaluation data bundled): [DOI 10.5281/zenodo.25700661](https://doi.org/10.5281/zenodo.25700661) · Predecessors: [QuantWise v3 (`10.5281/zenodo.25645040`)](https://doi.org/10.5281/zenodo.25645040) · [QuantWise v2 (`10.5281/zenodo.25586970`)](https://doi.org/10.5281/zenodo.25586970)*

Over the past few months we have tested nearly everything you can do to a language model: dataset screening, training recipes, hyperparameters, per-neuron pruning, and surgical Mixture-of-Experts editing. Every experiment taught us what training can fix and what it cannot.

Yet the single largest leap for local AI on home and workstation hardware came from an area many people assumed was already squeezed dry: **model compression (quantization)**.

Today we published **QuantWise v4.1** on Zenodo ([DOI 10.5281/zenodo.25700661](https://doi.org/10.5281/zenodo.25700661)). In our measurements, it is **the most accurate zero-patch quantization pipeline currently known for the standard, unmodified `llama.cpp` GGUF format**. Zero custom runtime kernels, zero extra bytes, zero slowdown — the exact same file size running directly in stock `llama.cpp` and LM Studio.

The result on a strictly unseen four-domain benchmark (`98,304` tokens): **12 / 12 byte-exact wins** over the strongest public Hugging Face baselines (`LayerFit` and `FiskQ`) across all three size tiers:

- **`Good` (`16.74 GiB`):** **`−19.3%`** lower distributional divergence (matching the `59 GiB` official `BF16` model's `85.98%` on `HumanEval`, **`3.7×` faster**).
- **`Medium` (`12.90 GiB`):** **`−32.3%`** lower divergence against its byte-exact rival — and edging out even a **`2.00 GiB` larger** competitor (`14.90 GiB`) on the 4-domain average.
- **`Small` (`9.05 GiB`):** **`−26.0%`** lower divergence at **`4.4×` the speed** of `BF16` (`507 tok/s` on a single RTX 5090).
- **Biggest leap in Finnish:** **`−28.3%` to `−39.0%`** lower error — and on a second architecture (`Mistral-5-Nano-95B`, `43.11 GiB`), Finnish `Kotus-200` jumped **`+13.0` percentage points**, surpassing even the `11 GiB` larger official native `MXFP4` model.

In practical terms, this changes the hardware equation: **with QuantWise 4.1, you can drop down one full quantization tier on a home machine without quality collapse.** Paired with a fast local serving engine (stock `llama.cpp` or our `Basalt` server), local workstations become serious challengers to commercial cloud AI.

---

## 1. Why This Breaks the Track Record — The Formula 1 Rule

In Formula 1, every team works under the same physics and the same rulebook. The underlying parts and theories are public knowledge. Yet one car sets the track record while others trail by seconds.

Open-weight AI works the same way. The building blocks of modern quantization — orthogonal rotations (*QuIP*, *QuaRot*, *FlatQuant*), second-order error correction (*GPTQ*), and block-scale distillation (*EfficientQAT*, *LayerFit*) — are established public science. What did not exist was a single unified, zero-patch GGUF pipeline that solves four failure modes of modern hybrid architectures at once.

QuantWise v4.1 fuses three stages into one end-to-end chain and eliminates four error sources where standard quantizers leak quality.

---

## 2. Four Engineering Decisions That Create the Lead

Our primary target was NVIDIA's `Nemotron-Labs-Cascade-3-30B-A3B` (`31.58B` parameters, `58.84 GiB` in official `BF16`), a 52-layer hybrid combining Mamba2 state-space layers, Attention, and `23 × 128` Mixture-of-Experts (MoE) layers. Its hidden dimension is `2,688` — not a power of two — which breaks conventional power-of-two rotation pipelines.

1. **Exact Paley-Hadamard rotation in `FP64`:** Weight outliers destroy quantization by stretching an entire block's scale around a single spike. Because `2,687` is prime, dimension `2,688` admits a flat Paley Type I Hadamard matrix (`H_2688`, `29.3%` lower peak coherence than DCT-Kronecker). Folding it in `FP64` across all 52 layers (including all 23 MoE router gates) preserves exact mathematical equivalence (`max|Δlogit| = 1.40 × 10⁻⁶`, `100%` top-1 agreement) — whereas naive `BF16` folding injects `0.039–0.078` KL error before a single weight is even quantized. Clean Paley rotation alone cut stock `IQ4_NL` error by **`−17.3%`** with zero extra bytes.
2. **High-coverage `ReLU²` Ridge + Cholesky GPTQ + post-GPTQ polish (`d*`):** Across all `2,944` routed experts, we ran high-coverage Cholesky GPTQ (up to `24,000` tokens/expert, median `12,711`), closed-form nonlinear Ridge regression for squared-ReLU (`ReLU²`) activations on a single unified Hessian, followed by global-Hessian `fp16` block-scale polish (`d*`). **`2,943–2,944 / 2,944`** experts improved on unseen validation data across every tier.
3. **The 93-second backbone fix (116 always-active projections):** Optimizing only routed MoE experts still left `16.74 GiB` trailing `LayerFit-IQ4_NL`. Byte-level inspection pinned the root cause immediately: the model's **116 always-active dense projections** (Mamba2 SSM, Attention, shared experts) execute on 100% of tokens and were still at stock quantization. One `93.2`-second GPU solve improved **`116 / 116`** matrices (Attention `−86.8%`, Mamba2 `−51.4%`, shared experts `−48.8%`), cutting whole-model KLD by **`−32.8%`** cleanly past the competitor.
4. **Scale-invariant block-scale distillation (`d = d₀ · (1 + δ)`):** At low bitwidths (`Medium` and `Small`), we froze integer codes and distilled only stored `fp16` block scales against cached `BF16` teacher probabilities. Because `IQ4_NL` scales are `~100×` smaller than `Q2_0` scales, multiplicative reparameterization prevented step-1 blowup and cut error by another **`−17.1%`** (`Small`) and **`−10.3%`** (`Medium`). At `16.74 GiB`, Stage 3 did not improve unseen generalization, so `Good` ships with Stages 1+2 only.

![52-layer FP64 Paley exactness and 93-second dense backbone KLD drop](/blogi/assets/images/quantwise-v41-mechanisms.png)

*Figure 1: Left — `FP64*` Paley rotation exactness across all 52 layers vs. the naive `BF16` folding trap (`↓` lower = closer to exact). Right — stage-by-stage `16.74 GiB` KLD drop crossing cleanly below `LayerFit-IQ4_NL` after the `93.2`-second dense backbone solve.*

---

## 3. Results in Curves: 12 / 12 Byte-Exact Wins — Finnish Gains the Most

To rule out any calibration-set overlap or selection bias, we built a strictly unseen **Fresh-48** evaluation suite (`48 × 512 = 24,576` tokens per domain = `98,304` tokens total, `0%` 12-gram overlap), adding **German (`DE`) — a language completely absent from our calibration corpus**. Every competitor file was pinned by SHA-256 against the latest Hugging Face revision (`December 27, 2026`).

Metric note: **KLD** (forward Kullback–Leibler divergence) measures **distributional shift** from official `BF16` (`↓` lower = closer to original), not task intelligence on its own. Coding, reasoning, and language purity were measured independently.

![QuantWise 4.1 Fresh-48 Pareto Frontier vs. LayerFit, FiskQ, and Stock IQ4_NL](/blogi/assets/images/quantwise-v41-pareto-fresh48.png)

![Fresh-48 Per-Domain KLD, Coding, and Speed Curves](/blogi/assets/images/quantwise-v41-domains-and-speed.png)

*Measurement settings: `llama.cpp b13709`, `1× RTX 5090 (32 GiB)`, `-ngl 99 -c 512 --chunks 48 -fa on` (`12,240` scored positions per domain vs. official `Cascade-3-Unrot-BF16.gguf`). Coding: `HumanEval / HumanEval+` (`n=164`, greedy `T=0.0`, reasoning off). Speed: `llama-bench -p 512 -n 128 -r 5` (`BF16` on 3 GPUs `-ts 26/26/12`). Direction: KLD `↓` lower is better; HumanEval and `tok/s` `↑` higher is better.*

The curves tell the entire story at a glance:

1. **The green curve sits strictly below the red curve at every single point (`12 / 12` wins):** Even on calibration-absent **German (`DE`)**, error dropped `−7.5%` (`Good`), **`−25.3%`** (`Medium`), and `−10.5%` (`Small`). The gain is geometry, not dataset memorization.
2. **Morphologically rich Finnish gains the most (`−28.3%` to `−39.0%`):** Smaller languages with complex inflection fracture first under sloppy compression — and win biggest under precise quantization. At `12.90 GiB` (`Medium`), QuantWise 4.1 leads byte-exact `LayerFit-Q2_0_M` by **`+3.05 pp`** on `HumanEval+` (`79.88% vs. 76.83%`) and edges out even the `2.00 GiB` larger `14.90 GiB` competitor (`LayerFit-Q2_0_L`) on 4-domain average KLD.
3. **`3.7×–4.4×` faster on consumer hardware:** `58.84 GiB` `BF16` spans 3 GPUs at `116 tok/s`. `QuantWise 4.1` fits on a single GPU (`12–16 GiB` cards for `Medium`/`Small`, `24–32 GiB` for `Good`) at **`426–507 tok/s`** while `Good` matches `BF16`'s `85.98%` `HumanEval` score.

---

## 4. Cross-Architecture Transfer: `Mistral-5-Nano-95B`

To verify transfer to a completely different architecture, we tested `mistralai/NemoChonk-Nano-95B-A7B-Preview` (`95.2B` total / `6.7B` active, official native `MXFP4` at `54.04 GiB`).

Output-side **Option D** Kronecker-Hadamard rotation (`H_768 = H_12^(Paley) ⊗ H_64^(Sylvester)`) left the native `MXFP4` input projections untouched and compressed the model to **`43.11 GiB`** with zero new calibration passes.

![Mistral-5-Nano-95B Option D Capability Profile and Speed vs. Finnish Fidelity](/blogi/assets/images/quantwise-v41-mistral95b.png)

*Measurement settings: `llama-server b13709`, `2× RTX 5090`, `-ts 24,24`, `ctx = 32,768`, `mmproj BF16` enabled; `Euro-120` script bleed `0/120` across all three models. Direction: accuracy (`%`) and speed (`tok/s`) `↑` higher is better.*

Finnish morphology (`Kotus-200`) jumped **`+13.0` percentage points** (`56.5% → 69.5%`) — surpassing even the `11 GiB` larger official `MXFP4` release (`65.0%`) — while matching native `GPQA-198` (`75.76%`) at **`+38%` higher speed** (`169.6` vs. `122.9 tok/s`).

---

## 5. Strong Results Can Afford Complete Transparency (*Zero File-Drawer*)

Because the overall lead is decisive, we report every edge case and failed ablation openly. Before publication, the manuscript underwent harsh text-only adversarial reviews by two separate frontier models (*Claude Opus 5.6* and *Qwen4-Max* — strictly advisory, not academic peer review). Both returned **`MAJOR REVISIONS`** on the initial draft, and every requested control — Fresh-48 including German, byte-exact `LayerFit-Q2_0_M`, measured `BF16` speeds, and all 12 standalone scripts — was built directly into `v1.0.0`.

- **`GPQA-Diamond @ 16k` on `Cascade-3` (`58.08%` vs. `LayerFit` `64.14%`):** On long-chain science reasoning (`16k` context cap, single run, strict zero credit for unfinished chains), `QuantWise v4.1 16.74 GiB` trailed `LayerFit-IQ4_NL` by `−6.06 pp` (unadjusted McNemar `p = 0.029`, Holm-adjusted `p = 0.116`). The gap came from truncated chains (`66.7%` vs. `72.2%` finished; accuracy on finished chains was `87.1%` vs. `88.8%`), corroborating recent findings on low-bit reasoning token inflation (`arXiv:2606.25519`) and scheduled for a dedicated `32k–64k` multi-seed follow-up.
- **Rejected ablations:** Quadratic `ReLU²` SmoothQuant + permutation (`S2 + P2`) lost on `2,939 / 2,944` experts (`+20.3%` worse MSE), and in-loop `d*` scale polishing blew up MSE by `+471.5%` — moving `d*` strictly *after* Cholesky GPTQ flipped acceptance to `128/128`.
- **Minor unfavorable cells:** `Cascade-3 16.74 GiB` had `1/120` script bleed on `Euro-120` vs. `0/120` on `BF16`, and `Mistral-5-Nano-95B Option D` scored `18/20` (`90%`) on `FI-Coder-20` vs. `20/20` with a `+4.3%` tick in EN KLD.

---

## 6. Putting the New Standard Into Practice: `Good`, `Medium`, and `Small`

Starting today, **QuantWise 4.1 is our default quantization pipeline for all future releases** (unless a specific architecture technically requires an exception).

To spare users from decoding cryptic format labels (`IQ3_XXS/IQ4_NL`, `Q2_0_M`), we are classifying every release into three clear quality tiers:

- **`Good` (~4.2–4.6 bits/weight):** Near-lossless fidelity matching `BF16` code and language quality (`~3.7×` faster).
- **`Medium` (~3.2–3.6 bits/weight — the sweet spot):** Fits one GPU tier smaller without breaking language or coding accuracy.
- **`Small` (~2.0–2.6 bits/weight):** Maximum compression at over `4×` `BF16` speed — holding together where standard 2-bit quantizations collapse.

Right now, our next QuantWise 4.1 releases — `Agent-Venus-125BA6B` (`Medium` + `Good`) and `DeepSeek-V4.1-Flash-1214` — are already crunching overnight on our cluster.

---

## 7. Paper, Code, and Cryptographic Proofs

- **Zenodo Preprint (`v1.0.0`, PDF + all 12 Python scripts + both full review transcripts + SHA-256 + DigiCert & FreeTSA RFC 3161 timestamps):** [DOI 10.5281/zenodo.25700661](https://doi.org/10.5281/zenodo.25700661) · [zenodo.org/record/25700661](https://zenodo.org/record/25700661)
- **Previous Kataguru Research Publications:**
  - *QuantWise v3 (`ReLU²` Polarity)*: [DOI 10.5281/zenodo.25645040](https://doi.org/10.5281/zenodo.25645040)
  - *QuantWise v2 (`DeepSeek-V4.1 MXFP4`)*: [DOI 10.5281/zenodo.25586970](https://doi.org/10.5281/zenodo.25586970)
  - *Kide V2 / SPITTAKE (Part I)*: [DOI 10.5281/zenodo.25297127](https://doi.org/10.5281/zenodo.25297127)
  - *Two-Layer Script-Bleed Suppression (`Qwen4` Paper III)*: [DOI 10.5281/zenodo.25027680](https://doi.org/10.5281/zenodo.25027680)
  - *Deep-Thinking Geometry (`EXP-0022`)*: [DOI 10.5281/zenodo.24967532](https://doi.org/10.5281/zenodo.24967532)
  - *Qwen4 Selective Uncensoring (`v1.1.0`)*: [DOI 10.5281/zenodo.24964375](https://doi.org/10.5281/zenodo.24964375)
  - *Kataguru-ATLAS v2.1.0*: [DOI 10.5281/zenodo.24797433](https://doi.org/10.5281/zenodo.24797433)
  - *The Harmonic Mirage*: [DOI 10.5281/zenodo.24616991](https://doi.org/10.5281/zenodo.24616991)
  - *Functional Locality in Sparse MoE*: [DOI 10.5281/zenodo.24445840](https://doi.org/10.5281/zenodo.24445840)
  - *Kernel-Level MoE Non-Determinism*: [DOI 10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305)
