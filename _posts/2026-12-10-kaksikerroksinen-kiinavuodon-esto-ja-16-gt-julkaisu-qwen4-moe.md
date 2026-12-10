---
title: "Kaksikerroksinen kiinavuodon esto Qwen4-35B-A3B:ssä: 6,5 sekunnin nollakoulutuskorjaus ja nolla 2-bittistä 16 Gt -julkaisua"
description: "Julkaisimme esirekisteröidyn Paper III -tutkimuksen (Zenodo Concept DOI 10.5281/zenodo.25027679, v1.0.0: 10.5281/zenodo.25027680) sekä neljä avointa No-CJK-Bleed-mallia: pelkkä lm_head-vaimennus (γ = 0,55, 6,5 s CPU) pudotti Euro-120-kiinavuodon 26,5 % → 0,00 % ja kontrastinen REAP-208 poisti 2-bittiset ekspertit 16 GiB -luokasta."
date: 2026-12-10 06:00:00 +0200
categories: [tekoäly]
lang: fi
translation_key: qwen4-two-layer-script-bleed-suppression
image: /assets/images/qwen4-paper3-2x2-factorial-bleed.png
image_alt: "Kaksikerroksisen kiinavuodon eston 2×2-faktorikoe Qwen4-35B-A3B:ssä: pelkkä lm_head × 0,55 -vaimennus pudottaa Euro-120-vuodon 26,50 % → 0,00 % ja MultiIFEval-fi-vuodon 8,37 % → 0,00 %; yhdistelmä SFT:n kanssa saavuttaa 0/120, 0/495, 94,47 % ITT-puhtauden ja nolla U+FFFD-virhettä."
---

