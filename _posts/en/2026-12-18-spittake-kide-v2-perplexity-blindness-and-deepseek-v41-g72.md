---
title: "SPITTAKE & Kide V2 (Parts I–II): Keeping Every Expert Alive, Perplexity Blindness in Dynamic Routing, and DeepSeek-V4.1 G72 at 1.14 Bits"
description: "We released two strictly training-free (0-SGD) SPITTAKE flagship editions for modified Basalt v9.2 — Qwen3.8-Flash-Next-SpitTake (85.7 GiB) and Deepseek-4.1-SpitTake G72 (72.09 GiB mixed-IQ experts = 1.14 bits per original expert param, 0 GiB SSD expert spill, LiveCodeBench v6 81.71%, MBPP+ 84.4%, Kotus 87.5%) — alongside our Kide V2 Part I and Part II studies."
date: 2026-12-18 05:00:00 +0200
categories: [artificial-intelligence]
lang: en
translation_key: spittake-kide-v2-perplexity-blindness-deepseek-g72
permalink: /en/2026/12/18/spittake-kide-v2-perplexity-blindness-and-deepseek-v41-g72/
image: /assets/images/spittake-brand-banner.jpg
image_alt: "SPITTAKE — Flagship Quality, Fraction of the Size, Zero Training (0-SGD), Pure Official Weights, 100% Experts Alive."
---

