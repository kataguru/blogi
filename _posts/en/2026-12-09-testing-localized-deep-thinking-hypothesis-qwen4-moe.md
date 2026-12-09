---
title: "Testing the Localized Deep-Thinking Hypothesis in Qwen4-35B-A3B: Preregistered Refutations (E1–E5) and a Dose-Matching Failure Mode"
description: "We published our preregistered EXP-0022 v1.2 causal study on stock Qwen4-35B-A3B (Zenodo Concept DOI 10.5281/zenodo.24967282, v1.0.1: 10.5281/zenodo.24967532): all 5/5 primary endpoints met their REFUTED CI bounds in native BF16, and E4/E5 expose an exact Equal-L1 dose-matching failure mode in hyper-sparse MoEs."
date: 2026-12-09 03:45:00 +0200
categories: [artificial-intelligence]
lang: en
translation_key: qwen4-deep-thinking-geometry-exp0022
permalink: /en/2026/12/09/testing-localized-deep-thinking-hypothesis-qwen4-moe/
image: /assets/images/qwen4-exp0022-e1-e2-refutation.png
image_alt: "EXP-0022 v1.2 confirmatory results: (A) E1 token-identical transplant leaves Q1 activation 98.6% intact outside the closing think delimiter (p = 0.5528); (B) E2 think-only ablation of 31 Q1 experts shows no answer-NLL bottleneck (p = 0.955)."
---