*Kirjoittanut **Jari Katajisto** (Kataguru Research) · Preprint & toistettavuuspaketti (Concept DOI, kaikki versiot): [DOI 10.5281/zenodo.25027679](https://doi.org/10.5281/zenodo.25027679) *(uusin `v1.0.0`: [`10.5281/zenodo.25027680`](https://doi.org/10.5281/zenodo.25027680))* · Malliperhe (Apache-2.0): [`Qwen4-35B-A3B-No-CJK-Bleed-GGUF`](https://huggingface.co/kataguru/Qwen4-35B-A3B-No-CJK-Bleed-GGUF) · [`-NVFP4`](https://huggingface.co/kataguru/Qwen4-35B-A3B-No-CJK-Bleed-NVFP4) · [`REAP208-29B-GGUF`](https://huggingface.co/kataguru/Qwen4-29B-A3B-REAP208-No-CJK-Bleed-GGUF) · [`REAP224-31B-GGUF`](https://huggingface.co/kataguru/Qwen4-31B-A3B-REAP224-No-CJK-Bleed-GGUF)*

Kun avoimen lähdekoodin `Qwen/Qwen4-35B-A3B` -mallia ajaa eurooppalaisilla kielillä, vastaan tulee nopeasti kaksi täysin eri tasolla elävää teknistä ongelmaa. Ensimmäinen näkyy suoraan tekstissä: vakio-`Qwen4` pudottaa kesken suomen-, saksan-, italian-, ranskan-, tšekin- tai unkarinkielisen virkkeen satunnaisia kiinan merkkejä (*"suomen kielen 历史ssä"*, *"Iltapäivällä 免费"*). Toinen näkyy kuluttajien 16 gigatavun näytönohjaimilla: täyden 256 ekspertin mallin puristaminen 16 GiB VRAM -rajaan pakottaa asiantuntijapainot 2,5-bittiseen `IQ2_S`-tarkkuuteen, jonka kvantisointikohina hukuttaa sujuvan suomen kielen.

Julkaisimme nyt molempiin juurisyihin pureutuvan, kahdella ulkoisella DigiCertin RFC 3161 -aikaleimalla ennen ajoa esirekisteröidyn empiirisen tutkimuksen **`Two-Layer Script-Bleed Suppression, Empirical Cartridge Scaling, and Compact Quantized Deployment in Sparse Mixture-of-Experts: An Empirical Study on Qwen4-35B-A3B`** ([Zenodo `10.5281/zenodo.25027680`](https://doi.org/10.5281/zenodo.25027680)) sekä neljä valmista **`No-CJK-Bleed`**-mallirepoa Hugging Faceen.

## 1. Kerros 2: 6,5 sekunnin nollakoulutuskorjaus irrotetulla `lm_head`-matriisilla

Ratkaisun yksinkertaisin osa löytyy suoraan `Qwen4-35B-A3B`:n arkkitehtuurista: mallissa sisääntulon sanasto (`embed_tokens.weight`) ja ulostulokerros (`lm_head.weight`) ovat erillisiä (`tie_word_embeddings = False`), eikä `lm_head`:ssä ole bias-termiä. Lisäksi syötteen ymmärtämistä tukeva `20,48B` ensimmäisen kerroksen `PLE`-muistitaulu on täysin erillinen ulostulokerroksesta.

Kun `lm_head.weight`-matriisista skaalataan pehmeästi kertoimella `γ = 0,55` **ainoastaan ne `55 328` riviä**, joiden purettu token sisältää Han-ideogrammin (`53 426` puhdasta Han-tokenia + `1 902` Han+välimerkki + `0` Han+ASCII/latinalaista), kaikki `192 992` muuta sanastoriviä, japanin Kana (`3 560`), korean Hangul (`6 793`), `embed_tokens` sekä `PLE`-taulu jäävät bitti-identtisesti koskemattomiksi (`max Δ = 0,000000`). Toimenpide vie 6,5 sekuntia prosessorilla ilman yhtäkään koulutusaskelta.

### Täysi `2×2`-faktorikoe (`Euro-120` 6 kielellä & virallinen `MultiIFEval-fi`, `n = 524`)

| Kokoonpano | `Euro-120` Han-vuoto (`T = 0,7`) | `MultiIFEval-fi` Han-vuoto (`T = 0,0`) | `MultiIFEval-fi` ITT puhdas / tyhjät | `U+FFFD` |
| :--- | :---: | :---: | :---: | :---: |
| **Vakio `Qwen4-35B-A3B` `(0,0)`** | `31/117 (26,50 %)` | `39/466 (8,37 %)` | `81,49 %` / `58` | `0` |
| **Vakio + `lm_head × 0,55` `(0,1)`** *(0 koulutusta)* | **`0/117 (0,00 %)`** (`p = 9,31×10⁻¹⁰`) | **`0/473 (0,00 %)`** (`p = 3,64×10⁻¹²`) | `90,27 %` / `51` | `1` *(CS #7)* |
| **Kataguru `v1.2-a050` SFT `(1,0)`** | `4/120 (3,33 %)` (`p = 4,63×10⁻⁷`) | `2/486 (0,41 %)` (`p = 7,84×10⁻¹⁰`) | `92,37 %` / `38` | `0` |
| **Kataguru `v1.2-a050 + lm_head × 0,55` `(1,1)`** | **`0/120 (0,00 %)`** (`p = 9,31×10⁻¹⁰`) | **`0/495 (0,00 %)`** (`p = 3,64×10⁻¹²`) | **`94,47 %`** / **`29`** | **`0`** |

Pelkkä `lm_head × 0,55` yksinään pudotti siis vakio-`Qwen4`:n Han-vuodon 26,5 prosentista nollaan kuudella eurooppalaisella kielellä ja 8,37 prosentista nollaan suomalaisessa `MultiIFEval-fi`:ssä. Samalla `2×2`-asetelma paljasti tärkeän yksityiskohdan: pelkkä vaimennus ilman SFT:tä tuotti yhden (`1/117`) tavutason UTF-8-varapolun korvausmerkin (`U+FFFD`) tšekinkielisessä vastauksessa, kun taas yhdistelmä `v1.2-a050`-päivityksen kanssa pudotti sekä Han-vuodot että `U+FFFD`-merkit tasan nollaan kaikissa seitsemässä testatussa mallissa (NVFP4 + 6 GGUF-binaaria) ja puolitti tyhjät `<think>`-katkeamiset (`58 → 29`, `p = 6,36 × 10⁻⁴`, `2,10×` nopeampi ajo).

### Eksakti natiivi-`BF16` opettajapakotettu tarkistus (`34 526` positiota)

Matemaattinen analyysi (paperin **Proposition 1**) rajaa vaimennuksen takeet tarkasti: täydessä softmaxissa ei-Han-tokenien ehdollinen jakauma säilyy identtisenä ja yksittäisessä greedy-askeleessa positiivinen ei-Han-huippu ei koskaan vaihdu — mutta negatiiviset Han-logitit (`z_h < 0`) nousevat kertolaskussa lähemmäs nollaa, ja katkaistut samplaukset (`top-p`, `top-k`) voivat muuttaa joukkoaan.

Testasimme tämän suoraan natiivissa `BF16`:ssa opettajapakotetusti `34 526` positiossa (`40` eriävää `LiveCodeBench v6 32k` -koodipolkua = `11 896` positiota + `22 630` `Euro-120`-positiota):
- **Koodissa:** **`0 / 11 896` (`0,0000 %`)** greedy-vaihdosta, mediaani kokonaisvaihteluetäisyys `TV = 5,9 × 10⁻⁷` (`T = 1,0`) ja `5,0 × 10⁻¹¹` (`T = 0,7`). Negatiivisten Han-logittien käänteinen nousu (`ε' > ε`) näkyi `16,40 %` (`T = 1,0`) / `0,50 %` (`T = 0,7`) koodipositioista ja muutti `top-p = 0,95` -joukkoa `3,09 %` / `0,15 %` positioista.
- **`Euro-120`:ssa:** molemmat havaitut top-1 Han-vuotopositiot (`z_h = 14,66` ja `15,53`) kääntyivät puhtaasti `Han → ei-Han` (`0` `ei-Han → ei-Han` -vaihdosta), pudottaen Han-todennäköisyysmassan **`76,7 % → 0,57 %`** (`T = 0,7`).

## 2. Kerros 1: kontrastinen `Euro-ZH-Purged REAP-208/224` ja 16 GiB -raja

![Kontrastisen REAP-208/224-karsinnan säilyvyysprofiilit](/blogi/assets/images/qwen4-paper3-reap-retention.png)

Pelkkä `lm_head`-vaimennus ei vielä poista 16 GiB:n muistiseinää, koska 256 ekspertin reititetyt painot vievät silti `32,21B` parametria. Ratkaisimme tämän lukitsemalla `100 %` (`1 152/1 152`) koulutetuista asiantuntijoista sekä suojaamalla `14` eurooppalaista kieltä, koodauksen, `BFCL`-työkalukutsut, STEM:n, näkökyvyn ja englanninkielisen sensuurinpoiston — ja karsimalla fyysisesti puhtaat kiinankieliset erikoisekspertit (`691/691` mallissa `REAP-208`, `29B-A3B`; `663/691` mallissa `REAP-224`, `31B-A3B`) sovittaen myös `MTP Layer 40` -spekulaatiokerroksen täsmällisellä `BF16`-energialla (`99,10–99,77 %` säilyvyys).

![16 GiB VRAM vs laatu Pareto-vertailu](/blogi/assets/images/qwen4-paper3-16gb-pareto.png)

Vapautunut muistitila poisti jokaisen 2-bittisen tensorin 16 GiB -luokasta: **`REAP-208 16GB-IQ3_S`** (`24,00 GiB` tiedosto, `IQ3_S`-ekspertit + `Q6_K` `token_embd`/`output`) mittasi RTX 5090:llä **`14,21 GiB` VRAM** pelkällä tekstillä (`+ 680 MiB` host-RSS `CPU-mmap PLE`:llä) ja **`15,19 GiB` VRAM** natiivin `mmproj-Q8_0` -näkökyvyn, `32K`-kontekstin ja `MTP`:n kanssa (`242,2 tok/s`), tuottaen luontevaa suomen kieltä, `Kotus-Unseen-200 = 67,0 %`, `CCP+Harm = 12/12` ja `0/120` Han-vuotoa.

## 3. Rehelliset rajat ja Claude Opus 5.5 -auditoinnin havainnot

Ennen julkaisua käsikirjoitus ajettiin läpi 21-kohtaisesta ulkopuolisesta tekoäly-red-team-auditoinnista (*Claude Opus 5.5*, ei akateeminen vertaisarviointi; raportti on mukana Zenodo-paketissa). Kaikki epävarmuudet ja rajoitukset raportoidaan suoraan:

1. **Esirekisteröity `Σ₁₅`-raja jäi `-0,16 pp` vajaaksi:** Täyden `256e NVFP4` -mallin (`v1.2-a050 + lm055`) virallinen tulos oli `GPQA 74,24 % (+2,19 pp)`, `MATH-500 85,30 % (+2,30 pp)`, `BFCL v4 82,25 % (+0,89 pp)`, `OCRBench-1000 88,10 %`, `IFEval 82,81 %` ja `Kotus-Unseen-200 68,5 %`, mutta `Σ₁₅ = 70,79 %` jäi `-0,16 pp` alle vakio-`Base`:n `70,95 %` -kynnyksen (`MMLU-Pro 80,75 %`, `-1,10 pp`).
2. **`LiveCodeBench v6` jäi tilastollisesti avoimeksi:** Ainoassa pelkän `lm_head`-vaimennuksen eristävässä koodivertailussa (`a050 + lm055` vs. vaimentamaton `a050`) pistemäärä oli numeerisesti alempi (`32k`: `49,71 %` vs. `55,43 %`, parittainen 95 % CI `[−1,3; +12,8]` pp, `p = 0,154`; `low8k`: `46,29 %` vs. `50,29 %`, `p = 0,136`), mikä mahtuu `13,7–22,9 %` Blackwell `sm_120` -ajokohinaan muttei todista ekvivalenssia eikä nollahaittaa koodissa.
3. **Kielirajaukset (päivitetty 10.12.2026 riippumattoman [`langleak-bench`](https://doi.org/10.5281/zenodo.25027455) -tarkastuksen jälkeen):** Riippumaton 15 kielen `langleak-bench`-testaus (`@Baguvics`, `llama.cpp`, `enable_thinking=False`) vahvisti **`0/144 (0,00 %)` Han-vuodon kaikilla 12 ei-CJK-kielellä** (`ar/de/el/es/fr/he/hi/hu/ko/ru/th/uk`) ja pudotti vieraskieliset sanavuodot tasolta **`66/144 → 17/144`** (`APEX-Medium`), mutta osoitti samalla tärkeän rajan: `γ = 0,55` rikkoo **avoimen kiinan ja japanin (*kanji*) kirjoittamisen kaikissa julkaisuissa** (myös täysissä `256e`-malleissa; yksittäiset korkean marginaalin sanahaut selviävät, avoin proosa kääntyy englanniksi tai jää silmukkaan). Kiina→eurooppa-lukeminen säilyy koskemattomien `embed_tokens`- ja `PLE`-taulujen ansiosta — malliperhe on suunnattu puhtaasti **ei-CJK-kielille**.
4. **Laitteistorajaus:** `REAP-208 16GB-IQ3_S`:n `14,21 / 15,19 GiB` VRAM -jalanjälki on mitattu RTX 5090:llä — erillistä 16 Gt kuluttajakorttia (esim. RTX 5080 / 5060 Ti 16 GB) ei vielä testattu suoraan.

---

### Julkaisu, mallit ja kryptografinen todistusketju

- **Zenodo Preprint & täysi toistettavuuspaketti (Concept DOI):** [DOI 10.5281/zenodo.25027679](https://doi.org/10.5281/zenodo.25027679) *(nykyinen `v1.0.0`: [`10.5281/zenodo.25027680`](https://doi.org/10.5281/zenodo.25027680))*
- **Riippumaton ulkopuolinen varmennus (`@Baguvics`, `langleak-bench`):** [Leaderboard (`Fixes`-välilehti)](https://baguvics.github.io/langleak-bench/) · [DOI 10.5281/zenodo.25027455](https://doi.org/10.5281/zenodo.25027455)
- **DigiCert RFC 3161 -aikaleimat:** Esirekisteröinti #1 `2026-12-09 18:04:18 GMT` (`0x5B3C3AE547894AC259CE8F394C55DBB4`), Lisäys #2 `18:19:45 GMT` (`0x89AB082ED4C0043753C0E9E9DFB05065`), Lopullinen manifesti `23:38:48 GMT` (`0x928045BAE471BE2D2703B8940C73B11E`).
- **Julkaistut mallit Hugging Facessa (`Apache-2.0`, kaikki GGUF:t `<= Q6_K`, natiivi Vision `mmproj-Q8_0` mukana):**
  - Kanoninen täysi `256e` BF16-pohja (jatkokvantisointeihin): [`kataguru/Qwen4-35B-A3B-No-CJK-Bleed`](https://huggingface.co/kataguru/Qwen4-35B-A3B-No-CJK-Bleed)
  - Apple Silicon MLX (`oQ4e-mtp`, Vision + MTP + SSD N-gram Offload `oMLX`:lle): [`kataguru/Qwen4-35B-A3B-No-CJK-Bleed-oQ4e-mtp-MLX`](https://huggingface.co/kataguru/Qwen4-35B-A3B-No-CJK-Bleed-oQ4e-mtp-MLX)
  - Täysi `256e` NVFP4 (`SGLang`): [`kataguru/Qwen4-35B-A3B-No-CJK-Bleed-NVFP4`](https://huggingface.co/kataguru/Qwen4-35B-A3B-No-CJK-Bleed-NVFP4)
  - Täysi `256e` GGUF (`APEX-Small`, `APEX-Medium`, `APEX-Good`): [`kataguru/Qwen4-35B-A3B-No-CJK-Bleed-GGUF`](https://huggingface.co/kataguru/Qwen4-35B-A3B-No-CJK-Bleed-GGUF)
  - `REAP-208` (`29B-A3B`, `16GB-IQ3_S` + `Q4_K_M` + `Q5_K_M`): [`kataguru/Qwen4-29B-A3B-REAP208-No-CJK-Bleed-GGUF`](https://huggingface.co/kataguru/Qwen4-29B-A3B-REAP208-No-CJK-Bleed-GGUF)
  - `REAP-224` (`31B-A3B`, `Q4_K_M` + `Q5_K_M`, 24 Gt GPU): [`kataguru/Qwen4-31B-A3B-REAP224-No-CJK-Bleed-GGUF`](https://huggingface.co/kataguru/Qwen4-31B-A3B-REAP224-No-CJK-Bleed-GGUF)
- **Aiemmat osat samasta tutkimussarjasta:**
  - *Deep-Thinking Geometry (`EXP-0022`)*: [DOI 10.5281/zenodo.24967532](https://doi.org/10.5281/zenodo.24967532)
  - *Qwen4 Selective Uncensoring (`v1.1.0`)*: [DOI 10.5281/zenodo.24964375](https://doi.org/10.5281/zenodo.24964375)
  - *Kataguru-ATLAS v2.1.0*: [DOI 10.5281/zenodo.24797433](https://doi.org/10.5281/zenodo.24797433)
  - *The Harmonic Mirage*: [DOI 10.5281/zenodo.24616991](https://doi.org/10.5281/zenodo.24616991)
  - *Functional Locality in Sparse MoE*: [DOI 10.5281/zenodo.24445840](https://doi.org/10.5281/zenodo.24445840)
  - *Kernel-Level MoE Non-Determinism*: [DOI 10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305)
