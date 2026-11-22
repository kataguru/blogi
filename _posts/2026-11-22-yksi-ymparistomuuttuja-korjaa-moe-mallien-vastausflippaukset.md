---
title: "Yksi ympäristömuuttuja korjaa 35 % vastausflippauksista kvantisoiduissa MoE-malleissa — ja miksi vllm#52525 ei ole merkityksetön pitkissä päättelyketjuissa"
description: "Toistimme tunnetun vLLM Marlin MoE -epädeterminismin (vllm#52525) RTX 5090 (sm_120) -kortilla, kumosimme sen vaarattomuusoletuksen GPQA-Diamond-testeissä ja todistimme sekä VLLM_BATCH_INVARIANT=1:n että PR #52532:n palauttavan 20/20 bittitarkan toistettavuuden."
date: 2026-11-22 18:00:00 +0200
categories: [tekoäly]
lang: fi
translation_key: 2026-11-22-moe-longcot-nondeterminism
---

*Tekijä: **Jari Katajisto** (Kataguru Research) · Koodi & data: [github.com/kataguru/moe-longcot-nondeterminism](https://github.com/kataguru/moe-longcot-nondeterminism) · DOI: [10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305) · Keskustelu: [vllm#52525](https://github.com/vllm-project/vllm/issues/52525#issuecomment-7082387518)*

Jos ajat **AWQ- tai GPTQ-kvantisoituja Sparse MoE -kielimalleja** `vLLM`-palvelimella (`0.29.0`) ja oletat, että asetukset `temperature=0.0`, `TP=1`, `batch=1`, `--enforce-eager` ja `--no-enable-prefix-caching` tekevät vastauksista deterministisiä, oletus ei pidä paikkaansa.

Julkisella **`dark-side-of-the-code/Qwen3-Coder-30B-A3B-Instruct-AWQ`** -mallilla (`128` eksperttiä, `top_k=8`, `48` kerrosta, RTX 5090 `sm_120`) kahden peräkkäisen identtisen ajon vertailu 20 vaikealla GPQA-Diamond-kysymyksellä antoi seuraavan tuloksen:

| Tila (identtiset AWQ-painot, `sm_120`, `vLLM 0.29.0`) | MoE-backend | Token #0 top-5 (5 ajoa) | 512-tok täsmäys | GPQA 20 teht. täsmäys | Kirjainflipit | Nopeus (`batch=1` eager) |
|---|---|---:|---:|---:|---:|---:|
| **Oletus (`VLLM_BATCH_INVARIANT=0`)** | `MarlinExperts` | `0 / 4` | `0 / 2` | **`0 / 20` (`0.0 %`)** | **`7 / 20` (`35.0 %`)** | `142.0 chars/s` (`852.9 s`) |
| **`VLLM_BATCH_INVARIANT=1` (toimii NYT!)** | **`TritonWNA16Experts`** | **`5 / 5` (`100 %`)** | **`3 / 3` (`100 %`)** | **`20 / 20` (`100.0 %`)** | **`0 / 20` (`0.0 %`)** | `124.8 chars/s` (`939.8 s`) |
| **Avoin PR `#52532` (`MarlinExperts` kanonisoitu)** | **`MarlinExperts` + `#52532`** | **`5 / 5` (`100 %`)** | **`3 / 3` (`100 %`)** | **`20 / 20` (`100.0 %`)** | **`0 / 20` (`0.0 %`)** | `129.5 chars/s` (`945.3 s`) |

**Heti toimiva ratkaisu tänään (0 koodimuutosta):** aseta ympäristömuuttuja **`VLLM_BATCH_INVARIANT=1`** kun ajat AWQ/GPTQ MoE -malleja arviointiin tai deterministiseen automaatioon. `vLLM 0.29.0` vaihtaa tällöin automaattisesti vain MoE-backendin `MarlinExperts → TritonWNA16Experts` (`MarlinLinearKernel` ja `FLASH_ATTN` pysyvät), mikä nostaa bittitarkan täsmäävyyden tasolta **`0/20` tasolle `20/20` (`0` flippausta, jopa `7 067` merkin päättelyketjuissa)**.

### 1. Kunnia minne se kuuluu: kernel-juurisyy on jo raportoitu (`vllm#52525`)

Emme löytäneet kernel-bugia ensimmäisenä. Törmäsimme ilmiöön MoE-mallien mittauskohinaa auditoidessa ja jäljitimme sen avoimeen upstream-tikettiin **`vllm-project/vllm#52525`** (*"Marlin MoE output depends on equivalent within-expert token ordering"*), jolle on kaksi avointa korjaus-PR:ää (**`#52532`** ja **`#48032`**).

Tiketissä `#52525` kuvattu mekanismi:
- `moe_align_block_size` käyttää rinnakkaista CUDA `atomicAdd` -operaatiota (`E > 64 || numel >= 1024`), jolloin tokenien järjestys kunkin ekspertin `M`-lohkoissa vaihtelee ajosta toiseen.
- Marlinin stream-K-reduktio riippuu tokenin fyysisestä lohkosijainnista ja tuottaa `0.25–1 BF16 ULP` -suuruisen kerroseron myös silloin kun `VLLM_MARLIN_USE_ATOMIC_ADD=False` (oletus).
- Upstream-raportoijat olivat toistaneet ilmiön `sm_80` (A100), `sm_90` (H20) ja `sm_121` (GB10) -arkkitehtuureilla — mutteivät vielä kuluttaja-Blackwellilla (`sm_120`, RTX 5090).

**Mikä jäi upstreamissa huomaamatta:** lyhyiden vastausten testeissä (`GSM8K`, `IFEval`) ilmiötä pidettiin kohinaneutraalina (*"accuracy unaffected"*). Tuloksemme osoittavat, ettei tämä yleistys päde pitkän päättelyketjun (**long-CoT**) tehtäviin.

### 2. Pitkä päättelyketju vahvistaa 1 ULP:n eron 35–45 % vastausflippauksiksi

Koko `GPQA-Diamond` (`N = 198`) -testissä identtisillä `NVFP4`-Marlin MoE -painoilla (`w=16, temp=0.0`, privaatti verrokkimalli) samojen painojen toistoajo flippasi **`44 / 198` (`22.2 %`) A/B/C/D-vastausta** (`±2.78 %-yks.` ajosta toiseen).

Valitsimme `30` (ja `20`) kysymystä näistä 44 flippaavasta tehtävästä *(eksplisiittinen valintaharhavaroitus: alla olevat prosentit kuvaavat maksimaalisen epävakaata osajoukkoa, eivät kaikkien promptien keskiarvoa)* ja suljimme pois kaikki kilpailevat selitykset:

1. **Ei continuous batching, ei `TP=2` AllReduce, ei CUDAGraphs (`2 × 2` -faktorikoe, `batch=1, temp=0.0`):** jopa yhden GPU:n eager-tilassa (`TP=1, --enforce-eager`) vain `1/30` vastauksista täsmäsi merkilleen ja **`15/30` (`50.0 %`) vaihtoi A/B/C/D-vastauksen**.
2. **Ei prefix caching, ei Dense NVFP4, ei Triton BF16/FP8 MoE (`TP=1, batch=1, temp=0.0, --enforce-eager, --no-enable-prefix-caching`):**
   - `Dense-27B-NVFP4` (`FlashInferCutlass`): **`13/13` valmistunutta paria (`100 %` bittitarkka**, jopa `26 203` merkkiä).
   - `allenai/OLMoE-1B-7B` (`BF16` & `FP8`, `TritonExperts`, julkinen): **`20/20` kumpikin (`100 %` bittitarkka)**.
   - `Qwen3-Coder-30B-A3B-Instruct-AWQ` (`MarlinExperts`, julkinen): **`0/20` exact, `7/20` (`35 %`) kirjainflippiä**.
   - Sama AWQ-malli + `VLLM_BATCH_INVARIANT=1` (`TritonWNA16Experts`): **`20/20` (`100 %` bittitarkka)**.

*(Testattu laajuus: `AWQ W4A16` ja `NVFP4`-Marlin MoE testattu tässä; `GPTQ int4` tunnettu upstreamissa; `MXFP4`-Marlin testaamatta.)*

#### Valintaharhaton testi tuoreella kemian kysymyksellä

Lähetimme 5 identtistä pyyntöä (`--generation-config vllm, top_k=-1, top_p=1.0, temp=0.0`) tuoreesta oppikirjakysymyksestä (`[Fe(H2O)6]3+` ja `[Mn(H2O)6]2+`) julkiselle `Qwen3-Coder-30B-A3B-Instruct-AWQ`:lle:
- Oletus-**`MarlinExperts`**: Token #0:n `top-1` argmax (`'I'`) ei vaihtunut (`0/4`), koska sen marginaali toiseksi parhaaseen (`'Let'`) oli ~9–10 natia. Kaikki 5 top-5-logprob-vektoria kuitenkin erosivat toisistaan (`'Let'` heilui `1.000` natia: `-10.00005` → `-9.000132`), ja generoitu teksti haarautui kohdissa **sana 45 (char 288)** ja **sana 53 (char 341)** — missä ajo 3 hallusinoi **`"Valence electrons: 5d⁵"`** oikean **`"3d⁵"`** sijaan.
- **`VLLM_BATCH_INVARIANT=1`** ja **PR `#52532` (`MarlinExperts`)**: molemmilla **`5/5` Token #0 top-5 -logprobit ja `3/3` 512-tokenin vastausta olivat 100 % bittitarkkoja**.

### 3. Miksi MoE vahvistaa 1 ULP:n virhettä enemmän kuin Dense-malli: Laki 6 (`#k/#k+1`-reititinrajat)

Sparse MoE -mallissa kova `Top-k`-reititys tekee pienenkin kerroshäiriön epäjatkuvaksi: jos tokenin `#k`- ja `#(k+1)`-reititinlogitit ovat `O(ULP)`:n päässä toisistaan, koko aktivoitu ekspertti vaihtuu toiseen.

Vahvistimme tämän **Laki 6 -rajaherkkyyskaskadin** deterministisellä BF16-kerta-ajolla kolmella eri MoE-arkkitehtuurilla (muuttamalla vain yhtä eksperttiä kerroksessa 0):

| Arkkitehtuuri | Kerros-0 häiriö | Keskimääräinen NLL Δ | Syvän kerroksen `Top-k` Jaccard |
|---|---|---:|---:|
| `allenai/OLMoE-1B-7B` (`64E, top-8, 16L`, julkinen) | 1 ekspertti, `eps = 0.01` | `+0.0023 nats` | **L15 `J = 0.9792`** |
| `Qwen/Qwen3.5-35B-A3B-Base` (`256E, top-8, 40L`, julkinen) | 1 ekspertti, `eps = 0.005` | `+0.00012 nats` | **L35 `J = 0.9050`** |
| `32B-A4B-MoE` (`232E, top-10, 40L`, privaatti) | `0.08 %`-kosketuksen no-op | `+0.00015 nats` | **L21 `J = 0.9301`** |

Pieni keskimääräinen NLL-muutos (`+0.00012..+0.0023`) ja suuri käytösflippaus eivät ole ristiriidassa: keskimääräinen NLL hukuttaa yksittäiset rajatapaukset tuhansien varmojen tokenien joukkoon, kun taas pitkän päättelyketjun kriittinen haarautumispiste kääntää koko lopputuloksen.

### 4. `sm_120` (RTX 5090) -varmennus PR `#52532`:lle

Itsenäisessä `0.68 s` `sm_120` -kernel-varmennuksessa (`E=128, M=256, K=2048, N=768, top_k=8`, `ref_max = 12.75 / 11.50`, rivimaksimin BF16 ULP `= 0.0625`):
- **Korjaamaton `LIVE` `moe_align_block_size`:** `sorted_token_ids` `20/20`, `GEMM1` `20/20`, täysi MoE-kerroksen ulostulo **`20/20`** (`max_abs = 0.015625–0.03125` = `0.25–0.50` BF16 ULP rivimaksimissa).
- **PR `#52532` (`_canonicalize_marlin_moe_token_order`) `sm_120`:llä:** **`0/20` (`max_abs = 0.0`)** kaikilla `bs_m ∈ {8, 16, 32, 64}` (`+63.6–97.3 µs/kerros` `M=256` prefillissä CUDA-Eventeillä, **`0 µs` yksittäistokenin dekoodauksessa `M=1`**).
- **Täysi `vllm serve` -ajo (`MarlinExperts` + PR `#52532`):** **`20/20` (`100 %`) bittitarkat GPQA-vastaukset** (`0/20` flippiä).

### 5. Käytännön suositus kvantisoitujen MoE-mallien arviointiin

1. **Tänään tuotannossa ja testeissä:** käytä **`VLLM_BATCH_INVARIANT=1`** AWQ/GPTQ MoE -malleilla (kunnes `#52532` / `#48032` mergetään) tai `Triton` FP8/BF16 MoE -backendiä.
2. **Älä luota yksittäisen `temp=0.0`-ajon deltaan** pitkän päättelyketjun benchmarkeissa oletus-Marlinilla (`±2.78 %-yks.` kohina samoilla painoilla).
3. **Käytä parittaista single-forward BF16 NLL -porttia (`null_control = 0.00000 nats`)** regressiovalvontaan ja **monisiemenistä stable-item McNemar -testiä (`Base Seed-1 == Base Seed-2`)** käytösvertailuihin.
4. **Koko koodi, `0.68 s` `sm_120`-skripti ja JSON-tulokset:** [github.com/kataguru/moe-longcot-nondeterminism](https://github.com/kataguru/moe-longcot-nondeterminism) · DOI: [10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305).