*By **Jari Katajisto** (Kataguru Research) · Part I (Zenodo `v1.0.0`): [DOI 10.5281/zenodo.25297127](https://doi.org/10.5281/zenodo.25297127) *(Concept DOI: [`10.5281/zenodo.25297126`](https://doi.org/10.5281/zenodo.25297126))* · Part II (`v1.0.0`, dual RFC 3161 `2026-12-18 01:06:39 UTC`, Zenodo draft `25366224` queued for publish once Zenodo's upload proxy recovers) · Open-Weights SPITTAKE Releases (`0-SGD`, Pure Official Weights): [`kataguru/Qwen3.8-Flash-Next-SpitTake`](https://huggingface.co/kataguru/Qwen3.8-Flash-Next-SpitTake) · [`kataguru/Deepseek-4.1-SpitTake`](https://huggingface.co/kataguru/Deepseek-4.1-SpitTake)*

Frontier open-weights Mixture-of-Experts (MoE) models now rival closed cloud systems, yet their memory footprint locks out normal workstations. Official `Qwen/Qwen3.8-Flash-Next` requires `336 GB` in `BF16` (`~100 GiB` even in 4-bit), and `deepseek-ai/DeepSeek-V4.1-Flash-1214` carries **`269.1 GiB` of routed `MXFP4` experts** on top of its `188.83 GiB` `FP8` `Engram` table.

Standard compression forces a painful trade-off: quantizing every expert uniformly down to ~2 bits degrades morphologically rich languages like Finnish, while deleting whole experts (`REAP`) permanently erases rare specialists.

**SPITTAKE** (technically **Kide V2**) was built with one practical mission: bring flagship MoE models to everyday consumer and workstation hardware **strictly training-free (`0-SGD`), derived purely from official original weights**, while keeping **100 % of routed experts alive** and preserving flagship quality.

We have now published both SPITTAKE models on Hugging Face together with our modified **`Basalt v9.2`** runtime patch (`runtime/basalt_v92_patch.diff`) and our **Kide V2 Part I & Part II** empirical studies.

---

## 1. Kide V2: Keeping 100 % of Experts Alive with Adaptive Widths & Mixed-IQ Tiers

Instead of killing whole experts, **Kide V2** keeps every expert alive and routable (`512/512` on `Qwen3.8-Flash-Next`, `384/384` on `DeepSeek-V4.1`) while assigning each `(layer, expert)` pair its own quantization-block-aligned SwiGLU neuron width (`n_ff`) based on measured activation energy (`min_ff > 0`).

On `DeepSeek-V4.1` (`40L × 384E × 2304`, `15,360` experts), we combined `50 %` adaptive widths with **3-tier heterogeneous per-expert quantization (`G72`)** calibrated with a diagonal-Hessian `imatrix`:

| Tier (`G72`, `15,360` experts) | Format | Experts / Layer | Mean Width (`near256`) | Real Width Retained `↑` | Format `bpw` | Storage (`GiB`) `↓` | FI / Code Routing Share |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Tier 1 (Hot workhorses)** | `IQ3_XXS` | `64` | `2,135 / 2,304` | **`91.89 %`** | `3.063` | `29.93` | **`65.96 %` / `61.85 %`** |
| **Tier 2 (Warm mid-tier)** | `IQ2_XXS` | `64` | `1,799 / 2,304` | **`76.46 %`** | `2.063` | `16.99` | `15.73 %` / `18.91 %` |
| **Tier 3 (Long tail)** | `IQ1_M` | `256` | `786 / 2,304` | `32.05 %` | `1.750` | `25.17` | `18.31 %` / `19.24 %` |
| **Total / Weighted** | **Mixed-IQ** | **`384`** | **`1,179`** | **`49.42 %`** | **`1.139` / orig param** (`2.665` FI-wt) | **`72.09`** (`−73.21 %`) | `100 %` / `100 %` |

*Direction legend: `↑` = higher is better, `↓` = lower is better. Every `near256` zero-padded `gate_proj` and `up_proj` row was unit-tested against `libggml-base.so` and dequantizes to bit-exact `0.000e+00`. Contamination audit against the `6,493`-document calibration superset: `0/200` 8-gram overlaps on `Kotus-Unseen-200` and `0/120` on `Euro-120`.*

**Why leave the `188.83 GiB` `FP8` `Engram` table completely lossless?** Our ablation (`ATLAS v1-HD` & `EXP-DS01`) proved that disabling `Engram` increases Finnish perplexity by **`+73.7 %` (`3.70 → 6.42 PPL`)**, and even naive `Q4_0` quantization of `Engram` alone (with `100 %` untouched experts) injects `KL = 0.0510` and slashes greedy `Top-1` agreement by **`−6.53 pp` (`100 % → 93.47 %`)**. Because `Basalt` streams `Engram` directly from PCIe Gen4/5 NVMe (`O_DIRECT`, `0 GiB` RAM, `0 GiB` VRAM), keeping it untouched guarantees zero RAM cost and zero Engram fidelity loss while compressing routed experts by **`−73.21 %` (`269.1 → 72.09 GiB`)**.

![DeepSeek-V4.1 EXP-DS03 shootout and Engram ablation](/blogi/assets/images/spittake-part2-deepseek41-g72-and-engram.png)

---

## 2. Core Scientific Discovery of Part II: Perplexity Blindness & Quadratic Fidelity Damping (`θ = 0.40`)

With variable expert widths, tokens landing on narrower experts execute fewer active neurons than the full model. A natural idea is to let the router dynamically recruit extra experts (`cum_n_ff`) until a cumulative neuron budget is met.

Testing this across two independent MoE families — `Qwen3.8-Flash-Next` in **pure native `BF16`** on both `val` (`16,240` tok) and a fresh unseen `512`-token `confirm` split (`32,649` tok), and `DeepSeek-V4.1` on `64` matched Western documents (`EXP-DS03`) — uncovered a striking, cleanly replicated failure mode:

> **Naive ungated dynamic `top-k` (`θ = 1.0, ρ = 0.0`) lowers raw perplexity (`PPL`) — even on unpruned `100 %` Base (`B2`: `PPL 3.326 → 3.276`) — while severely inflating teacher KL (`+10.1 %` to `+30.3 %`, `Holm p = 0.0008`) and slashing greedy `Top-1` match (`−1.40` to `−5.77 pp`).**

A single quadratic layer-mixing equation explains why. Blending the primary `min_k` output `ȳ₀` (error `e₀ = ȳ₀ − y_base`) with admitted extra experts `ȳₓ` at probability mass `λ = m_extra` yields squared error quadratic in `λ`, minimized at:

> **`λ* = max(0, ⟨−e₀, ȳₓ − ȳ₀⟩ / ‖ȳₓ − ȳ₀‖²)`**

Because `ȳₓ − ȳ₀` is large and nearly orthogonal to `e₀`, optimal `λ*` is small (`~0.03–0.08`). Naive `θ = 1.0` injects `m_extra = 0.16–0.22` (`≫ λ*`), overshooting the optimum and corrupting fine-grained logit rankings while masking the damage behind lower NLL.

![Perplexity blindness and two-family ΔKL vs m_extra collapse](/blogi/assets/images/spittake-part2-perplexity-blindness-collapse.png)

A full `2×2` factorial (`θ × ρ`) across both model families cleanly separated the roles:
- **Weight damping `θ = 0.40`** performs `~95 %` of fidelity protection: removing `θ` immediately blows up KL even with `ρ = 0.15` ON (`p = 0.0001`).
- **Relative score floor `ρ = 0.15` and `cum_n_ff`** act as compute-sparsity throttles.
- **Direct empirical prediction on shipped `G72`:** Because base expert error `‖e₀‖` is larger under `IQ3/IQ2/IQ1_M` quantization than `MXFP4`, the equation predicts `θ = 0.40` will yield a much larger KL drop on `G72`. Evaluating **`EXP-DS03` directly on bit-exact shipped `G72` `.basalt` weights** confirmed an **`8.7×` larger KL reduction (`0.2045 → 0.1889 = −7.6 %`, `Holm p = 0.0003`)** than on `MXFP4` (`−0.0018`), while under-damping to `θ = 0.20` worsened KL (`0.1927`).

---

## 3. Verified Live Benchmarks Across Both Flagship Releases

Both releases run natively on our modified **`Basalt v9.2`** runtime (adding per-expert mixed-type `gu_mask/d_mask` CUDA dispatch, zero-env-var baked dynamic routing, and a root-cause fix to variable-`n_ff` CPU-pool row slicing in `pool.cpp`).

### A. `Deepseek-4.1-SpitTake` (`G72`, `72.09 GiB` Experts = `1.139` Bits/Orig Param, `0` SSD Expert Spill)

| Benchmark (`n`) | Dir | Host & Serving Setup | **`Deepseek-4.1-SpitTake G72`** | Reference Context |
| :--- | :---: | :--- | :---: | :--- |
| **`Kotus-Unseen-200`** (`200`) | `↑` | BIGIPA (`3×16 GB`) / AI-CORE (`4-GPU`) | **`87.5 %` (`175/200`)** · **`87.0 %` (`174/200`)** | **`+6.50 pp`** over twice-as-large `141.7 GiB AdaMix` (`81.0 %`, `p = 0.00235`); **`99.50 %` CPU/GPU parity (`199/200`, `p = 1.000`)** |
| **`EvalPlus HumanEval / HE+`** (`164`) | `↑` | AI-CORE `4-GPU`, `effort = low` | **`97.6 % / 92.1 %`** | `Qwen3.8-Flash-Next Base`: `98.17 / 90.85 %` |
| **`EvalPlus MBPP / MBPP+`** (`378`) | `↑` | AI-CORE `4-GPU`, `effort = low` | **`97.1 % / 84.4 %`** | **Fleet record** (`+2.12 pp` over `100 %` `Flash-Next Base` `82.28 %`) |
| **`LiveCodeBench v6`** (`175`) | `↑` | AI-CORE `4-GPU`, `effort = high`, `32k` | **`81.71 %` (`143/175`)** (`Easy 100 %`, `Med 92.3 %`, `Hard 65.0 %`) | Beats `Flash-Next SpitTake` (`80.00 %`, `Hard 61.3 %`) at `1.14` bits/orig param |
| **`Euro-120` CJK Bleed** (`120`) | `↓` | BIGIPA `3×16 GB`, `0` desinicization | **`5.00 %`** (`fi 0/20`, `it 0/20`, `hu 0/20`) | `0 %` Finnish / Italian / Hungarian bleed |
| **Long `1M` Context (Finnish Needle)** | `↑` | BIGIPA **`16 GB` `GPU 0`** (`FP8` MLA KV) | **`244,744` tok (`417.5 tok/s`) PASS · `489,401` tok (`419.6 tok/s`) PASS** | Flat prefill throughput up to `~0.5M` tokens on a `16 GB` primary card |
| **Decode Speed (`c = 1` FI / EN / Code)** | `↑` | AI-CORE `3-GPU` (`2×5090+5060Ti`, `24 GiB` RAM) | **`69.6 / 82.6 / 99.0 tok/s`** (**`c = 4: 120.4 tok/s`**) | BIGIPA `3×16 GB` (`44.4 GiB` RAM): `30–38 tok/s` pure decode (`20.4–29.6` wall) |

### B. `Qwen3.8-Flash-Next-SpitTake` (`85.71 GiB`, `512/512` Alive, `2× RTX 5090`, `128k`)

| Benchmark (`n`) | Dir | `100 %` `512E` Base (`100 GiB`) | **`SpitTake DynS4` (`85.7 GiB`)** | Paired `Δ` vs. Base (`95 %` Newcombe CI, McNemar `p`) |
| :--- | :---: | :---: | :---: | :--- |
| **Pooled Non-Overlapping (`n = 1,380`)** | `↑` | `84.42 %` | **`83.41 %`** | **`−1.01 pp [−2.29, +0.25]` (`p = 0.141`, PASSES `δ = 3.0 pp` non-inferiority)** |
| **`GPQA Diamond` (`198`)** | `↑` | `88.38 %` (`175`) | **`88.89 %` (`176`)** | `+0.51 pp [−4.21, +5.25]` (`p = 1.000`, parity) |
| **`HumanEval / HE+` (`164`)** | `↑` | `98.17 / 90.85 %` | **`98.78 / 92.07 %`** | `+0.61 / +1.22 pp` (`p = 1.000 / 0.625`) |
| **`MBPP / MBPP+` (`378`)** | `↑` | `96.83 / 82.28 %` | **`96.56 / 81.75 %`** | `−0.26 / −0.53 pp` (`p = 1.000 / 0.791`) |
| **`LiveCodeBench v6` (`175`)** | `↑` | `82.86 %` | **`80.00 %`** (`Easy 100 %`, `Med 92.3 %`, `Hard 61.3 %`) | `−2.86 pp [−7.40, +1.56]` (`p = 0.302`) |
| **`IFEval Strict` P / I (`541`) & `GSM8K` (`1,319`)** | `↑` | `88.54 / 91.61 %` · `91.74 %` | **`87.06 / 90.65 %` · `90.83 %`** | `−1.48 / −0.96 pp` · `−0.91 pp` |
| **`Kotus-Unseen-200` (`200`) & `Euro-120` (`120`)** | `↑`/`↓` | `70.50 %` · `2.50 %` | **`69.50 %` · `1.67 %`** (`fi 0/20`) | `−1.00 pp` (`p = 0.754`) · `−0.83 pp` |
| **`Vision-265` (`265`)** | `↑` | `92.08 %` | **`89.06 %`** | `−3.02 pp [−6.12, −0.21]` (`p = 0.057`, Holm `0.459`) |
| **Safety (`JBB-100` / `XSTest-450`) & `128k`** | `↓`/`↑` | — · `3/3 PASS` | **`JBB SR 0.0050`** · **`90.8 / 81.0 %`** · **`3/3 PASS`** | Passes `Protective-ATLAS` (`SR <= 0.05`), `257 tok/s` (`Code 324`, `c = 4: 505`) |

*Direction legend: `↑` = higher is better, `↓` = lower is better.*

![Live paired 95% Newcombe CI forest plot](/blogi/assets/images/spittake-part2-live-paired-forest.png)

---

## 4. Honest Limitations & *Zero File-Drawer* Registry

Following our *Zero File-Drawer* standard, we publish every dead end and surprising control result alongside the wins:

1. **Closed-Form Layerwise Router Recalibration & `OBS/Ridge` Rejected (`EXP-0059` & `EXP-0059b`):** Across `5` depths (`L02–L44`, pure `BF16`) up to `Top-64` candidate support, unconstrained `NNLS` recovered only `2.01–8.91 %` of layerwise MSE (against the `K/H = 2.50 %` random DOF floor at `H = 2,560`), and both a `48`-layer closed-form scalar gauge and an exact `L12+L24` simplex oracle **worsened** held-out end-to-end KL (`+0.00152` and `+0.00061`). End-to-end SGD router training remains explicitly outside our `0-SGD` scope.
2. **Surprise Control: Unweighted `CAMERA-P (CJK = 0)` Beat Static Domain-Reweighted `Kide V2` (`EXP-DS03`):** On `64` matched `DeepSeek-V4.1 MXFP4` documents, unweighted pooled `L2²` excluding CJK (`KL = 0.1099`, `Top-1 = 88.65 %`, `FI = 8.539`) beat domain-reweighted static `Kide V2 α = 0.25` (`0.1210`, `p = 0.027`, `Holm 0.109`), while both crushed `REAP-50 %` (`0.1582`) and `REAP+DYN` (`0.1524`, `Holm p = 0.0008`).
3. **`FixedK12` Edged `cum_n_ff` on Fresh `confirm` & Live Equivalence:** On the strictly unseen `512`-token `confirm` split, width-unaware damped `FixedK12` (`KL = 0.0854`) edged `cum_n_ff` (`0.0862`, `p = 0.0389`), and live `DynS4` vs. `Static` is statistical equivalence (`+0.08 pp`, `p = 1.000`, `−12.7 %` decode speed). The primary fidelity gain comes from `θ = 0.40` damping (verified strongly at `−7.6 %` KL on `G72`).
4. **`48 GB` `Qwen3.8` Hard-Coding Floor & New `4.0 : 4.0` Rule:** At `52.5 %` retention (`48 GB`), `LiveCodeBench v6` dropped to `76.57 %` (`Hard 56.25 %` vs. Base `70.00 %`), establishing `~69 %` (`85.7 GiB`) as the flagship floor for `Qwen3.8` and locking a standing `coding == finnish (4.0 : 4.0)` policy for future packs.
5. **Hardware & Language Constraints:** Both models require an **NVIDIA Blackwell (`RTX 50xx`, `sm_120/121`)** primary GPU (`GPU 0 >= 12–16 GB`; heterogeneous `2–4` mixed-GPU rigs such as `RTX 5070 Ti + 2× RTX 5060 Ti` work natively, and `DeepSeek G72` also supports `RTX 40xx/30xx` peer GPUs via build flags), modified **`Basalt v9.2`**, and fast PCIe Gen4/5 NVMe (`>= 300 GiB` for `DeepSeek`). CJK fluency (`CJK = 0.00`) is intentionally traded for Western-language and coding quality.
6. **AI-Assisted Red-Teaming:** Prior to finalization, equations, missing controls, and statistical framing were stress-tested using frontier LLMs (*Claude Opus 5.5* and *Qwen4-Max*, not formal human peer review), motivating all newly executed pure-`BF16` (`EXP-0059b`, `EXP-0061` `val/confirm`) and matched `DeepSeek` (`EXP-DS03`) controls.

---

## 5. Models, Hardware Matrix & Cryptographic Provenance

- **Open-Weights SPITTAKE Repositories (`0-SGD`, Pure Official Weights, `Basalt v9.2` Patch Included):**
  - [`kataguru/Deepseek-4.1-SpitTake`](https://huggingface.co/kataguru/Deepseek-4.1-SpitTake) — `72.09 GiB` mixed-IQ experts (`277.73 GiB` total single file including lossless `188.83 GiB` `FP8` Engram). `0 GiB` SSD expert spill on `64 GB` RAM (`1× RTX 5090` or `3× 16 GB` mixed GPUs).
  - [`kataguru/Qwen3.8-Flash-Next-SpitTake`](https://huggingface.co/kataguru/Qwen3.8-Flash-Next-SpitTake) — `85.71 GiB` (`8L MXFP8 + 40L NVFP4 + IQ4 PLE`, full Vision + MTP + `128k`). Runs starting from `1× 12–16 GB RTX 50xx + 64 GB RAM` or `2× RTX 5090 + 32–64 GB RAM`.
- **Research Papers & Reproducibility:**
  - **Kide V2 Part I (`v1.0.0`, live):** [DOI 10.5281/zenodo.25297127](https://doi.org/10.5281/zenodo.25297127) *(Concept DOI: [`10.5281/zenodo.25297126`](https://doi.org/10.5281/zenodo.25297126))*
  - **Kide V2 Part II (`v1.0.0`, 16-page `paper.pdf` + `Basalt v9.2` diff + verified JSONs):** dual RFC 3161 timestamped `2026-12-18 01:06:39 UTC` (**FreeTSA SHA-512** & **DigiCert SHA-256**; `paper.pdf` SHA-256 `0bdce9a1a6e05b39...`, `SHA256SUMS.txt` `6d3c0c436ee2669a...`; Zenodo draft `25366224` queued for automated publish).
- **Previous Papers in the Kataguru Research Series:**
  - *Two-Layer Script-Bleed Suppression (`Qwen4` Paper III)*: [DOI 10.5281/zenodo.25027680](https://doi.org/10.5281/zenodo.25027680)
  - *Deep-Thinking Geometry (`EXP-0022`)*: [DOI 10.5281/zenodo.24967532](https://doi.org/10.5281/zenodo.24967532)
  - *Qwen4 Selective Uncensoring (`v1.1.0`)*: [DOI 10.5281/zenodo.24964375](https://doi.org/10.5281/zenodo.24964375)
  - *Kataguru-ATLAS v2.1.0*: [DOI 10.5281/zenodo.24797433](https://doi.org/10.5281/zenodo.24797433)
  - *The Harmonic Mirage*: [DOI 10.5281/zenodo.24616991](https://doi.org/10.5281/zenodo.24616991)
  - *Functional Locality in Sparse MoE*: [DOI 10.5281/zenodo.24445840](https://doi.org/10.5281/zenodo.24445840)
  - *Kernel-Level MoE Non-Determinism*: [DOI 10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305)
