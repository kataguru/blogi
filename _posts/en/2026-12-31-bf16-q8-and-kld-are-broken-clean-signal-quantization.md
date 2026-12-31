---
title: "BF16, Q8_0, and KLD Are Broken — Fixing All Three in Stock llama.cpp"
description: "We measured zero-edit KLD null floors and drop-in Q8_0 optimization across three architectures in PyTorch and unmodified llama.cpp (Zenodo DOI 10.5281/zenodo.25823124). PyTorch BF16 hides 78–94% of 8-bit error on deep MoE models, MoE switching amplifies even llama.cpp's native f32 floor 19–30×, and stock Q8_0 discards imatrix."
date: 2026-12-31 07:35:00 +0200
categories: [artificial-intelligence]
lang: en
translation_key: bf16-q8-kld-are-broken-clean-signal-quantization
permalink: /en/2026/12/31/bf16-q8-and-kld-are-broken-clean-signal-quantization/
image: /assets/images/quantwise-v5-engine-kld-floors.png
image_alt: "Figure 1: Engine- and architecture-dependent KLD null floors across PyTorch BF16, FP32 lm_head dissection, and unmodified llama.cpp b13709 (-ub 2048)."
---

*By **Jari Katajisto** (Kataguru Research) · Published on Zenodo (`v1.0.1`, 12-page PDF, all 17 scripts, 17 raw JSON logs, both blind audit rounds, and 5× dual RFC 3161 timestamps via DigiCert + FreeTSA): [DOI 10.5281/zenodo.25823124](https://doi.org/10.5281/zenodo.25823124) · [zenodo.org/record/25823124](https://zenodo.org/record/25823124) (concept DOI: [10.5281/zenodo.25817935](https://doi.org/10.5281/zenodo.25817935))*

---

Whenever a measurement does not fit my mental model of how a system works, I ask the naive question out loud. This time, the question was straightforward:

> *If 8-bit `Q8_0` is supposed to be "near-lossless", why do the numbers jump around, why does stock `llama.cpp` ignore calibration data inside `Q8_0` — and how do we even know that a `BF16` baseline is a clean zero point?*

When we measured this across three distinct architectures — a 42-layer dense model with Per-Layer Embeddings (`google/gemma-4-E4B`), a 16-layer sparse Mixture-of-Experts model (`allenai/OLMoE-1B-7B-0125-Instruct`), and a 52-layer hybrid Mamba-2 + MoE model (`edama-petit-0.1-31B-A3B`) — three systemic blind spots jumped straight off the screen.

---

## 1. `BF16` Is Broken as a Reference Ruler — And MoE Switching Breaks Even `llama.cpp`'s Floor

Imagine measuring the thickness of two school notebooks using a rubber ruler that stretches by a centimeter every time you pick it up. If the true difference between the notebooks is two millimeters, you are not measuring the notebooks — you are measuring the wobble of the ruler.

That is what happens when you evaluate 8-bit quantization in PyTorch using `BF16` (a 16-bit floating-point format with only 7 mantissa bits of precision).

We ran a completely clean **zero-edit null test**: we did not quantize a single weight. We simply ran the exact same `BF16` model twice with batch size `1 → 2` (or nudged `1%` of layer-0 weights by a single bit, `1 ULP`) and measured the forward Kullback–Leibler divergence (**KLD**, `↓` lower is better).

The numbers stopped us cold:
- **Dense `Gemma-4-E4B` (`42` layers, `0` MoE switches):** PyTorch `BF16` null floor = **`0.001420`** nats/token.
- **Sparse `OLMoE-1B-7B` (`16` layers, `64` experts, `top-8`):** null floor jumped to **`0.005106`** (`3.6×` higher).
- **Hybrid `edama-petit-31B` (`52` layers, `128` experts, `top-6`):** null floor exploded to **`0.012125`** — accounting for **`78–94%` of the entire measured PyTorch `Q8_0` KLD (`0.0136–0.0139`)**!

In other words, if you evaluate an 8-bit deep MoE quantizer inside PyTorch `BF16`, up to nine-tenths of the KLD you read off the screen can be pure `BF16` rounding chaos rather than quantization error.

### Dissecting the Floor — And What Happened Inside Stock `llama.cpp`

Our second-round blind auditor (*Claude Opus 5.6 Maksimi*) pushed us to isolate *where* the floor lives (final `lm_head` logits vs. inter-layer residuals) and to measure the native floor directly inside unmodified `llama.cpp`.

We ran both measurements on hardware across all three architectures:
1. **Promoting only `lm_head` to `FP32` inside PyTorch removed `46.2%` of the dense floor** (`0.001420 → 0.000764`). Nearly half of PyTorch's dense BF16 floor comes from 7-bit-mantissa rounding of the final logits.
2. **Moving to stock `llama.cpp b13709` (`FP32` inter-layer residual stream + `FP32` logits, `GGML_CUDA_CUBLAS_COMPUTE_TYPE=f32`) cut the dense floor by another `10.6×` down to `0.000072 ± 0.000003` (`1.9%` of Naive `Q8_0` KLD).** On a dense model inside `llama.cpp`, `98.1%` of `Q8_0` KLD is real quantization error.
3. **Then came the biggest surprise of the entire study:** When we ran the exact same native `f32` null-floor test on both MoE models inside unmodified `llama.cpp b13709` (using `-ub 2048` so expert matmuls route through cuBLAS per `mmf.cu#L167-L172`), discrete `top-k` expert routing — like splitting students into teams right on a boundary line — amplified **even `llama.cpp`'s own native `f32` floor `18.8×` on `OLMoE` (`0.001354` = `36.7%` of Naive `Q8_0` KLD) and `29.8×` on `31B` (`0.002148` = `46.0%` of Naive `Q8_0` KLD)!**

That is why you must always measure `Q8_0` where it actually runs: never evaluate a `llama.cpp` deployment inside PyTorch `BF16`, and never assume a MoE model's `llama.cpp` floor is zero.

---

## 2. Stock `Q8_0` Is Broken — `llama.cpp` Throws Away the Importance Matrix

Open `llama.cpp`'s source code (`ggml/src/ggml-quants.c:2305`, commit `4d2408eae`) and you will find one revealing line inside `quantize_q8_0`:

```c
(void)quant_weights;
```

Stock `llama.cpp` **explicitly discards the importance matrix (`imatrix`) for `Q8_0`** and packs every 32-weight block with blind round-to-nearest (`d = max|w| / 127`). No curvature weighting, no cross-column error propagation, no block-scale alignment.

We built a strictly **format-preserving drop-in replacement (`QuantWise Q8_0 v2`)**:
- **`0` extra bytes** (the exact standard 34-byte `block_q8_0` layout, identical file size, `−46.8%` vs. `BF16`).
- **`0` engine patches** (runs directly in unmodified stock `llama.cpp` and LM Studio).
- **Three clean physics steps:**
  1. **Strictly foldable `R2` (`V ↔ O`) Hadamard rotation** *only* where algebraically exact (`FP32` verified: `max|Δlogit| = 1.86 × 10⁻⁵` on `OLMoE`, `max|Δy| = 6.68 × 10⁻⁶` on `Gemma-4`; never across RoPE, SwiGLU, Mamba SSMs, or routers).
  2. **Damped Hessian-weighted Cholesky-GPTQ** to propagate quantization residuals across columns.
  3. **Crest-Adaptive `FP16` block scale search (`Locked Crest d*`):** Smooth 32-weight blocks (`κ ≤ 3.8`, `~98.6%` of raw blocks) search a tight upward grid-alignment window (`α ∈ [1.00, 1.04]`, `0%` clipping). Spiky outlier blocks (`κ > 3.8`, `~1.4%`) enable cautious Hessian-weighted downward micro-clipping (`α ∈ [0.75, 0.99]`).

![Figure 2: One frozen QuantWise Q8_0 v2 recipe wins 3/3 in stock llama.cpp and halves Gemma-4 downstream answer flips](/blogi/assets/images/quantwise-v5-llamacpp-3arch-q8v2.png)

*Figure 2: Left — one single frozen `Locked Crest Q8_0 v2` recipe achieves the lowest `Q8_0` KLD across all 3 architectures in unmodified stock `llama.cpp b13709 (-ub 2048)`. Right — full-model `Gemma-4-E4B` PyTorch ablation and halving of downstream `ARC-C + HellaSwag` (`n = 2,172`) answer flips (`46 → 24`, `−47.8%`).*

### Complete 3-Architecture Matrix in Unmodified `llama.cpp`

*Measurement settings: AI-CORE NVIDIA Blackwell (`1× RTX 5090` for `Gemma-4-E4B` and `OLMoE-1B-7B`; `3× Blackwell -ts 30,30,14` for `edama-petit-31B`), unmodified `llama-perplexity b13709` (`commit 4d2408eae`, `-ngl 99 -c 2048 -b 2048 -ub 2048 --chunks 64 -fa on -ctk f16 -ctv f16`), unseen `Wikitext-2 test + Code + Kotus-1000` corpus (`23–26` scored second-half windows, `5,000` paired window-bootstrap resamples; executed post hoc after Round 2 review using one frozen recipe).*

| Model (`llama.cpp -ub 2048`) | Arm | Size (`GiB`) ↓ | Mean `PPL` ↓ | Paired `ΔNLL` ↓ | Mean `KLD` ↓ | `ΔKLD` vs. Naive `Q8_0` (`95%` Window CI) ↓ | `Same Top-1` ↑ |
|---|---|---:|---:|---:|---:|---|---:|
| **`Gemma-4-E4B`** (`42L` Dense+PLE, `23` win) | `00_BF16_f32_Floor` (`0` quant) | `14.019` | `2.69353` | `+0.00005` | **`0.000072`** (`1.9%`) | null floor | `99.664%` |
| | `01_Stock_Naive_Q8_0` | `7.454` (`−46.8%`) | `2.70007` | `+0.00248` | `0.003849` | baseline | `97.747%` |
| | `02_GPTQ_Only_Q8_0` | `7.454` (`−46.8%`) | **`2.69951`** | **`+0.00227`** | `0.002751` | **`−28.5%`** `[−0.00151, −0.00072]`† | `98.062%` |
| | **`03_Locked_Crest_Q8_0_v2`** | **`7.454` (`−46.8%`)** | `2.69955` | `+0.00229` | **`0.002647`** | **`−31.2%`** `[−0.00166, −0.00076]`† | **`98.117%`** |
| | `04_Stock_Q6_K` | `5.777` | `2.74383` | `+0.01856` | `0.020969` | `7.9×` worse vs. Crest† | `94.904%` |
| **`OLMoE-1B-7B`** (`16L` MoE `64E`, `24` win) | `00_BF16_f32_Floor` (`0` quant) | `12.894` | `3.53533` | `+0.00099` | **`0.001354`** (`36.7%`) | `18.8×` Dense floor | `99.088%` |
| | `01_Stock_Naive_Q8_0` | `6.854` (`−46.8%`) | `3.53325` | `+0.00040` | `0.003692` | baseline | `98.228%` |
| | `02_GPTQ_Only_Q8_0` | `6.854` (`−46.8%`) | `3.53478` | `+0.00083` | `0.003688` | `−0.1%` `[−0.00023, +0.00026]` | `98.269%` |
| | **`03_Locked_Crest_Q8_0_v2`** | **`6.854` (`−46.8%`)** | `3.53402` | `+0.00062` | **`0.003541`** | `−4.1%` `[−0.00036, +0.00004]` | **`98.306%`** |
| | `04_Stock_Q6_K` | `5.294` | `3.53083` | `−0.00028` | `0.008107` | `2.3×` worse vs. Crest† | `97.194%` |
| **`edama-petit-31B`** (`52L` Mamba+MoE, `26` win) | `00_BF16_f32_Floor` (`0` quant) | `58.179` | `2.79490` | `+0.00157` | **`0.002148`** (`46.0%`) | `29.8×` Dense floor | `99.113%` |
| | `01_Stock_Naive_Q8_0` | `30.924` (`−46.8%`) | `2.78895` | `−0.00057` | `0.004671` | baseline | **`98.395%`** |
| | `02_GPTQ_Only_Q8_0` | `30.924` (`−46.8%`) | `2.79368` | `+0.00113` | `0.004765` | `+2.0%` `[−0.00031, +0.00052]` | `98.353%` |
| | **`03_Locked_Crest_Q8_0_v2`** | **`30.924` (`−46.8%`)** | `2.79011` | `−0.00015` | **`0.004506`** | `−3.5%` `[−0.00043, +0.00008]` | `98.349%` |
| | `04_Stock_Q6_K` | `30.852` | `2.78781` | `−0.00098` | `0.006415` | `1.4×` worse vs. Crest† | `98.109%` |

*† `95%` window-level paired bootstrap CI strictly excludes zero. Abbreviations: `KLD` = Kullback–Leibler divergence (`↓`); `PPL` = perplexity (`↓`); `ΔNLL` = paired negative log-likelihood delta vs. BF16 (`↓`); `Same Top-1` = exact argmax agreement with BF16 (`↑`); `PLE` = Per-Layer Embeddings; `MoE` = Mixture of Experts; `-ub` = `llama.cpp` physical micro-batch size.*

Here is the honest takeaway from the table:
- **On Dense + PLE (`Gemma-4-E4B`), the gain is huge:** **`−31.2%` KLD** (`−35.7%` at default `-ub 512`), 95% CI strictly excluding zero, and in PyTorch `ARC-C + HellaSwag` (`n = 2,172`) it **halves downstream answer flips (`46 → 24`, `−47.8%`)**. Pure `GPTQ-Only` delivers `~92%` of the dense `llama.cpp` KLD drop, with `R2 + Crest` providing clean incremental polish.
- **On MoE and Hybrid models, physics explains the smaller raw percentage:** `Locked Crest` still achieves the lowest `Q8_0` KLD on both `OLMoE` (`−4.1%`) and `31B` (`−3.5%`, or `−6.5%` above the native `f32` floor) and rescues `GPTQ-Only`'s slight `+2.0%` regression on `31B`. However, because `36.7–46.0%` of the entire `Q8_0` KLD is `llama.cpp`'s native MoE floor and stock `mmq.cu` dynamically quantizes activations to 8 bits (`W8A8`), weight-only optimization hits an irreducible `W8A8` + routing floor.
- **Across all 3 architectures, `Locked Crest Q8_0 v2` beats stock `Q6_K` significantly** (`7.9×`, `2.3×`, and `1.4×` lower KLD, all CIs excluding zero).

### Long-Context Stability on Hybrid Mamba-2 + MoE (`4K → 32K`)

Because Mamba-2 projections compute recurrent state-decay timesteps, we stress-tested `edama-petit-31B` on continuous unseen documents at `4K`, `16K`, and `32K` (`n = 3` docs/length, `f16` KV cache, all `23` MoE routers kept in `BF16` at just `7.4 MB`).

![Figure 3: 31B Mamba-2 + MoE long-context stability from 4K to 32K](/blogi/assets/images/quantwise-v5-31b-longctx-stability.png)

*Figure 3: `edama-petit-31B` (`4K → 32K`, `n = 3` docs/length, routers in `BF16`, `f16` KV cache). We detected no recurrent Mamba KLD drift up to `32K` (`Q4/Q1 = 1.00×` Mamba-only, `1.08×` full set vs. preregistered `1.50×` threshold), and top-6 routing agreement remained flat (`97.48–97.81%`). We scope this honestly to `Q8_0` weights and `L ≤ 32K`.*

---

## 3. The Third Lesson (*Zero File-Drawer*): What Two Blind Audits Cut — And Why That Made the Work Stronger

Our initial hypothesis went even further: we thought late-layer activation-whitened spectral truncation (`W_LASER*`) might act as a universal "zero-noise reference" (`QWD`) replacing standard `KLD`.

We subjected the draft to two rounds of harsh blind audits (*Claude Opus 5.6 Maksimi* and *Qwen4-Max* — automated LLM reviews, not formal human peer review). Round 1 came back brutal (`3/10`) with six mandatory falsification gates. We ran every single one — and discovered the exact physical boundary:

![Figure 4: Exploratory activation-whitened spectral truncation and planted-noise QWD regime separation](/blogi/assets/images/quantwise-v5-exploratory-laser-qwd.png)

*Figure 4 (Appendix A): Left — activation-whitened effective rank `erank(W·L_H)` collapses from `37.5 → 6.0` on `Gemma-4-E4B` late layers (while unweighted raw weight rank stays `1,978 / 2,560`). Right — planted-noise ground-truth test (`OLMoE-1B-7B`, `8` real GGML quants `Q6_K..IQ1_M`): `QWD` beats `KLD` on `8/8` quants under structured tail-subspace noise (`−11.8%` to `−27.7%` MAE), but fails `0/8` under isotropic full-rank noise.*

Here is the transparent result we moved to Appendix A of the Zenodo paper:
- **Activation-whitened truncation (`L34–L41`)** lifted `Gemma-4-E4B` `ARC-C + HellaSwag` by `+0.87 pp` (`+20` net items / `2,172`, uncorrected McNemar `p = 0.0225`), but Holm-Bonferroni correction across the 5 benchmark tests gives `p = 0.11`, paired with a `+0.0118` NLL perplexity trade-off (classic LASER behavior). Finnish protection on `Kotus-994 PPL` was directional (`52.06 < 52.11 < 52.18`), not statistically significant.
- **Planted-noise ground truth:** An entropy placebo (`T = 1.00051`) was ruled out. `QWD` beat `KLD` on `8/8` quantized descendants **exclusively under structured tail-subspace perturbations**, and failed `0/8` under small isotropic noise.

That was the real payoff of refusing to hide negative controls: **when you dare to ask basic questions and try to break your own favorite hypothesis, what survives is much stronger** — a clean, reproducible, engine-level measurement law for `Q8_0` and a zero-patch quantizer that works in stock `llama.cpp` today.

---

## 4. Paper, Code, and Cryptographic Proofs

- **Zenodo Preprint (`v1.0.1`, 12-page PDF + all 17 Python scripts + 17 raw JSON logs + verbatim Round 1 & Round 2 reviews + 5× dual RFC 3161 DigiCert & FreeTSA timestamps):** [DOI 10.5281/zenodo.25823124](https://doi.org/10.5281/zenodo.25823124) · [zenodo.org/record/25823124](https://zenodo.org/record/25823124)
- **Previous Kataguru Research Publications:**
  - *QuantWise 4.1 (`Zero-Patch GGUF`)*: [DOI 10.5281/zenodo.25700661](https://doi.org/10.5281/zenodo.25700661)
  - *QuantWise v3 (`ReLU²` Polarity)*: [DOI 10.5281/zenodo.25645040](https://doi.org/10.5281/zenodo.25645040)
  - *QuantWise v2 (`DeepSeek-V4.1 MXFP4`)*: [DOI 10.5281/zenodo.25586970](https://doi.org/10.5281/zenodo.25586970)
  - *Kide v3 (`Router Steering`)*: [DOI 10.5281/zenodo.25561145](https://doi.org/10.5281/zenodo.25561145)
  - *Kide V2 / SPITTAKE (Parts I–II)*: [DOI 10.5281/zenodo.25297127](https://doi.org/10.5281/zenodo.25297127) · [DOI 10.5281/zenodo.25440775](https://doi.org/10.5281/zenodo.25440775)
  - *Two-Layer Script-Bleed Suppression (`Qwen4` Paper III)*: [DOI 10.5281/zenodo.25027680](https://doi.org/10.5281/zenodo.25027680)
  - *Deep-Thinking Geometry (`EXP-0022`)*: [DOI 10.5281/zenodo.24967532](https://doi.org/10.5281/zenodo.24967532)
  - *Qwen4 Selective Uncensoring (`v1.1.0`)*: [DOI 10.5281/zenodo.24964375](https://doi.org/10.5281/zenodo.24964375)
  - *Kataguru-ATLAS v2.1.0*: [DOI 10.5281/zenodo.24797433](https://doi.org/10.5281/zenodo.24797433)
  - *The Harmonic Mirage*: [DOI 10.5281/zenodo.24616991](https://doi.org/10.5281/zenodo.24616991)
  - *Functional Locality in Sparse MoE*: [DOI 10.5281/zenodo.24445840](https://doi.org/10.5281/zenodo.24445840)
  - *Kernel-Level MoE Non-Determinism*: [DOI 10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305)
