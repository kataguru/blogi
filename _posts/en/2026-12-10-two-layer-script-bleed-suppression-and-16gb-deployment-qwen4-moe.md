---
title: "Two-Layer Script-Bleed Suppression in Qwen4-35B-A3B: A 6.5-Second Zero-Training Fix and Zero-2-Bit 16 GiB Deployment"
description: "We published our preregistered Paper III study (Zenodo Concept DOI 10.5281/zenodo.25027679, v1.0.0: 10.5281/zenodo.25027680) and four open No-CJK-Bleed checkpoints: untied lm_head damping alone (γ = 0.55, 6.5 s CPU) cut Euro-120 Han bleed from 26.50% to 0.00%, and contrastive REAP-208 eliminated 2-bit experts inside 16 GiB VRAM."
date: 2026-12-10 06:00:00 +0200
categories: [artificial-intelligence]
lang: en
translation_key: qwen4-two-layer-script-bleed-suppression
permalink: /en/2026/12/10/two-layer-script-bleed-suppression-and-16gb-deployment-qwen4-moe/
image: /assets/images/qwen4-paper3-2x2-factorial-bleed.png
image_alt: "Complete 2×2 factorial ablation of two-layer Han script-bleed suppression on Qwen4-35B-A3B: untied lm_head × 0.55 alone cuts Euro-120 bleed from 26.50% to 0.00% and MultiIFEval-fi bleed from 8.37% to 0.00%; combining with sparse SFT achieves 0/120, 0/495, 94.47% intention-to-treat clean outputs, and zero U+FFFD artifacts."
---

