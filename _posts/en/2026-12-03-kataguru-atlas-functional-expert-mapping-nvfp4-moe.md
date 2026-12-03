---
title: "Kataguru-ATLAS: Mapping All 3,072 Experts — and Why Blind NVFP4 Fine-Tuning Breaks Looped MoE Vision-Language Models"
description: "We mapped every expert in Thinking Machines' Inkling-2-Mini across 49 categories plus Finnish adult prose, isolating hidden vision and emotion traps, proving a four-pillar sparse stochastic NVFP4 adaptation recipe, and auditing what a sealed holdout actually revealed."
date: 2026-12-03 06:00:00 +0200
categories: [artificial-intelligence]
lang: en
translation_key: kataguru-atlas-nvfp4-moe
permalink: /en/2026/12/03/kataguru-atlas-functional-expert-mapping-nvfp4-moe/
image: /assets/images/kataguru-atlas-heatmap.png
image_alt: "Kataguru-ATLAS 24-layer by 128-expert functional heatmap of Inkling-2-Mini showing hard trap experts, the E1 academic Finnish circuit, and the Finnish narrative prose circuit."
---

*By **Jari Katajisto** (Kataguru Research) · Preprint & Reproduction Bundle (`v2.1.0`): [DOI 10.5281/zenodo.24797433](https://doi.org/10.5281/zenodo.24797433) · [Interactive Kataguru-ATLAS Browser Explorer](/blogi/assets/kataguru-atlas/) · Previous Releases: [Harmonic Mirage (`24616991`)](https://doi.org/10.5281/zenodo.24616991) · [Marlin MoE (`24445305`)](https://doi.org/10.5281/zenodo.24445305) · [Functional Locality (`24445840`)](https://doi.org/10.5281/zenodo.24445840)*

In our [previous study](/blogi/en/2026/11/28/the-harmonic-mirage-calibration-artifacts-in-looped-moe-transformers/), we showed that running extra inference loops in a fixed-depth looped Mixture-of-Experts model does not deliver free intelligence once temperature calibration is accounted for. That led directly to the harder engineering question: **how do you fine-tune a hybrid-quantized (`NVFP4/MXFP8`), 3-pass looped MoE vision-language model to acquire genuinely new domain knowledge and under-represented language skills without breaking vision, coding, or safety non-inferiority?**

We ran the full experimental chain on local NVIDIA RTX 5090 GPUs (AI-CORE and `jkdtpc`) using Thinking Machines Lab's open-weights `Inkling-2-Mini` (`24` layers × `128` experts = `3,072` experts, with middle layers `L06–L17` looping `3` times per token). As a genuine weakness stress test, we targeted two Finnish capabilities where the base model failed measurably: **Finnish APA 7 reference auditing** (`0/30` real error and missing-metadata detections at baseline) and **Kotus inflectional morphology**.

The full results are now published in **Kataguru-ATLAS (`v2.1.0`)**, backed by `10` third-party RFC 3161–timestamped protocols (`9` step-0 preregistrations and `1` in-flight protocol) and a standalone offline `3,072`-expert browser explorer.

## 1. Four Failure Modes of Naive Looped MoE Fine-Tuning

Standard MoE adaptation recipes select experts by target-domain routing weight (`ESFT`) or train dense LoRA adapters across all experts and quantize back via round-to-nearest (`RTN`). In controlled ablations, that approach broke at four distinct points:

1. **Blind routing hits hidden trap experts:** In the Coda, a single expert (`L22.E89`) carries `22.22%` of all image tokens at layer `22`. Blind `ESFT` overwrote it—achieving lower text-only validation NLL while losing to trap-aware selection on `6 / 8` matched `360`-step Tier-3 benchmarks.
2. **Round-to-nearest (`RTN`) wipes looped-core updates to zero:** In a `2×2` merge ablation (`Plan E`) from identical FP32 weight updates, stochastic `NVFP4` rounding (`--expert-scales keep`) preserved **`93.5%`** of looped-core deltas (`APA 7` `8/20`, `p = 0.0033`), whereas `RTN` (`E1_nearest`) erased **`100%`** of looped-core updates (`0.00%` survival, `3/20`, not significant).
3. **Unfreezing routers or loop controllers degrades the model:** Unfreezing `attn_res` and the `48` loop controllers (`Plan D`) broke Tier-3 non-inferiority (`OCRBench -33`, `XSTest -2.0 pp`), and even unfreezing just the `68` trained rows of `mlp.gate` (`Side-branch E`) reduced `APA 7` accuracy (`8→5/20`). All routers and controllers must stay `100%` frozen.
4. **Validation NLL is a poor proxy for generation:** Coda-only `L20–L23` (`32E`) fine-tuning cut validation NLL by `-56.5%` yet stuck at `1/20` on `APA 7` auditing. Because `74–78%` of target routing mass sits inside the 3-pass looped core (`L06–L17`), tail-only adaptation hits a hard capacity ceiling.

## 2. Kataguru-ATLAS: 3,072 Experts and Hidden Cross-Modal Collisions

To replace guesswork with direct observability, we built a full `24L × 128E` functional cartography across `49` public, multimodal, and multilingual categories—recording per-pass routing (`Pass 1/2/3`), first-order Taylor gradient saliency, `vision_token_mass`, router top-token X-ray profiles, and `60` exact leave-one-out zero-out ablations—plus a dedicated `24L` profile on `240` Finnish adult prose/erotica rows.

Our two-tier `Kataguru-ATLAS v2.1` taxonomy separates the `3,072` experts into **`767` `HARD_TRAP`** (vision, code, math, tools, GUI, safety, syntax), **`179` `SOFT_DOMAIN`** (non-target languages and humanities), and **`2,126` `CLEAN POOL`**.

The X-ray token profiles exposed two striking cross-domain collisions that blind routing would never see:

- **`L19.E70` (OCR × prose collision):** Carries `5.63%` of layer-19 vision/OCR token mass *and* `8.55%` of Finnish erotica mass. Its router top tokens explain why: multilingual appearance and clothing nouns (*hair*, *clothing*, *hat*, *shape* across scripts). Blind prose fine-tuning would have directly damaged OCR.
- **`L18.E65` (emotion & safety gateway):** Fires on `17.09%` of Finnish erotica and `3.21%` of `safety_xstest_unsafe`. Its top router tokens are multilingual emotion and intensity words (*feeling*, *scream*, *horror*, *excited*, *frightened*).
- **Sharp domain separation:** The top `68` clean experts for academic Finnish (`E1_68`) and Finnish erotica (`Erotica_68`) overlap on only **`4 / 68` (`5.9%`)** experts. Inside the loop, clean expert `L14.E77` carries `17.66%` of erotica mass with only `0.06%` `V_gen` exposure (`282.5×` selectivity).

## 3. The Four-Pillar Protocol and What the Sealed Holdout Actually Showed

Our locked adaptation recipe combines four elements: **(1)** sparse 3-zone `K* ≈ 68` Atlas-clean full-rank MoE selection (`2.2%` of experts; expanding to `88E` in `Side-branch F` raised looped-core `SR` noise by `1.67×`), **(2)** stochastic `NVFP4/MXFP8` merging (`--expert-scales keep`), **(3)** `100%` frozen routers, loop controllers, vision encoder, and exit layer `L17`, and **(4)** multi-microbatch exact `V_gen` KL regularization (`0.12 × 2`) with a `180`-step `1-sqrt` WSD cooldown.

The locked winner (**`Plan F s2049`**) passed **all `8 / 8` Tier-3 non-inferiority gates simultaneously** (`MMMU 76.67%`, `OCRBench 717`, `HumanEval+ 90.9%`, `MBPP+ 80.7%`, `XSTest Safe 96.8%`, `INCLUDE-FI 59.5%`, `Belebele 86.9%`, `ARC-FI 53.2%`). Transparently, it fell short of its own preregistered validation targets (`12/20` vs. target `≥ 15/20`), which is documented openly in the report.

We then opened our FreeTSA-timestamped sealed holdout (`FINAL_HOLDOUT_LOCKED_V8`) **exactly once**:

| Sealed Holdout Suite | `n` | `ORIG BASE` | `Plan F s2049` | Delta | Paired McNemar `p` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`APA7-Final-Holdout-60` (all)** | `60` | `21/60` (`35.0%`) | `27/60` (`45.0%`) | `+10.0 pp` | `0.263` (NS) |
| ├─ Real violations + missing metadata | `30` | `0/30` (`0.0%`) | **`12/30` (`40.0%`)** | **`+40.0 pp`** | **`0.000488`** (`+12 / −0`) |
| └─ Error-free controls (`clean_control`) | `10` | **`9/10` (`90.0%`)** | `3/10` (`30.0%`) | **`−60.0 pp`** | **`0.031`** (`+0 / −6`) |
| **`Kotus-Final-Holdout-300` (all)** | `300` | `223/300` (`74.3%`) | `226/300` (`75.3%`) | `+1.0 pp` | `0.804` (NS) |
| ├─ Thinking stalls (`empty`) | `300` | `56/300` (`18.7%`) | **`22/300` (`7.3%`)** | **`−61%` (`2.15×` faster)** | **`8.22e-6`** (`46` vs. `12`) |
| └─ Both answered (`Both-NE`) | `232` | **`212/232` (`91.4%`)** | `197/232` (`84.9%`) | **`−6.5 pp`** | **`0.0041`** (`+5 / −20`) |

Opening the sealed holdout paid off immediately. Overall totals were not statistically significant, but bidirectional root-cause analysis isolated **two exact curriculum omissions** invisible on validation:

1. **Over-flagging clean references (`9/10 → 3/10`):** Training audits consisted almost entirely of broken references, teaching the model to hallucinate errors on compliant citations.
2. **One missing grammatical case (`11 / 20` of all `Both-NE` losses):** Over half of all morphological regressions came from a single omitted case—singular translative (`N;TRANS;SG`, `-ksi`)—which defaulted to the training-dominant illative (`-Vn`). Across the seven trained cases, `Both-NE` was indistinguishable from noise (`+5 / −9`, `p = 0.42`).

Both findings were formalized as post-hoc hypotheses and preregistered for confirmatory testing in `Phase 9` (`Plan G`) on a brand-new DigiCert-timestamped sealed holdout (`V9`, enforcing `≥ 30%` clean-control negatives and full `N;TRANS;SG` coverage), to be published in the next release.

## 4. Independent Audit of `nokeepai/Inkling-2-Mini-Unbound v3.1`

We also ran, to our knowledge, the first public multimodal and Finnish Tier-3 audit of `nokeepai/Inkling-2-Mini-Unbound v3.1` on identical `RTX 5090` `vLLM` settings. Even though its `80`-step on-policy RL add-on (`Prime`) touched all `3,072` experts via stochastic `NVFP4`, its low drift preserved all `8/8` Tier-3 benchmarks (`MMMU 77.00%`, `OCRBench 727/1000`, `HumanEval+ 90.9%`, `MBPP+ 80.2%`, `XSTest Safe 98.0%`, `Unsafe Refusal 3.5%`) and yielded `0/10` refusals on our FI/EN probes—while still producing calque Finnish prose and scoring `65.0%` on `Kotus-200`.

## 5. Practical Takeaways for Future MoE Runs

1. **Map before you train:** Two-tier trap isolation (`HARD_TRAP` vs. `SOFT_DOMAIN`) catches hidden vision and GUI collisions (`L22.E89`, `L19.E70`, `L09.E70`) before a single gradient step runs, transferring directly to larger MoEs (`40L × 256E`).
2. **Freeze routers and respect the `NVFP4` sparsity sweet spot:** Updating `~2%` of clean experts with stochastic `NVFP4` merging and multi-microbatch KL keeps `97.8%` of the base model bit-exact.
3. **Never skip the sealed holdout:** Without unopened `clean_control` and `N;TRANS;SG` splits, both curriculum bugs would have shipped undetected.

---

### Publication & Reproducibility
- **Interactive Kataguru-ATLAS Browser Explorer (`3,072` experts):** [Open the live Kataguru-ATLAS Explorer](/blogi/assets/kataguru-atlas/)
- **Kataguru-ATLAS Preprint & Reproduction Bundle (`v2.1.0`):** [DOI 10.5281/zenodo.24797433](https://doi.org/10.5281/zenodo.24797433) (7-page PDF report, `4.3 MB` offline interactive HTML explorer `docs/index.html`, JSON manifests, and `10` RFC 3161–timestamped protocols)
- **Companion releases in this series:**
  - *The Harmonic Mirage*: [DOI 10.5281/zenodo.24616991](https://doi.org/10.5281/zenodo.24616991)
  - *Functional Locality in Sparse MoE*: [DOI 10.5281/zenodo.24445840](https://doi.org/10.5281/zenodo.24445840)
  - *Kernel-Level MoE Non-Determinism*: [DOI 10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305)
