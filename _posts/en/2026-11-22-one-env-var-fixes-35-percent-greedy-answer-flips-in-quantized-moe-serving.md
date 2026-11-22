---
title: "One Env Var Fixes 35% Greedy Answer Flips in Quantized MoE Serving — and Why vllm#52525 Is Not Quality-Neutral on Long-CoT Benchmarks"
description: "We independently reproduced the known vLLM Marlin MoE non-determinism (vllm#52525) on RTX 5090 (sm_120), refuted the quality-neutral assumption on long-CoT GPQA-Diamond, and verified both VLLM_BATCH_INVARIANT=1 and PR #52532 restore 20/20 bit-exact repeatability."
date: 2026-11-22 18:00:00 +0200
categories: [artificial-intelligence]
lang: en
translation_key: 2026-11-22-moe-longcot-nondeterminism
permalink: /en/2026/11/22/one-env-var-fixes-35-percent-greedy-answer-flips-in-quantized-moe-serving/
---

*By **Jari Katajisto** (Kataguru Research) · Code & Data: [github.com/kataguru/moe-longcot-nondeterminism](https://github.com/kataguru/moe-longcot-nondeterminism) · DOI: [10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305) · Upstream Thread: [vllm#52525](https://github.com/vllm-project/vllm/issues/52525#issuecomment-7082387518)*

If you serve **AWQ / GPTQ weight-only quantized Sparse MoE models** on `vLLM` (`0.29.0`) and assume `temperature=0.0`, `TP=1`, `batch=1`, `--enforce-eager`, and `--no-enable-prefix-caching` make greedy decoding deterministic: **it does not.**

On public **`dark-side-of-the-code/Qwen3-Coder-30B-A3B-Instruct-AWQ`** (`128E, top_k=8, 48L`, RTX 5090 `sm_120`), repeating 20 hard long-CoT GPQA-Diamond questions back-to-back at strict `batch=1, temp=0.0` produced:

| Serving Mode (Identical AWQ Weights, `sm_120`, `vLLM 0.29.0`) | MoE Backend | Token #0 Top-5 (5 Runs) | 512-Tok Exact | GPQA 20-Item Exact Match | A/B/C/D Answer Flips | Throughput (`batch=1` eager) |
|---|---|---:|---:|---:|---:|---:|
| **Default (`VLLM_BATCH_INVARIANT=0`)** | `MarlinExperts` | `0 / 4` | `0 / 2` | **`0 / 20` (`0.0%`)** | **`7 / 20` (`35.0%`)** | `142.0 chars/s` (`852.9 s`) |
| **`VLLM_BATCH_INVARIANT=1` (works TODAY!)** | **`TritonWNA16Experts`** | **`5 / 5` (`100%`)** | **`3 / 3` (`100%`)** | **`20 / 20` (`100.0%`)** | **`0 / 20` (`0.0%`)** | `124.8 chars/s` (`939.8 s`, `+10.2%` time) |
| **Open PR `#52532` (`MarlinExperts` canonicalized)** | **`MarlinExperts` + `#52532`** | **`5 / 5` (`100%`)** | **`3 / 3` (`100%`)** | **`20 / 20` (`100.0%`)** | **`0 / 20` (`0.0%`)** | `129.5 chars/s` (`945.3 s`) |

**Immediate actionable fix today (zero code changes):** set **`VLLM_BATCH_INVARIANT=1`** when serving AWQ/GPTQ MoEs for evaluation or deterministic automation. On `vLLM 0.29.0`, this automatically switches only the MoE backend from `MarlinExperts` to `TritonWNA16Experts` (keeping `MarlinLinearKernel` and `FLASH_ATTN`), flipping exact match from **`0/20 → 20/20` (`0` flips, up to `7,067` characters)**.

### 1. Credit Where Due: The Kernel Root Cause Is Already in `vllm#52525`

We did **not** discover the kernel bug — we independently ran into it while auditing MoE benchmark variance and then traced it to upstream **`vllm-project/vllm#52525`** (*"Marlin MoE output depends on equivalent within-expert token ordering"*, opened Aug 2026, with two open fix PRs **`#52532`** and **`#48032`**).

As documented in `#52525`:
- `moe_align_block_size` uses CUDA `atomicAdd` when `E > 64 || numel >= 1024`, assigning tokens in non-deterministic order within each expert's aligned `M`-blocks.
- Marlin's stream-K tail-CTA k-loop cut depends on physical block position, creating small `0.25–1 BF16 ULP` per-layer differences even when `VLLM_MARLIN_USE_ATOMIC_ADD=False` (the default).
- Upstream reporters verified this on `sm_80` (A100), `sm_90` (H20), and `sm_121` (GB10).

**What upstream did NOT see:** Upstream accuracy checks on **short-output benchmarks (`GSM8K`, `IFEval`)** concluded *"accuracy is unaffected ... within noise either way"*. Our data shows that conclusion **does not hold for long-CoT multi-step reasoning**.

### 2. Why Long-CoT Reasoning Amplifies `1 ULP` into `35–45%` Answer Flips

In a full `GPQA-Diamond` (`N = 198`) evaluation on identical `NVFP4`-Marlin MoE weights (`w=16, temp=0.0`, private-substrate corroboration), repeating the exact same checkpoint flipped **`44 / 198` (`22.2%`) A/B/C/D answers** (`±2.78 pp` run-to-run score swing).

We drew `30` (and `20`) questions from those `44` flipping items (*explicit selection-bias disclosure: these percentages reflect the maximal-instability subset, NOT population-wide rates*) and systematically eliminated every competing explanation:

1. **Not continuous batching, not `TP=2` AllReduce, not CUDAGraphs (`2 × 2` factorial, private `NVFP4`-Marlin MoE, `batch=1, temp=0.0`):**
   - `TP=2, CUDAGraphs ON`: `2/30` exact, `11/30` (`36.7%`) letter flips.
   - `TP=2, --enforce-eager`: `0/30` exact, `20/30` (`66.7%`) letter flips.
   - `TP=1, CUDAGraphs ON`: `2/30` exact, `14/30` (`46.7%`) letter flips.
   - **`TP=1, --enforce-eager`**: **`1/30` exact, `15/30` (`50.0%`) letter flips**.
2. **Not prefix caching, not Dense NVFP4, not Triton BF16/FP8 MoE (`TP=1, batch=1, temp=0.0, --enforce-eager, --no-enable-prefix-caching`):**
   - `Dense-27B-NVFP4` (`FlashInferCutlass`, private): **`13/13` completed pairs (`100%` bit-exact**, up to `26,203` chars).
   - `allenai/OLMoE-1B-7B` (`BF16`, `TritonExperts`, public): **`20/20` (`100%` bit-exact)**.
   - `allenai/OLMoE-1B-7B` (`FP8`, `TritonExperts`, public): **`20/20` (`100%` bit-exact)**.
   - **`Qwen3-Coder-30B-A3B-Instruct-AWQ` (`MarlinExperts`, public)**: **`0/20` exact, `7/20` (`35%`) letter flips** (median first divergence word `34.0`, earliest word `1` / char `3`).
   - **`Qwen3-Coder-30B-A3B-Instruct-AWQ` + `VLLM_BATCH_INVARIANT=1` (`TritonWNA16Experts`, public)**: **`20/20` (`100%` bit-exact, `0` flips)**.

*(Scope tested: `AWQ W4A16` Marlin MoE and `NVFP4`-Marlin MoE tested here; `GPTQ int4` known upstream; `MXFP4`-Marlin untested here.)*

#### Selection-Bias-Free Proof on a Fresh Prompt

Sending 5 identical single-request prefills (`--generation-config vllm, top_k=-1, top_p=1.0, temp=0.0`) of a standard textbook chemistry question (`[Fe(H2O)6]3+` and `[Mn(H2O)6]2+`) to public `Qwen3-Coder-30B-A3B-Instruct-AWQ`:
- Under default **`MarlinExperts`**: the `top-1` greedy argmax at Token #0 (`'I'`) did **not** change (`0/4`), because its margin over rank-2 (`'Let'`) was ~9–10 nats. However, **all 5 top-5 logprob vectors differed on Token #0** (`'Let'` swung `-10.00005` to `-9.000132`, a `1.000`-nat logprob swing), and downstream greedy completions diverged at **char 288 (word 45)** and **char 341 (word 53)** — where Run 3 hallucinated **`"Valence electrons: 5d⁵"`** instead of **`"3d⁵"`**.
- Under **`VLLM_BATCH_INVARIANT=1`** AND under **PR `#52532` (`MarlinExperts`)**: **`5/5` Token #0 top-5 logprobs were bit-identical** and **`3/3` 512-token completions were `100%` bit-identical**.

### 3. Why Sparse MoE Amplifies `1 ULP` More Than Dense Models: Law 6 (`#k/#k+1` Router Boundaries)

In a Sparse MoE with hard `Top-k` routing, any token whose `#k`-th and `#(k+1)`-th router logits lie within `O(ULP)` undergoes a **discrete expert swap** — a macroscopic hidden-state jump that cascades through deeper layers.

We independently verified this **Law 6 boundary cascade** in deterministic single-forward BF16 PyTorch probes across three Sparse MoE architectures (perturbing only 1 expert in Layer 0):

| Architecture | Layer-0 Perturbation | Mean Output NLL Δ | Deep-Layer `Top-k` Jaccard |
|---|---|---:|---:|
| `allenai/OLMoE-1B-7B` (`64E, top-8, 16L`, public) | 1 expert, `eps = 0.01` | `+0.0023 nats` | **L15 `J = 0.9792`** |
| `Qwen/Qwen3.5-35B-A3B-Base` (`256E, top-8, 40L`, public) | 1 expert, `eps = 0.005` | `+0.00012 nats` | **L35 `J = 0.9050`** |
| `32B-A4B-MoE` (`232E, top-10, 40L`, private) | `0.08%`-touch no-op | `+0.00015 nats` | **L21 `J = 0.9301`** |

Notice why small mean-NLL deltas (`+0.00012..+0.0023`) and large behavioral flip rates are **not contradictory**: mean NLL averages over thousands of high-confidence tokens, whereas individual near-tie reasoning tokens sit on a knife-edge where `1 ULP` triggers a cascade across 40–48 MoE layers.

### 4. `sm_120` (RTX 5090) Kernel & End-to-End Verification of PR `#52532`

Using a standalone `0.68 s` `sm_120` script (zero model downloads; `E=128, M=256, K=2048, N=768, top_k=8`, `VLLM_MARLIN_USE_ATOMIC_ADD=False`, `ref_gemm1_abs_max = 12.75`, `ref_layer_abs_max = 11.50`, exact row-max BF16 ULP = `0.0625`):
- **Unpatched `LIVE` `moe_align_block_size`:** `sorted_token_ids` `20/20`, `GEMM1` `20/20`, full `LAYER_OUT` **`20/20`** (`max_abs = 0.015625–0.03125` = `0.25–0.50` BF16 ULP at row-max / `1` ULP at `[4, 8)` scale).
- **PR `#52532` (`_canonicalize_marlin_moe_token_order`, verbatim) on `sm_120`:** **`0/20` (`max_abs = 0.0`)** across all `bs_m ∈ {8, 16, 32, 64}`! Zero-sync CUDA Events (`100` repeats): `+63.6–97.3 µs/layer` on `M=256` prefill (`~3.8 ms` per 48-layer prefill) and **`0 µs` on single-token decode (`M=1`)**.
- **End-to-end live `vllm serve` with `MarlinExperts` + PR `#52532`:** **`20/20` (`100%`) bit-exact GPQA completions** (`0/20` flips, up to `6,079` chars) + **`5/5` bit-exact Token #0**.

### 5. Practical Evaluation Protocol for Quantized MoEs

1. **For deterministic AWQ/GPTQ MoE serving today:** set `VLLM_BATCH_INVARIANT=1` (until `#52532` / `#48032` merge) or serve `Triton` `FP8`/`BF16` MoE.
2. **Never trust single-seed `temp=0.0` deltas** on long-CoT benchmarks under default Marlin MoE serving (`±2.78 pp` run-to-run noise on identical weights!).
3. **Gate regressions with paired single-forward BF16 NLL (`null_control = 0.00000 nats`)** and evaluate behavioral shifts with **multi-seed stable-item McNemar (`Base Seed-1 == Base Seed-2`)** plus explicit multiple-comparison control.
4. **Full code, `0.68 s` `sm_120` verifier, technical report, and JSON artifacts:** [github.com/kataguru/moe-longcot-nondeterminism](https://github.com/kataguru/moe-longcot-nondeterminism) · DOI: [10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305).
