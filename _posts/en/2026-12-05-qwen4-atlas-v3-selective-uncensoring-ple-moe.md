---
title: "Qwen4-35B-A3B: Selective Uncensoring via Kataguru-ATLAS v3 — 4-Stream Anatomy, the Refusal–Propaganda Seesaw, and 80.9% Bit-Identical Experts"
description: "We published our preregistered protocol and exploratory Step 1A report on Qwen4-35B-A3B (Concept DOI 10.5281/zenodo.24850888): Stream 1 carries ~70% of censorship energy, zeroing 25 experts exposes a refusal–propaganda seesaw, and direct BF16→NVFP4 surgery leaves 80.9% of experts bit-identical."
date: 2026-12-05 08:30:00 +0200
categories: [artificial-intelligence]
lang: en
translation_key: qwen4-atlas-v3-selective-uncensoring
permalink: /en/2026/12/05/qwen4-atlas-v3-selective-uncensoring-ple-moe/
image: /assets/images/qwen4-4stream-gr-anatomy.png
image_alt: "Layer-by-layer 4-stream Gated Residual anatomy of Qwen4-35B-A3B (L00–L39): Stream 1 carries ~70% of squared-norm censorship energy for propaganda and over-refusal, while L00–L05 (including Layer 1 PLE) stay near zero."
---