*By **Jari Katajisto** (Kataguru Research) · Preprint & Reproduction Bundle (Concept DOI, all versions): [DOI 10.5281/zenodo.24967282](https://doi.org/10.5281/zenodo.24967282) *(latest `v1.0.1`: [`10.5281/zenodo.24967532`](https://doi.org/10.5281/zenodo.24967532))* · Companion Series: [Qwen4 Selective Uncensoring `v1.1.0` (`24964375`)](https://doi.org/10.5281/zenodo.24964375) · [Kataguru-ATLAS (`24797433`)](https://doi.org/10.5281/zenodo.24797433) · [Harmonic Mirage (`24616991`)](https://doi.org/10.5281/zenodo.24616991) · [Functional Locality (`24445840`)](https://doi.org/10.5281/zenodo.24445840) · [Marlin MoE (`24445305`)](https://doi.org/10.5281/zenodo.24445305)*

When profiling routing inside an explicit chain-of-thought sparse Mixture-of-Experts model (`<think>...</think>`), a striking pattern appears immediately: a compact set of *think-phase-selective* experts (`Q1`) fires at sharply elevated rates inside thinking blocks across unrelated domains—coding, STEM, humanities, and Finnish morphology.

Routing enrichment alone is correlational. We have now published our preregistered, DigiCert RFC 3161–timestamped causal audit **`Testing the Localized Deep-Thinking Hypothesis in Sparse Mixture-of-Experts: Preregistered Refutations (E1–E5) and a Dose-Matching Failure Mode in Qwen4-35B-A3B`** (`EXP-0022 v1.2`, Zenodo Concept DOI [`10.5281/zenodo.24967282`](https://doi.org/10.5281/zenodo.24967282), `v1.0.1`: [`10.5281/zenodo.24967532`](https://doi.org/10.5281/zenodo.24967532)).

**All five primary confirmatory endpoints (`5/5`) met their preregistered `REFUTED` CI bounds (Holm-adjusted `p = 1.0`).** Careful analysis separates three distinct outcomes: two clean refutations (`E1`, `E2`), one strictly exploratory directional signal (`E3`), and a methodological dose-matching failure mode (`E4`, `E5`).

## 1. Protocol: Cluster-Disjoint Evaluation and Exact Native `BF16`

All measurements used stock, unmodified `Qwen/Qwen4-35B-A3B` (`40` hybrid `30 GDN + 10 QSA` layers, `256` experts/layer = `10,240` routed experts, `top-8`, 4-stream `GR` bus, and `20.48B` `L01 PLE` n-gram table):

- **Cluster-disjoint battery (`955` decontaminated probes):** `Split A` (`442` probes, `135` clusters) exclusively for expert discovery; strictly disjoint `Split B` (`513` probes, `175` clusters) exclusively for evaluation (`2,523,076` Pass A routed-expert tokens, `0` errors) plus `60` paired Finnish/English probes.
- **Native `BF16` causal scoring (`batch size = 1`):** All five interventions (`E1–E5`) ran in native `BF16` (`0%` NVFP4/FP8) with deterministic non-atomic reduction (`Gate 2` empty-mask max logit diff `= 0.0`, `cos = 1.0`) and exact 4-stream `H_6` boundary-state caching (`max abs NLL diff = 0.00000000`).
- **Preregistered terminology discipline:** Because `E1` and `E2` did not pass, we label `Q1` strictly **"think-phase-selective"** rather than "metacognitive" throughout.

### Confirmatory Summary (`Split B`, `n = 80` per arm, Native `BF16`)

| Arm | Held-Out `Split B` Scope | Primary Estimand (`95%` Cluster CI) | Control Med (`R`) | Dose `α_tgt` vs. `α_ctrl` (`L2 ctrl/tgt`) | `p` (Holm) | Verdict |
| :---: | :--- | :--- | ---: | :--- | :---: | :---: |
| **E1** | Transplant (`k = 32`, `27,110` tok) | `Δ_trans = +0.0141` (`[+0.0093, +0.0239]`) | `+0.0150` (`9,999`) | Routing | `0.5528` (`1.0`) | **REFUTED** |
| **E2** | Think-only → ans (`≤ 1,536` cap, `k = 31`) | `ΔB(Q1) = −0.00065` · `Q1−Q2 = −0.00189` (`[−0.00431, +0.00061]`) | `+0.00070` (`199`) | `80.0%` vs. `75.4%` (`0.983×`) | `0.955` (`1.0`) | **REFUTED** |
| **E3** | Close Gate `</think>` (`k = 32`) | Boost `+0.01434` · Abl `+0.01797` | Boost `−0.00608` · Abl `+0.01137` (`199`) | `17.7%` vs. `76.1%` (`3.456×`) | `0.005 / 0.21` (`1.0`) | **REFUTED** |
| **E4** | Kotus vs. FI Prose (`k = 32`) | `on = −0.00055` · `tgt−ctrl [−0.0058, +0.0001]` | `+0.00217` (`199`) | `2.21%` vs. `71.9%` (`18.66×`) | `0.995` (`1.0`) | **REFUTED**\* |
| **E5** | Code Algo vs. EN (`k = 32`) | `on = −0.00264` · `tgt−ctrl [−0.0063, +0.0000]` | `+0.00048` (`199`) | `3.15%` vs. `75.1%` (`18.70×`) | `0.925` (`1.0`) | **REFUTED**\* |

*\*`E4` and `E5` met their preregistered `REFUTED` CI bounds, but Equal-L1 dose compression (`α_tgt = 2.2%–3.2%`) left little sensitivity; they establish neither presence nor absence of domain specialization.*

## 2. `E1` & `E2`: Text Drives Routing, Not Delimiters or a Compact `Q1` Bottleneck

- **`E1` (Token-Identical Transplant, `27,110` tokens):** Moving identical reasoning text outside the closing delimiter (`<think>T</think>A` → `<think></think>TA`) left `Q1` routing **`98.6%` intact** (`Δ_trans = +0.0141` nats vs. `9,999` usage-matched controls `+0.0150`, `p = 0.5528`). `Q1` activation is driven by the text itself, not the delimiter tag.
- **`E2` (Think-Only Ablation → Untouched Answer, `≤ 1,536` cap, median `946`):** Same-family swapped-donor controls confirmed that the model's own reasoning trace genuinely improves answer NLL (`B_base = +0.2917` nats, `95% CI [+0.2423, +0.3454]`). Yet `80%` think-only ablation of `31` `Q1` experts (diagonal `L2 = 0.983×`) yielded `ΔB(Q1) = −0.00065` vs. controls `+0.00070` and `Q2` `+0.00124` (`p = 0.955`).
- **Explicit scope boundary:** Because `norm_topk_prob = True` sums top-8 gates to `1.0` per layer, the intervention removed only **`1.05%`** of `L06–L35` routed gate mass while keeping the reasoning text visible, and covered traces `≤ 1,536` tokens (`20.0%` of Stage 0 pilot traces). This null refutes a compact `31`-expert bottleneck in those traces, without proving that reasoning is distributed.

## 3. `E3`: Exploratory Directional Signal in the Closing Think Gate

![E3 bidirectional close-gate results](/blogi/assets/images/qwen4-exp0022-e3-close-gate.png)

The preregistered conjunction endpoint (`Boost ∧ Ablate`, `k = 32`) met its `REFUTED` bound (`p_ablate = 0.21`, both `95%` CI upper bounds `< 0.05`). In the boost arm (`+17.7%`), close-gate experts raised `log P(</think>)` by **`+0.01434` nats** (`95% CI [+0.0030, +0.0257]`) vs. control median `−0.00608` (`p_boost = 0.005`, rank `#1/200`). Under our diagonal curvature heuristic, however, the **`3.456×` larger control `L2` dose** pushes control `log P` downward and **favors the target in the boost arm**—making `p_boost = 0.005` strictly exploratory.

## 4. Core Methodological Finding (`E4`, `E5`): A Dose-Matching Failure Mode

![Equal-L1 dose-matching failure mode across E2-E5](/blogi/assets/images/qwen4-exp0022-dose-matching-failure.png)

The study's most transferable methodological lesson comes from **why** `E4` (Finnish Kotus morphology) and `E5` (algorithmic code) lost power:

In a hyper-sparse `256`-expert MoE where selected target experts carry `24–33×` more scored-token gate mass `M₁(S)` than non-excluded control sets `M₁(C)`, enforcing **Equal-L1 matching** (`α_tgt · M₁(S) = α_ctrl · M₁(C) = D*`) compresses target ablation to just **`α_tgt = 2.21%`** (`E4`) and **`3.15%`** (`E5`) while driving controls to `71.9%–75.1%`. By an exact algebraic identity, the diagonal `L2` energy ratio inflates to:

> **Exact Diagonal L₂ Identity:**  
> `L₂(C) / L₂(S) = κ · ḡ(C) / ḡ(S) = 18.66× (E4)` and `18.70× (E5)` *(where `κ = α_ctrl / α_tgt` and `ḡ(X) = M₂(X) / M₁(X)`)*

At descriptive `80%` ablation, on-minus-off damage was large (**`+0.466` nats** on Kotus, **`+0.275` nats** on algorithmic code), but because experts were selected for on-target firing (`7.32×` and `20.62×` Split B slot exposure), `80%` ablation cannot separate functional specialization from routing exposure. Because Equal-L2 matching and fixed-`α` DiD carry confounds of their own, **paired `±α` designs**—comparing the odd part `(ΔNLL_ablate − ΔNLL_boost)/2`, which cancels symmetric even-order curvature—emerge as a candidate methodology for future MoE causal studies.

## 5. Non-Confirmatory Secondary & Architectural Observations (`S2`, `S3`, `A1`, `A2`)

- **`S2` (Paired FI/EN thinking):** Conservatively marked **NOT TESTABLE** (`21` probes with `≥ 50` FI tokens total, below the `≥ 20`/half rule).
- **`S3` & `A1` (Measurement reliability):** Split A ↔ Split B log-lift reliability averaged **`r = 0.8685`** (median `0.9046`); native `BF16` routing frequency correlated with true output energy `g_e · ‖y_e‖₂` at mean **`r = 0.9178`** (`0.84–0.98` across `L06–L32`, `0.4758` at `L39`).
- **`A2` (`L01 PLE` 20.48B table, `n = 12`/domain):** Zeroing `PLE` (`PLE = 0`) damaged all four domains similarly (`+1.02` to `+1.40` nats), whereas token-order-preserving `PLE` shuffling caused `4.2–5.2×` smaller damage on algorithmic code (`+0.0806`) than on natural-language prose (`+0.3389` to `+0.4222`).

---

### Publication, Timestamp & Reproducibility
- **Zenodo Preprint & Reproduction Bundle (Concept DOI, all versions):** [DOI 10.5281/zenodo.24967282](https://doi.org/10.5281/zenodo.24967282) *(latest `v1.0.1`: [`10.5281/zenodo.24967532`](https://doi.org/10.5281/zenodo.24967532))*
- **Preregistration RFC 3161 Timestamp:** DigiCert `2026-12-07 21:25:39 GMT`, Git commit `b896e4d53ff8422834264643e9809ad8dbdc3686` (`Pass A` began `2h 40m` after timestamping).
- **Previous releases in this series:**
  - *Qwen4-35B-A3B Selective Uncensoring (`v1.1.0`)*: [DOI 10.5281/zenodo.24964375](https://doi.org/10.5281/zenodo.24964375) (Concept [`10.5281/zenodo.24850888`](https://doi.org/10.5281/zenodo.24850888))
  - *Kataguru-ATLAS v2.1.0*: [DOI 10.5281/zenodo.24797433](https://doi.org/10.5281/zenodo.24797433)
  - *The Harmonic Mirage*: [DOI 10.5281/zenodo.24616991](https://doi.org/10.5281/zenodo.24616991)
  - *Functional Locality in Sparse MoE*: [DOI 10.5281/zenodo.24445840](https://doi.org/10.5281/zenodo.24445840)
  - *Kernel-Level MoE Non-Determinism*: [DOI 10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305)
