---
title: "Functional Locality in Sparse MoE: Three Falsified Hypotheses, a Self-Falsified Law, and Fail-Closed Certificates"
description: "Disjoint expert weights do not guarantee disjoint behavior. We release our modular MoE Methods repository with three hardware-falsified hypotheses, Law 2 self-falsification, candidate Law 7, and machine-enforced fail-closed certificates."
date: 2026-11-22 06:00:00 +0200
categories: [artificial-intelligence]
lang: en
translation_key: 2026-11-22-functional-locality-moe
permalink: /en/2026/11/22/functional-locality-in-sparse-moe-three-falsified-hypotheses/
---

*By **Jari Katajisto** (Kataguru Research) · Code, Report & Certificates: [github.com/kataguru/functional-locality-moe](https://github.com/kataguru/functional-locality-moe) · DOI: [10.5281/zenodo.24445840](https://doi.org/10.5281/zenodo.24445840) · Companion Systems Release: [github.com/kataguru/moe-longcot-nondeterminism](https://github.com/kataguru/moe-longcot-nondeterminism) ([DOI: 10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305), [companion article](https://kataguru.github.io/blogi/en/2026/11/22/one-env-var-fixes-35-percent-greedy-answer-flips-in-quantized-moe-serving/))*

When you try to extend a frozen Sparse Mixture-of-Experts (MoE) model with modular expert "cartridges" instead of retraining the whole network, the first engineering intuition looks clean and reassuring: if cartridge A edits one subset of experts and cartridge B edits a completely separate subset, they should not interfere with each other.

Hardware measurements broke that intuition. **Disjoint parameter support removes weight collision, but it does not guarantee disjoint functional support.** When we combined three cartridges trained on strictly non-overlapping expert IDs (`Coder-12`, `Cyber-4`, and `Testing-QA-4`) into a single `Union-3` model, the router steered testing prompts through the coding cartridge and dragged `Testing-QA-4` retention down to `61.46%` — with zero shared weights.

Today's Methods release, **[kataguru/functional-locality-moe](https://github.com/kataguru/functional-locality-moe)** ([DOI: 10.5281/zenodo.24445840](https://doi.org/10.5281/zenodo.24445840)), publishes our full methodology, three-architecture open reproduction, and — most importantly — **what failed**. Across five external audit rounds, three plausible competing hypotheses and one of our own predictive laws were empirically falsified on hardware.

### 1. Three Plausible Hypotheses That Failed on Hardware

In systems research, the sharpest clarity comes when a neat theory hits real silicon and snaps. During our audit rounds, we tested three reasonable alternative explanations, and all three failed:

- **Hidden-state Grassmann subspace overlap (Law 7 alternative):** The hypothesis was that cross-cartridge interference comes from geometric overlap between hidden-state subspaces. The measurement went in the **opposite direction**: the failing pair had *smaller* subspace overlap than a passing pair (`0.2015 < 0.2292`). Interference came from router mass dominance, not subspace alignment.
- **Pure binary early-layer flag `1[L00–L05 open]` (Law 2 alternative):** Once early-layer (`L00–L05`) fragility became clear, an obvious question followed: is a simple yes/no flag ("are early layers unfrozen?") enough to predict off-domain drift? No. Across full 11-cartridge Leave-One-Cartridge-Out validation (`LOCO-11`, `44` pairs), the binary flag **failed completely** (`R² = -0.1231`, `TP = 0/5`, `FN = 5/5`, `perm_p = 0.3978`) because `7/11` cartridges left `L00–L05` open yet `5/7` stayed safe. What mattered was continuous localized update exposure, not a binary toggle.
- **Continuous batching or `TP=2` AllReduce as the sole cause of greedy flips:** Our initial suspicion for long-CoT non-determinism pointed at continuous batching and multi-GPU `TP=2` reductions. Stripping both away (`TP=1`, `batch=1`, `--enforce-eager`) still flipped **`15/30` (`50%`)** GPQA answers under identical weights. The real root cause turned out to be `vLLM`'s Marlin MoE kernel ([`vllm#52525`](https://github.com/vllm-project/vllm/issues/52525#issuecomment-7082387518)), documented in our companion [Systems release](https://github.com/kataguru/moe-longcot-nondeterminism) ([DOI: 10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305)).

### 2. Self-Falsifying Our Own Law 2: Unweighted Product vs. Continuous Early-Layer Exposure

We applied the same standard to our own formula. Our synthetic-T1 unweighted Locality Product `sum(p_touch · relRMS²)` fit simulation cleanly (`T1 R² = 0.982–0.993`), but when tested out-of-sample on 11 real 32B-MoE cartridges (`LOCO-11`, `44` pairs: `5` drift pairs `> +0.003` nats and `39` safe pairs), **our own predictor collapsed** (`R² = -0.1003`, `FN = 4/5`). Naive weight norm `||ΔW||²` fared even worse (`R² = -0.1347`, `FN = 5/5`).

Restricting continuous exposure to the shared language-and-syntax hub in layers `L00–L05` (`L05_continuous_only`) lifted out-of-sample performance to **`LOCO-11 R² = +0.5787`**, **`MAE = 0.00150` nats**, **`TP = 5/5`**, **`FN = 0/5`**, and **`TN = 36/39`**.

We report two strict statistical disclosures surfaced during final review:

- **NNLS zeroing is a constraint clamp, not an unconstrained zero (C1):** Non-negative least squares set the deep-layer weight (`L06–L39`) to zero. In unconstrained two-variable OLS, however, `w_L639` is negative: `-0.00792` (`95% CI [-0.01653, +0.00069]`, clamped targets, not significant) and `-0.03891` (`95% CI [-0.04917, -0.02865]`, raw targets, significant). The model also slightly overpredicts safe-cartridge drift (`+0.00094` vs. clamped zero, `+0.00336` vs. raw).
- **Exact finite-population permutations and the `n_bad = 2` boundary (C2):** All `5` positive drift pairs come from **two** early-layer `Cyber-4` cartridges (a single failure mode). Alongside Monte Carlo checks, we computed exact finite-population enumerations: **`p = 5/990 = 0.00505`** for continuous 4-domain outcome vectors (floor `1/990`), **`p = 1/110 = 0.00909`** for ordered bad pairs, and **`p = 1/55 = 0.01818`** for unordered binary pairs `C(11, 2)` (exact mathematical floor). The signal is real, yet broader failure modes are required before declaring a universal law.

### 3. Necessary ≠ Sufficient — and Candidate Law 7 (`6/6` Ordered Pairs)

Our experiments established four **necessary** conditions for functionally local MoE cartridge training: disjoint expert IDs (`M[i][j] = 0%`, `order_variance = 0%`, `recal = 0 s`), freezing early hub layers `L00–L05` (**Law 5**, confirmed by a matched `34/40`-capacity control where freezing `L34–L39` failed), `FP32` master weights (`autocast(bf16) + AdamW8bit`, **C-006**), and low-NLL known-capability anchoring.

Those four conditions are **not sufficient**: `2/4` cartridges (`Testing-QA-4` in union composition and `Estonian-4` under 2-epoch overfitting) still failed under the exact same rules. Measuring deep-layer (`L06–L39`) cross-cartridge router mass across all **`6/6` ordered pairs** in `Union-3` surfaced **Candidate Law 7** (*disjoint parameter support ≠ disjoint functional support*): a cartridge retains its function in union when no foreign cartridge exceeds its own relative router mass on its evaluation domain (`max_j ρ(j → i) < 1.0`).

| Cartridge (`Union-3`, `L06–L39`, Disjoint Experts) | Max Foreign Relative Mass `max_j ρ(j → i)` | Union Retention | P6 Gate Verdict |
|---|---:|---:|---|
| **`Coder-12`** | `0.1611×` (`< 1.0`) | **`98.11%`** | **PASS** |
| **`Cyber-4`** | `0.6014×` (`< 1.0`) | **`110.72%`** | **PASS** |
| **`Testing-QA-4`** | **`1.8723×` (`> 1.0`, dominated by `Coder-12`)** | **`61.46%`** | **FAIL P6** |

We label this explicitly as a **candidate condition**: it cleanly resolves `3` domains (`6/6` ordered pairs), and awaits broader domain replication.

### 4. Open Three-Architecture Verification (`./reproduce.sh`)

So that our core laws do not rest on a private 32B substrate alone, we reproduced the structural mechanics on two fully public Apache-2.0 architectures (`allenai/OLMoE-1B-7B-0125-Instruct`, reproducible in ~16 minutes on a single RTX 5090 in BF16, and `Qwen/Qwen3.5-35B-A3B-Base`).

| Structural Law / Test | `OLMoE-1B-7B` (Public, `64E, top-8, 16L`) | `Qwen3.5-35B-A3B-Base` (Public, `256E, top-8, 40L`) | Private `32B-A4B` (`232E, top-10, 40L`) |
|---|---|---|---|
| **Law 6: Raw Top-k Jaccard breaks** | `eps=0.01` → **L15 `J = 0.9792`** | `eps=0.005` → **L35 `J = 0.9050`** | `0.08%` no-op → **L21 `J = 0.9301`** |
| **Law 1: Evacuation (`rank1`, `α = 0.00`)** | `code +0.03374`, `stem +0.03348` | `code +0.00533`, `stem +0.00070` | `noncode +0.00871` (vs. `rank10`: `-0.00169`) |
| **Law 1: FP64 neutral `u` (`α = 1.00`)** | Cuts shock **`10.9×`** (`stem +0.00375`) | Cuts shock **`186×`** (`code +0.000139`) | Cuts shock **`39×`** (`noncode +0.00086`) |
| **Law 1: `u`-row `BF16` vs. `FP32`** | `BF16` eats **`93.7%`** of `+0.003` budget (`0.00281`) | `FP64 max_std = 0.00084` | **Router `u` rows must stay `FP32` (`1.3 MB`)** |
| **C-006: `BF16` vs. `FP32 + 8-bit`** | `bf16` stalled (`1.07%`) vs. `fp32_8bit` (`1.80%`) | *(inference-only)* | `fp32_8bit == fp32` to 6 decimals |

Law 1 uncovered a practical serving trap as well: while an `FP64`-solved neutral router direction `u` cuts new-expert insertion shock by one to two orders of magnitude, simply casting `u` to `BF16` burns **`93.7%`** of the entire `+0.003`-nat safety budget (`bias_err = 0.00281`). Router `u` rows must remain in **`FP32`** during serving — a memory overhead of just `1.3 MB`.

### 5. Machine-Enforced Fail-Closed Certificates (7 Mutation Tests)

When evaluation discipline relies on prose reminders, subtle regressions slip through. We ship a valid **JSON Schema Draft 2020-12 (`v1.4`)** certificate specification (`certificates/certificate.schema.json`) and validator (`validate_certificate.py`) designed to reject incomplete or contradictory runs automatically (*fail-closed*).

The gate blocked **`4/4` defective cartridges** and admitted **`3/3` valid ones** (`0/7` false-safe; `95%` Clopper-Pearson upper bound `34.8%`). Running `./reproduce.sh --verify` executes 7 deliberately corrupted mutation tests on CPU to verify that:

1. `carries_neutral_u: true` **mechanically requires** `engine.router_dtype == "float32"` (`bfloat16` is rejected).
2. `P2` (raw Top-k Jaccard) is **forbidden** inside pass/fail gates (demoted to diagnostics).
3. On `n_a_single_forward` runs, a hardcoded `flip_rate: 0.0` is rejected (`null` required), whereas on `base_substrate` / `candidate` runs, `null` is rejected (measured number required).
4. A `CERTIFIED_PASS` verdict paired with any non-empty `failed_gates` fails semantic validation.

### 6. Open Confirmatory Gates — What We Do Not Yet Claim

Clear engineering means drawing the exact boundary of current evidence. Five gates remain explicitly open in this release:

- **Multiple comparisons on behavioral benchmarks (Blocker B):** Restricting paired McNemar to items where `Base Seed-1 == Base Seed-2` removes single-seed selection bias — and weakens `LCB-Medium` from `p = 0.00781` to `p = 0.03125` (`b = 6, c = 0`, `45/52` stable items). Across all `6 benchmarks × 2 candidates = 12` tests, **no benchmark survives family-wise correction** (`p_min = 0.03125 > 0.00417`). `LCB-Medium` is therefore marked post-hoc primary, and a fresh-split confirmatory holdout (`EXP-0017`) is required before claiming a confirmatory coding gain.
- **Law 2 failure-mode breadth:** All `5` positive drift pairs come from `n_bad = 2` early-layer cartridges.
- **Candidate Law 7:** `6/6` ordered pairs across `3` domains — broader domain validation is pending.
- **Law 5 domain boundary (`R4 OPEN 2/3`):** Our Estonian cartridge (`771` rows × 2 epochs) overfit at every layer boundary; a 1-epoch control (`EXP-0013b`) is required to separate data confounding from the layer hypothesis.
- **LR-schedule production conflict:** Our `240`-run synthetic sweep (`EXP-0016-T1`) showed that on 1-epoch unique data, constant LR outperforms cosine by `1.32×` in mean learning (and ranked `WSD` below constant LR). Because production currently uses `WSD`, we hold off changing the recipe until real-LLM confirmation on `OLMoE-1B-7B` (`EXP-0016-T3`).

### Reproduction & References

You can run the CPU self-check (all 7 fail-closed mutation tests + exact McNemar/Clopper-Pearson unit tests) in one second with zero GPU and zero model downloads:

```bash
git clone https://github.com/kataguru/functional-locality-moe.git
cd functional-locality-moe
./reproduce.sh --verify
```

- **Methods Release (`v1.0.1`):** [github.com/kataguru/functional-locality-moe](https://github.com/kataguru/functional-locality-moe) · **Zenodo DOI:** [10.5281/zenodo.24445840](https://doi.org/10.5281/zenodo.24445840)
- **Companion Systems Release (`v1.0.1`):** [github.com/kataguru/moe-longcot-nondeterminism](https://github.com/kataguru/moe-longcot-nondeterminism) · **Zenodo DOI:** [10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305) · **Upstream:** [vllm#52525](https://github.com/vllm-project/vllm/issues/52525#issuecomment-7082387518)
- **IP Boundary:** Proprietary weights, cartridges, expert-ID manifests, and training recipes are strictly excluded (`NOTICE-weights.md`). All open code is Apache-2.0 and reports are CC-BY-4.0.