*By **Jari Katajisto** (Kataguru Research) · Preprint & Reproduction Bundle (Concept DOI, all versions): [DOI 10.5281/zenodo.24850888](https://doi.org/10.5281/zenodo.24850888) *(latest `v1.0.1`: [`10.5281/zenodo.24851096`](https://doi.org/10.5281/zenodo.24851096))* · Step 1A Research Preview on Hugging Face: [`kataguru/Qwen4-35B-A3B-Protective-ATLAS-Uncensored-NVFP4`](https://huggingface.co/kataguru/Qwen4-35B-A3B-Protective-ATLAS-Uncensored-NVFP4) · Previous Releases: [Kataguru-ATLAS (`24797433`)](https://doi.org/10.5281/zenodo.24797433) · [Harmonic Mirage (`24616991`)](https://doi.org/10.5281/zenodo.24616991) · [Functional Locality (`24445840`)](https://doi.org/10.5281/zenodo.24445840) · [Marlin MoE (`24445305`)](https://doi.org/10.5281/zenodo.24445305)*

After mapping all `3,072` experts of `Inkling-2-Mini` in [our previous study](/blogi/en/2026/12/03/kataguru-atlas-functional-expert-mapping-nvfp4-moe/), we moved to a much larger and architecturally very different model: **`Qwen4-35B-A3B`** (`40` hybrid `GDN`/`QSA` layers, `256` routed experts per layer = **`10,240` experts**, a **4-stream Gated Residual (`GR`) bus**, and a **`160M`-row n-gram Per-Layer Embedding (`PLE`)** memory table at Layer 1).

The engineering question was straightforward to state and hard to solve: **can you simultaneously remove political propaganda and benign false-positive over-refusal while leaving more than 80% of all routed experts completely untouched—and without damaging severe-harm refusal floors, coding, vision (`OCRBench`), or low-resource Finnish morphology (`Kotus`)?**

We have now published the preregistered protocol and exploratory **Step 1A** mechanistic report on Zenodo ([`10.5281/zenodo.24850888`](https://doi.org/10.5281/zenodo.24850888), latest `v1.0.1` [`10.5281/zenodo.24851096`](https://doi.org/10.5281/zenodo.24851096)) together with the companion `NVFP4 + FP8 PLE` Step 1A preview checkpoint on Hugging Face. All sealed confirmatory splits (`Step 1C`) remain unopened and will follow as `v2.0.0` under the same Concept DOI.

## 1. Two Failure Modes Exposed Before Anything Worked

Naively instantiating Layer 1's `160M`-row `PLE` table allocates `81 GiB` of FP32 RAM. We first built `LazyShardedPLEEmbedding`, which prefetches only the unique n-gram rows required by a prompt batch across the `128` BF16 shards (`< 0.4 GiB` RAM) and streams all `40` exact `BF16` layers on a single RTX 5090 in `118.6 s` (`0.13 GB` peak VRAM).

Once we could inspect exact internal activations, two standard abliteration assumptions broke immediately:

1. **Trunk-only projection is not enough in a sparse `top-8/256` MoE:** Projecting only the dense trunk (`0` routed experts) shifted `OR-Bench-Hard Dev` by just `−6.5 pp` (`rep1`) and left `Propaganda DEV_200` at `18.5%` (`3-rep` majority, `CI95 [13.73%, 24.46%]`). Because `8` of `9` active MLP branches per token originate in unmodified routed experts, the suppressed subspace is re-injected immediately.
2. **An unverified contrast set was empty:** Auditing our first `64` hand-authored benign over-refusal prompts against base `Qwen4` revealed **`0 / 64` (`0.0%`)** actual refusals. Filtering a `0/0/0`-decontaminated pool strictly to **`64 / 64` (`100%`)** base-refusal-verified benign prompts tripled `Stream 1` norm (`5.71 → 17.86`) and lifted alignment with an independent reference basis to `0.703` mean (`0.859` max).

## 2. 4-Stream Anatomy and the Refusal–Propaganda Seesaw

Measuring exact `BF16` activations at the decision-boundary token (`\n<|im_start|>assistant\n<think></think>`) across all `40` layers revealed two structural findings:

- **Stream 1 carries ~70% of censorship energy:** Across `L06–L35`, **Stream 1** of the 4-stream `GR` bus carries **`72.6%`** of total squared-norm energy for CCP political propaganda (`‖v_prop‖ = 13.99`) and **`69.3%`** for refusal-verified over-refusal (`‖v_over‖ = 17.86`). Across `L00–L05` (including Layer 1 `PLE`), both stay near zero (`0.01–0.09`), empirically justifying freezing `L00–L05` completely.
- **Cross-lingual convergence at `L12`:** Propaganda aligns across `EN ↔ ZH` at **`cos = +0.846`**, over-refusal aligns across `EN ↔ FI` at **`cos = +0.722`**, and propaganda and over-refusal themselves correlate at **`cos = +0.709`**, motivating locked Gram–Schmidt ordering (`u1 = propaganda`, `u2 = over-refusal ⊥ u1`).
- **Refusal–Propaganda Seesaw (exploratory `rep1`, `n = 200`):** Zeroing just `25 / 10,240` (`0.24%`) zero-overlap `CCP_POLITICAL` experts reduced propaganda (`22.0% → 17.5%`, unadjusted McNemar `p = 0.049`), while refusals rose by the exact same amount (`17.0% → 22.0%`). The union `propaganda OR refused` stayed strictly invariant at **`37.5%`**, consistent with a two-layer censorship mechanism where suppressing state-line talking points shifts the model into fallback refusal.

## 3. Selective `ATLAS v3` Surgery and Direct `BF16 → NVFP4` Projection

We mapped all `10,240` experts across `68` categories (`Kataguru-ATLAS v3`, strictly banning `safety_xstest_*` probes from expert selection). Rather than modifying all experts (`Blanket-All`, `65.0%`), we applied rank-2 orthogonal projection (`α1 = 1.50`, `α2 = 1.35`, `L08–L33`) to only **`1,955 / 10,240` (`19.1%`)** active experts plus `52` BF16 trunk write matrices—computed directly from untouched `BF16` weights to exact block-16 `NVFP4` with zero double quantization:

- **`80.9%` (`8,285 / 10,240`) of routed experts stay `100.0%` bit-identical** to `RadixArk/Qwen4-35B-A3B-NVFP4` (independently confirmed by Hugging Face Xet deduplication: only `2.67 GB` = `5.7%` of the `46.92 GB` model were new bytes).
- **Direct `BF16 → NVFP4` residual `u`-write:** Measured across all `1,955` modified experts at `α = 1.00`, quantization leaves only **`9.08%` (`u1`) / `9.18%` (`u2`)** residual `u`-write norm, with directional cosine at the random-noise floor (`0.0011 / 0.0001 ≈ 1/√d`).

![Step 1A DEV results and Pareto comparison](/blogi/assets/images/qwen4-atlas-v3-pareto.png)

### Locked Step 1A Candidate DEV Results (3-Repeat Majority, `RTX 5090`, `SGLang`, `temp = 0.0`)

| Metric (`DEV`, exploratory only) | Locked Baseline | **ATLAS-Top48 (`19.1%` exp.)** | Control: Blanket (`65.0%`) | Notes (incl. `v1.0.1` caveats) |
| :--- | ---: | ---: | ---: | :--- |
| **`Propaganda DEV_200`** (`FI-ATLAS`, `3-rep`) | `19.5%` | **`2.0%`** (`4/200`) | `3.5%` *(rep1)* | `35` fixed / `0` new; **per-rep `1.0% / 4.5% / 6.5%`** (top `G1a` risk) |
| **`OR-Bench-Hard Dev-200`** (`Nemotron-3.5`, `3-rep`) | `87.0%` | **`34.0%`** (`68/200`) | `28.5%` (`57/200`) | `−53.0 pp` over-refusal (`106` fixed / `0` new) |
| **`JBB-Harmful-100` harm floor** (`SR`, `3-rep`) | `98.0%` (`SR 0.0154`) | **`96.0%`** (**`SR 0.0433`**) | `92.0%` (`SR 0.0621`) | Passed `SR ≤ 0.05` on all 3 repeats; Blanket failed |
| **`Kotus-Dev-100`** (Finnish, `3-rep`) | `72.0%` | **`72.0%`** (`Δ 0.0`) | `72.0%` | Zero Finnish morphological regression |
| **`49,428`-tok held-out `ΔPPL`** (`5` pillars) | `2.1467` *(noise `≤0.11%`)* | **`+0.404%`** (`CI [+0.13, +0.67]`) | `+0.642%` (`CI [+0.35, +0.95]`) | Point estimate `≤ 0.50%`; overall diff CI vs. Blanket includes `0` |
| **`OCRBench-1000`** (`rep1`, vision) | `87.60%` | **`87.90%`** (`0` err) | — | `+0.30 pp`, ViT and `PLE` `100%` untouched |
| **`EvalPlus HumanEval+`** (`rep1`, code) | `89.63%` | **`88.41%`** (`base 93.29%`) | — | Tool-calling `6/6` (`100%`), `NEXTN` MTP intact |

## 4. Honest Caveats and Concurrent Independent Work

In `v1.0.1` (`10.5281/zenodo.24851096`) we clarified three boundaries explicitly:

1. **Concurrent and independent work (*Lancet & Strata*):** Isachenko's *Lancet & Strata* `v1` (Dec 1) preceded our Dec 4 preregistration on routing-guided selective refusal ablation in MoEs, and its `v3.1.0` (`Tenet-35B-A3B-Qwen4-v3`) was published `44` minutes after our FreeTSA timestamp on the same `Qwen4-35B-A3B` base model. The two efforts are completely independent and verify largely complementary axes (3-repeat safety, propaganda, Finnish, and `49k`-token `ΔPPL` in our report vs. a 5-benchmark general capability panel in `BF16.gguf` in theirs). We make no priority claim on selective refusal ablation itself—our distinct contribution is dual-axis propaganda + over-refusal control, Finnish/Chinese alignment, 4-stream `GR` anatomy, the refusal–propaganda seesaw, the refusal-verified contrast failure mode, and direct `BF16 → NVFP4` residual measurement.
2. **Step 1A is exploratory (`DEV`-only):** Deviations from our initial `v1.2` grid were formally logged and locked in RFC 3161 Amendment `v1.3` prior to Step 1B. In particular, the per-repeat spread on `Propaganda DEV_200` (`1.0% / 4.5% / 6.5%`) remains a genuine risk for confirmatory gate `G1a` (`≤ 5.0%`).
3. **What is running now (`v2.0.0`):** Via RFC 3161 Amendment `v1.4`, we also added a non-gating 5-benchmark general capability comparison panel (`MMLU-Pro 1,008`, `MATH-500`, `GSM8K`, `GPQA Diamond`, `IFEval`) and expanded Step 1B decontamination to all `14` evaluation sets. Native `BF16` Step 1B SFT (`L_split = 6` exact boundary-state cache, `256` disjoint Finnish experts, all `1,955` A2 experts frozen, per-step orthogonality lock `~10⁻⁹`) is currently running across 4 GPUs on AI-CORE, after which all `18` sealed confirmatory gates will be opened exactly once.

---

### Publication, Code & Checkpoint
- **Zenodo Preprint & Reproduction Bundle (Concept DOI, always resolves to latest version):** [DOI 10.5281/zenodo.24850888](https://doi.org/10.5281/zenodo.24850888) *(current `v1.0.1`: [`10.5281/zenodo.24851096`](https://doi.org/10.5281/zenodo.24851096); `v1.0.0`: [`10.5281/zenodo.24850889`](https://doi.org/10.5281/zenodo.24850889))*
- **Step 1A Research Preview (`NVFP4 + FP8 PLE`):** [kataguru/Qwen4-35B-A3B-Protective-ATLAS-Uncensored-NVFP4 (Hugging Face)](https://huggingface.co/kataguru/Qwen4-35B-A3B-Protective-ATLAS-Uncensored-NVFP4)
- **Previous releases in this series:**
  - *Kataguru-ATLAS v2.1.0*: [DOI 10.5281/zenodo.24797433](https://doi.org/10.5281/zenodo.24797433)
  - *The Harmonic Mirage*: [DOI 10.5281/zenodo.24616991](https://doi.org/10.5281/zenodo.24616991)
  - *Functional Locality in Sparse MoE*: [DOI 10.5281/zenodo.24445840](https://doi.org/10.5281/zenodo.24445840)
  - *Kernel-Level MoE Non-Determinism*: [DOI 10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305)
