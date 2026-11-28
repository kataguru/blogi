---
title: "The Harmonic Mirage: Why a Looped MoE Model's “Free Extra Depth” Vanished Under Temperature Calibration"
description: "Running an extra core loop pass improved raw log-likelihood with Holm-Bonferroni significance — until we calibrated output temperature. Our new Zenodo preprint shows how entropy flattening can manufacture statistically significant illusions."
date: 2026-11-28 06:00:00 +0200
categories: [artificial-intelligence]
lang: en
translation_key: 2026-11-28-harmonic-mirage-looped-moe
permalink: /en/2026/11/28/the-harmonic-mirage-calibration-artifacts-in-looped-moe-transformers/
image: /assets/images/harmonic-mirage-calibration.png
image_alt: "Three-panel measurement chart on Inkling-2-Mini (n=60): uncalibrated NLL favors p=6, whereas temperature calibration and temperature-invariant ranking metrics (Top-1, Top-5, MRR) show no p=6 advantage."
---

*By **Jari Katajisto** (Kataguru Research) · Preprint & Reproduction Bundle (`v1.0.3`): [DOI 10.5281/zenodo.24616991](https://doi.org/10.5281/zenodo.24616991) · Previous Releases: [Systems (`24445305`)](https://kataguru.github.io/blogi/en/2026/11/22/one-env-var-fixes-35-percent-greedy-answer-flips-in-quantized-moe-serving/) · [Methods (`24445840`)](https://kataguru.github.io/blogi/en/2026/11/22/functional-locality-in-sparse-moe-three-falsified-hypotheses/)*

The model looked smarter when we ran its internal reasoning loop twice — and the gain even survived Holm–Bonferroni multiple-comparison correction. Then we calibrated output temperature, and the entire extra-compute advantage collapsed into a statistical tie.

From a systems perspective, recurrent-depth ("looped") transformers carry an appealing promise. A model executes a shared middle block of layers multiple times between a non-recurrent prelude and epilogue. Weight memory stays compact, and harder problems should be able to buy deeper computation purely by running extra passes (`p > p_train`) at inference time.

When Thinking Machines Lab released the open Apache-2.0 **`Inkling-2-Mini`** (`26.4B` Sparse Mixture-of-Experts, MoE: 6 prelude layers, 12 looped core layers, and 6 epilogue layers, trained at fixed depth `p = 3` = 48 effective layers) alongside its variable-loop sibling **`TML-d24-varloop-research`**, we put both directly on our AI-CORE RTX 5090 hardware and swept every pass count `p = 1…12` (`24–156` effective layers).

Our new Zenodo preprint, **[The Harmonic Mirage (`DOI 10.5281/zenodo.24616991`)](https://doi.org/10.5281/zenodo.24616991)**, documents what we measured — and how our own calibration controls overturned our first interpretation.

### 1. The Real Finding: A Damped Period-3 Oscillation

The first observation was not an illusion; it is genuine hidden-state dynamics. Sweeping `Inkling-2-Mini` at core exit `L17` across `p = 1…12` caused out-of-phase passes (`p = 4, 5, 7, 8, 10, 11`) to degrade sharply. Every third pass (`p = 6, 9, 12`), however, returned close to Epilogue alignment: lag-3 cosine recurrence stayed high (`cos(h_p, h_{p−3}) = 0.829–0.947`), while direct alignment to `p = 3` damped steadily (`0.839 → 0.757 → 0.690`) alongside root-mean-square (RMS) norm decay (`4.67 → 3.67 → 3.50 → 3.38`). The checkpoint exhibits a clean **damped Period-3 oscillation**.

Its variable-loop sibling `TML-d24-varloop-research` behaved completely differently. Hidden states contracted monotonically toward a fixed point (`cos(h_p, h_{p−1}) → 0.994`, output KL divergence from `p = 3` below `0.032` for all `p > 3`, max `0.0317`) with zero Period-3 oscillation and no zero-shot NLL gain past `p = 3`.

The epistemic boundary here matters. Because this is an `n = 1` checkpoint contrast whose training data also differs — and because randomly-sampled variable-depth `Huginn-3.5B` (Geiping et al., 2025) still exhibited orbit-like latent trajectories — variable-loop training cannot be declared universally sufficient to suppress oscillations. It remains an open causal hypothesis.

### 2. The Mirage: How Raw NLL Can Fool Even a Multiple-Testing Gate

At first glance, `p = 6` (`84` layers) looked like a genuine zero-shot compute win. On teacher-forced answer negative log-likelihood (`NLL`, lower is better) across 60 probes (`15,535` answer tokens), `p = 6` outperformed the trained depth `p = 3` by `−0.0279` nats in `BF16` (probe-level paired bootstrap `95% CI [−0.0482, −0.0089]`, Family A Holm–Bonferroni `p = 0.0090` across 11 `p ≠ 3` passes) and by `−0.0211` nats on live Blackwell `vLLM NVFP4` kernels (`boot_p = 0.0422`).

Splitting the probes raised the first warning flag. Almost the entire raw effect came from the original 20-probe discovery set (`orig_20`: `−0.0605` BF16, `−0.0450` NVFP4). On the fresh 40-probe confirmatory split (`golden_heldout_40`), the raw delta shrank to noise (`−0.0117` BF16, `−0.0091` NVFP4, `boot_p = 0.463`), and excluding the 8 `cyber_inst` probes reversed the remaining 32-probe NVFP4 mean in favor of `p = 3` (`+0.0107`, `22/32` favor `p = 3`).

The underlying mechanism came straight out of classical neural calibration theory (Guo et al., 2017). Because `p = 3` is **overconfident** on external references (mean entropy `H = 0.499` nats, expected calibration error `ECE = 0.0583`), any perturbation that slightly flattens output probabilities softens penalties on occasional wrong predictions and lowers uncalibrated NLL — even when the model's actual token ranking does not improve.

That is exactly what `p = 6` did: its damped drift raised output entropy by `+14.6%` (`0.499 → 0.572`).

### 3. Temperature Calibration and Ranking Metrics Disassemble the Illusion

We tested this mechanism with two independent controls: temperature-invariant ranking metrics (unaffected by logit scaling) and scalar temperature calibration (`T*`) fitted on a strictly disjoint 40-sample split.

| Configuration (`n = 60`, `15,535` tokens, `BF16`) | Temp `T` | Answer `NLL` ↓ | `Top-1 %` ↑ | `Top-5 %` ↑ | `MRR` ↑ | Entropy `H` | `ECE` ↓ |
|---|---:|---:|---:|---:|---:|---:|---:|
| **`p = 3` (raw)** | 1.000 | 1.0188 | **78.24** | **93.30** | **0.8502** | 0.4994 | 0.0583 |
| `p = 6` (raw) | 1.000 | 0.9909 | 78.11 | 93.04 | 0.8478 | 0.5723 | 0.0472 |
| `p = 9` (raw) | 1.000 | 1.0141 | 77.53 | 92.69 | 0.8435 | 0.6065 | 0.0485 |
| **`p = 3` @ `T_match` (exact `p = 6` entropy)** | **1.093** | **0.9777** | **78.24** | **93.30** | **0.8502** | **0.5723** | **0.0426** |
| **`p = 3` @ `T_3*` (disjoint calibration)** | **1.284** | **0.9300** | **78.24** | **93.30** | **0.8502** | 0.7502 | **0.0150** |
| `p = 6` @ `T_6*` (disjoint calibration) | 1.191 | 0.9388 | 78.11 | 93.04 | 0.8478 | 0.7680 | 0.0148 |
| `p = 9` @ `T_9*` (disjoint calibration) | 1.180 | 0.9670 | 77.53 | 92.69 | 0.8435 | 0.8106 | 0.0172 |

Under symmetric paired bootstrap testing with Holm–Bonferroni correction, the picture is clear:

- **Ranking metrics peak globally at `p = 3`:** Across all 12 passes, `p = 3` achieves the global maximum on every ranking metric (`Top-1 78.24%`, `Top-5 93.30%`, mean reciprocal rank `MRR 0.8502`). `p = 6` is statistically tied (`Top-1 −0.123 pp`, `95% CI [−0.517, +0.257]`), while `p = 9` (`−0.702 pp`) and `p = 12` (`−1.618 pp`) degrade significantly.
- **A single scalar matches or beats raw `p = 6` at 0% extra compute:** Matching `p = 3`'s entropy to `p = 6` via `T_match = 1.093` yields `0.9777` NLL vs. raw `p = 6` `0.9909` (`Δ = +0.0132`, primary bootstrap `p = 0.114`, Family B Holm `0.228` [NS]; secondary sign test `40/60`, Holm `p = 0.027`) without running `1.75×` more layers.
- **After disjoint calibration, there is no statistical evidence of a `p = 6` advantage:** Calibrated `p = 3` (`0.9300`, `ECE = 0.0150`) decisively beats raw `p = 6` (`Δ = +0.0609`, Holm `p < 0.0005`, `50/60`) and numerically edges out calibrated `p = 6` (`0.9388`), with no significant difference on the primary test (`Δ = +0.0087`, `95% CI [−0.0050, +0.0224]`, `boot_p = 0.205`, Family B Holm `0.228`; secondary sign test `40/60`, Holm `p = 0.027`). Calibrated `p = 9` (`0.9670`) is significantly worse (`Holm p = 0.0006`).

Across 64 Chain-of-Thought trajectories, `p = 6` also lowered the point estimate for the thought-ending `<|end_message|>` probability from `70.74%` to `63.80%` (marginal 95% CIs overlap, so we report CoT shifts strictly as point estimates without a significance claim). Crucially, `T*` is strictly an **evaluation-time calibration control**, not a recommended decoding temperature: scaling `T > 1` mechanically lowers probabilities on high-confidence stop tokens as well.

### 4. Practical Hardware Takeaway: 12-Group Hybrid-KV on a Single RTX 5090

Our fourth finding targets single-GPU (`32 GiB` RTX 5090) serving in `vLLM`. `Inkling-2-Mini` registers 12 unified KV-cache groups (6 attention groups and 6 `INKLING_SCONV_SWA` state groups), so 32k-context KV demand scales strictly with layer visits: `p = 6` (`84` visits vs. `48`) raises required KV memory by exactly `1.75×` (`4.81 → 8.43 GiB`).

One subtle trap is `--kv-cache-dtype fp8`: it compresses only the 6 attention groups while leaving all 6 `SCONV` state groups untouched (`64 → 64`), saving just `1.59 GiB` (`8.43 → 6.84 GiB`). What actually unlocks single-GPU headroom is weight precision. The official Blackwell-native `20× NVFP4 + 4× MXFP8` weight layout (`18.24 GiB`) saves `3.55 GiB` over a `12× MXFP8 + 12× NVFP4` hybrid (`21.79 GiB`). That weight savings expands `p = 3` pure-BF16 KV capacity by `1.68×` (`35,519 → 59,766` tokens; `vLLM`-reported 32k max concurrency `1.08× → 1.82×`) and allows even `p = 6` to serve a `32,768`-token context in pure BF16 KV (`8.70 GiB` available).

### 5. Three Controls Worth Adopting in Any Depth-Scaling Audit

This failure mode is not unique to one looped checkpoint. Whenever an evaluation compares architectures, quantizations, or inference depths using raw perplexity or uncalibrated NLL alone, mild smoothing on an overconfident baseline can manufacture Holm-significant gains with zero improvement in token ranking.

Three lightweight controls eliminate that trap:

1. **Always report disjoint-split temperature-calibrated NLL (`T*`)** alongside raw NLL.
2. **Always pair NLL with temperature-invariant ranking metrics (`Top-1`, `Top-5`, `MRR`)** that entropy flattening cannot inflate.
3. **Use symmetric statistical tests with explicitly defined multiple-testing families** — never declare a discovery with one test and refute it with another.

The full 9-page preprint, unmodified raw JSON logs, 5 publication figures, and `reproduce_metrics.py` (which structurally cross-checks every numeric cell in Tables 1–3 against raw JSON logs in under two seconds on CPU) are openly archived on Zenodo:

- **Preprint & Reproduction Suite (`v1.0.3`):** [https://doi.org/10.5281/zenodo.24616991](https://doi.org/10.5281/zenodo.24616991) (`paper.pdf` + `harmonic-mirage-v1.0.3.zip`, CC-BY-4.0 / Apache-2.0)
- **Companion Kataguru Research Publications:** [Systems (`10.5281/zenodo.24445305`)](https://doi.org/10.5281/zenodo.24445305) · [Methods (`10.5281/zenodo.24445840`)](https://doi.org/10.5281/zenodo.24445840)