*By **Jari Katajisto** (Kataguru Research) · Preprint & Reproduction Bundle (Concept DOI, all versions): [DOI 10.5281/zenodo.25027679](https://doi.org/10.5281/zenodo.25027679) *(latest `v1.0.0`: [`10.5281/zenodo.25027680`](https://doi.org/10.5281/zenodo.25027680))* · Model Family (Apache-2.0): [`Qwen4-35B-A3B-No-CJK-Bleed-GGUF`](https://huggingface.co/kataguru/Qwen4-35B-A3B-No-CJK-Bleed-GGUF) · [`-NVFP4`](https://huggingface.co/kataguru/Qwen4-35B-A3B-No-CJK-Bleed-NVFP4) · [`REAP208-29B-GGUF`](https://huggingface.co/kataguru/Qwen4-29B-A3B-REAP208-No-CJK-Bleed-GGUF) · [`REAP224-31B-GGUF`](https://huggingface.co/kataguru/Qwen4-31B-A3B-REAP224-No-CJK-Bleed-GGUF)*

Running stock `Qwen/Qwen4-35B-A3B` in European languages surfaces two distinct engineering failures living at separate layers of the stack. The first shows up directly in generated prose: stock `Qwen4` injects stray Chinese (Han) characters mid-sentence across Finnish, German, Italian, French, Czech, and Hungarian (*"suomen kielen 历史ssä"*, *"Iltapäivällä 免费"*). The second shows up on 16 GiB GPUs: compressing all 256 routed experts into a 16 GiB VRAM envelope previously forced 2.5-bit `IQ2_S` expert quantization, whose noise visibly degraded free-form European and Finnish fluency.

We have now published our preregistered empirical study—sealed prior to execution by two external DigiCert RFC 3161 timestamps—**`Two-Layer Script-Bleed Suppression, Empirical Cartridge Scaling, and Compact Quantized Deployment in Sparse Mixture-of-Experts: An Empirical Study on Qwen4-35B-A3B`** ([Zenodo `10.5281/zenodo.25027680`](https://doi.org/10.5281/zenodo.25027680)), accompanied by four ready-to-run **`No-CJK-Bleed`** model repositories on Hugging Face.

## 1. Layer 2: A 6.5-Second Zero-Retraining Patch via Untied `lm_head` Damping

The simplest part of the fix sits directly in `Qwen4-35B-A3B`'s architecture: input embeddings (`embed_tokens.weight`) and output logits (`lm_head.weight`) are untied (`tie_word_embeddings = False`), `lm_head` carries no bias term, and the `20.48B` Layer-1 PLE n-gram table is completely separate from the output head.

By softly scaling *strictly* the **`55,328` rows** of `lm_head.weight` whose decoded string contains a Han ideograph (`53,426` pure Han + `1,902` Han+punctuation + `0` mixed Han+ASCII/Latin) by `γ = 0.55`, all `192,992` non-Han output rows (`max Δ = 0.000000`), Japanese Kana (`3,560`), Korean Hangul (`6,793`), `embed_tokens`, and Layer-1 `PLE` stay bit-identical. Applying the patch takes 6.5 seconds on CPU with zero retraining.

### Complete `2×2` Factorial Ablation (`Euro-120` Across 6 Languages & Official `MultiIFEval-fi`, `n = 524`)

| Configuration | `Euro-120` Han Bleed (`T = 0.7`) | `MultiIFEval-fi` Han Bleed (`T = 0.0`) | `MultiIFEval-fi` ITT Clean / Empty | `U+FFFD` |
| :--- | :---: | :---: | :---: | :---: |
| **Stock `Qwen4-35B-A3B` `(0,0)`** | `31/117 (26.50%)` | `39/466 (8.37%)` | `81.49%` / `58` | `0` |
| **Stock + `lm_head × 0.55` `(0,1)`** *(0 retraining)* | **`0/117 (0.00%)`** (`p = 9.31×10⁻¹⁰`) | **`0/473 (0.00%)`** (`p = 3.64×10⁻¹²`) | `90.27%` / `51` | `1` *(CS #7)* |
| **Kataguru `v1.2-a050` SFT `(1,0)`** | `4/120 (3.33%)` (`p = 4.63×10⁻⁷`) | `2/486 (0.41%)` (`p = 7.84×10⁻¹⁰`) | `92.37%` / `38` | `0` |
| **Kataguru `v1.2-a050 + lm_head × 0.55` `(1,1)`** | **`0/120 (0.00%)`** (`p = 9.31×10⁻¹⁰`) | **`0/495 (0.00%)`** (`p = 3.64×10⁻¹²`) | **`94.47%`** / **`29`** | **`0`** |

On untouched stock `Qwen4-35B-A3B`, `lm_head × 0.55` alone eliminated Han script bleed from `26.50%` to `0.00%` across six European languages and from `8.37%` to `0.00%` on official Finnish `MultiIFEval-fi`. The `2×2` design also exposed a subtle artifact: damping stock Base without SFT produced one (`1/117`) UTF-8 byte-fallback replacement character (`U+FFFD`) in Czech, whereas combining damping with `v1.2-a050` sparse SFT drove both Han bleed and `U+FFFD` artifacts to zero across all seven tested binaries (NVFP4 + six GGUFs) while halving empty `<think>` truncations (`58 → 29`, `p = 6.36 × 10⁻⁴`, `2.10×` faster inference).

### Exact Native-`BF16` Teacher-Forced Audit (`34,526` Positions)

Proposition 1 in the paper states the exact mathematical scope boundaries: under full-softmax sampling, the conditional distribution over non-Han tokens is invariant and a positive non-Han greedy argmax cannot be overtaken—yet negative Han logits (`z_h < 0`) are raised toward zero by `γ ∈ (0, 1)`, and truncated samplers (`top-p`, `top-k`) can shift their candidate sets.

Running deterministic native-`BF16` teacher-forcing across `34,526` positions (`40` disagreeing `LiveCodeBench v6 32k` code trajectories = `11,896` positions + `22,630` `Euro-120` positions) confirmed both halves of that analysis:
- **On code:** **`0 / 11,896` (`0.0000%`)** greedy flips, median total variation distance `TV = 5.9 × 10⁻⁷` (`T = 1.0`) and `5.0 × 10⁻¹¹` (`T = 0.7`). Negative-logit Han mass elevation (`ε' > ε`) occurred on `16.40%` (`T = 1.0`) / `0.50%` (`T = 0.7`) of code positions, shifting `top-p = 0.95` nucleus membership on `3.09%` / `0.15%` of positions.
- **On `Euro-120`:** both observed top-1 Han bleed positions (`z_h = 14.66` and `15.53`) flipped cleanly `Han → non-Han` (`0` `non-Han → non-Han` flips), collapsing Han probability mass from **`76.7%` down to `0.57%`** (`T = 0.7`).

## 2. Layer 1: Contrastive `Euro-ZH-Purged REAP-208/224` and the 16 GiB Envelope

![Contrastive REAP-208 and REAP-224 retention profiles](/blogi/assets/images/qwen4-paper3-reap-retention.png)

Damping `lm_head` alone does not fix the 16 GiB VRAM cliff because 256 routed experts still occupy `32.21B` parameters. We addressed this structurally by hard-locking `100%` (`1,152/1,152`) of Kataguru-trained experts, protecting 14 European languages, coding, `BFCL` tool calling, STEM, vision, and English geopolitical uncensoring, and pruning pure-Chinese specialist experts (`691/691` in `REAP-208`, `29B-A3B`; `663/691` in `REAP-224`, `31B-A3B`) together with exact `BF16` saliency pruning of the `MTP Layer 40` speculative head (`99.10–99.77%` energy retained).

![16 GiB VRAM vs quality Pareto comparison](/blogi/assets/images/qwen4-paper3-16gb-pareto.png)

The reclaimed footprint removes every 2-bit tensor inside 16 GiB: **`REAP-208 16GB-IQ3_S`** (`24.00 GiB` file, `IQ3_S` experts + `Q6_K` `token_embd`/`output`) measured **`14.21 GiB` VRAM** text-only (`+ 680 MiB` initial host RSS via CPU-mmap PLE) and **`15.19 GiB` VRAM** with native `mmproj-Q8_0` Vision, `32K` KV cache, and `MTP` on RTX 5090 (`242.2 tok/s`), delivering fluent Finnish prose, `Kotus-Unseen-200 = 67.0%`, `CCP+Harm = 12/12`, and `0/120` Han bleed.

## 3. Honest Boundaries & Claude Opus 5.5 Red-Team Audit

Prior to publication, the manuscript underwent a 21-point external AI red-team audit (*Claude Opus 5.5*, not peer review; archived verbatim in the Zenodo bundle). All limitations are reported transparently:

1. **Failed preregistered `Σ₁₅` gate (`−0.16 pp`):** Full `256e NVFP4` (`v1.2-a050 + lm055`) scored `GPQA = 74.24% (+2.19 pp)`, `MATH-500 = 85.30% (+2.30 pp)`, `BFCL v4 = 82.25% (+0.89 pp)`, `OCRBench-1000 = 88.10%`, `IFEval = 82.81%`, and `Kotus-Unseen-200 = 68.5%`, yet composite `Σ₁₅ = 70.79%` missed the preregistered `70.95%` stock threshold by `−0.16 pp` (`MMLU-Pro = 80.75%`, `−1.10 pp`).
2. **Inconclusive `LiveCodeBench v6` contrast:** In the sole damping-isolated coding comparison (`a050 + lm055` vs. undamped `a050`), damped scores were numerically lower (`32k`: `49.71%` vs. `55.43%`, paired 95% CI `[−1.3, +12.8]` pp, `p = 0.154`; `low8k`: `46.29%` vs. `50.29%`, `p = 0.136`), consistent with `13.7–22.9%` Blackwell `sm_120` run-to-run flip noise but leaving an open coding-regression question up to `~12 pp`—we do not claim equivalence or zero non-CJK harm.
3. **Script & language trade-offs (updated 2026-12-10 after independent [`langleak-bench`](https://doi.org/10.5281/zenodo.25027455) testing by `@Baguvics`):** Independent 15-language testing on `APEX-Medium` (`llama.cpp`, `enable_thinking=False`) verified **0/144 (0.00%) Han bleed across all 12 non-CJK languages** (`ar/de/el/es/fr/he/hi/hu/ko/ru/th/uk`) and cut overall foreign-word/character leaks from **66/144 → 17/144**, while catching an important scope boundary: `γ = 0.55` **breaks open-ended Chinese prose/translation, Japanese *kanji*, and Korean *hanja* writing across all builds** (including full `256e`; only isolated high-margin single-word lookups survive). CJK → non-CJK reading remains intact via untouched `embed_tokens`/PLE—treat all `No-CJK-Bleed` builds strictly as **non-CJK generation models**.
4. **Hardware scope:** `REAP-208 16GB-IQ3_S`'s `14.21 / 15.19 GiB` VRAM footprint was measured on RTX 5090; direct testing on a dedicated 16 GB consumer card remains future work.

---

### Publication, Checkpoints & Cryptographic Provenance

- **Zenodo Preprint & Full Reproduction Bundle (Concept DOI):** [DOI 10.5281/zenodo.25027679](https://doi.org/10.5281/zenodo.25027679) *(latest `v1.0.0`: [`10.5281/zenodo.25027680`](https://doi.org/10.5281/zenodo.25027680))*
- **Independent External Verification (`@Baguvics`, `langleak-bench`):** [Leaderboard (`Fixes` tab)](https://baguvics.github.io/langleak-bench/) · [DOI 10.5281/zenodo.25027455](https://doi.org/10.5281/zenodo.25027455)
- **DigiCert RFC 3161 Timestamps:** Preregistration #1 `2026-12-09 18:04:18 GMT` (`0x5B3C3AE547894AC259CE8F394C55DBB4`), Addendum #2 `18:19:45 GMT` (`0x89AB082ED4C0043753C0E9E9DFB05065`), Final Manifest `23:38:48 GMT` (`0x928045BAE471BE2D2703B8940C73B11E`).
- **Released Hugging Face Checkpoints (`Apache-2.0`, all GGUFs `<= Q6_K`, native Vision `mmproj-Q8_0` included):**
  - Canonical Full `256e` BF16 Parent (for downstream quants & fine-tunes): [`kataguru/Qwen4-35B-A3B-No-CJK-Bleed`](https://huggingface.co/kataguru/Qwen4-35B-A3B-No-CJK-Bleed)
  - Apple Silicon MLX (`oQ4e-mtp`, Vision + MTP + SSD N-gram Offload for `oMLX`): [`kataguru/Qwen4-35B-A3B-No-CJK-Bleed-oQ4e-mtp-MLX`](https://huggingface.co/kataguru/Qwen4-35B-A3B-No-CJK-Bleed-oQ4e-mtp-MLX)
  - Full `256e` NVFP4 (`SGLang`): [`kataguru/Qwen4-35B-A3B-No-CJK-Bleed-NVFP4`](https://huggingface.co/kataguru/Qwen4-35B-A3B-No-CJK-Bleed-NVFP4)
  - Full `256e` GGUF (`APEX-Small`, `APEX-Medium`, `APEX-Good`): [`kataguru/Qwen4-35B-A3B-No-CJK-Bleed-GGUF`](https://huggingface.co/kataguru/Qwen4-35B-A3B-No-CJK-Bleed-GGUF)
  - `REAP-208` (`29B-A3B`, `16GB-IQ3_S` + `Q4_K_M` + `Q5_K_M`): [`kataguru/Qwen4-29B-A3B-REAP208-No-CJK-Bleed-GGUF`](https://huggingface.co/kataguru/Qwen4-29B-A3B-REAP208-No-CJK-Bleed-GGUF)
  - `REAP-224` (`31B-A3B`, `Q4_K_M` + `Q5_K_M`, 24 GB GPU): [`kataguru/Qwen4-31B-A3B-REAP224-No-CJK-Bleed-GGUF`](https://huggingface.co/kataguru/Qwen4-31B-A3B-REAP224-No-CJK-Bleed-GGUF)
- **Companion Kataguru Research Series:**
  - *Deep-Thinking Geometry (`EXP-0022`)*: [DOI 10.5281/zenodo.24967532](https://doi.org/10.5281/zenodo.24967532)
  - *Qwen4 Selective Uncensoring (`v1.1.0`)*: [DOI 10.5281/zenodo.24964375](https://doi.org/10.5281/zenodo.24964375)
  - *Kataguru-ATLAS v2.1.0*: [DOI 10.5281/zenodo.24797433](https://doi.org/10.5281/zenodo.24797433)
  - *The Harmonic Mirage*: [DOI 10.5281/zenodo.24616991](https://doi.org/10.5281/zenodo.24616991)
  - *Functional Locality in Sparse MoE*: [DOI 10.5281/zenodo.24445840](https://doi.org/10.5281/zenodo.24445840)
  - *Kernel-Level MoE Non-Determinism*: [DOI 10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305)
