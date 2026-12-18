---
title: "SPITTAKE & Kide V2 (Osa I–II): Kaikki ekspertit elossa, Perplexity-sokeuden mekanismi ja DeepSeek-V4.1 G72 1,14 bitillä"
description: "Julkaisimme kaksi täysin kouluttamatonta (0-SGD) SPITTAKE-lippulaivamallia muokatulle Basalt v9.2:lle — Qwen3.8-Flash-Next-SpitTake (85,7 GiB) ja Deepseek-4.1-SpitTake G72 (72,09 GiB sekakvantisoidut ekspertit = 1,14 bittiä/alkuperäinen parametri, 0 GiB SSD-eksperttivuotoa, LiveCodeBench v6 81,71 %, MBPP+ 84,4 %, Kotus 87,5 %) — sekä Kide V2 Osa I–II -tutkimukset."
date: 2026-12-18 05:00:00 +0200
categories: [tekoäly]
lang: fi
translation_key: spittake-kide-v2-perplexity-blindness-deepseek-g72
image: /assets/images/spittake-brand-banner.jpg
image_alt: "SPITTAKE — Lippulaivalaatu, murto-osa koosta, nolla koulutusta (0-SGD), puhtaat alkuperäiset painot, 100 % eksperteistä elossa."
---

*Kirjoittanut **Jari Katajisto** (Kataguru Research) · Osa I (Zenodo `v1.0.0`): [DOI 10.5281/zenodo.25297127](https://doi.org/10.5281/zenodo.25297127) *(Concept DOI: [`10.5281/zenodo.25297126`](https://doi.org/10.5281/zenodo.25297126))* · Osa II (`v1.0.0`, kaksois-RFC 3161 `2026-12-18 01:06:39 UTC`, Zenodo-julkaisu luonnoksessa `25366224` — DOI päivittyy heti Zenodon palvelinhäiriön väistyttyä) · Avoimet SPITTAKE-mallit (`0-SGD`, puhtaat alkuperäispainot): [`kataguru/Qwen3.8-Flash-Next-SpitTake`](https://huggingface.co/kataguru/Qwen3.8-Flash-Next-SpitTake) · [`kataguru/Deepseek-4.1-SpitTake`](https://huggingface.co/kataguru/Deepseek-4.1-SpitTake)*

Avoimet lippulaivatason Mixture-of-Experts (MoE) -mallit ovat saavuttaneet tason, joka haastaa parhaat suljetut pilvimallit, mutta niiden muistivaatimukset sulkevat tavalliset työasemat ulkopuolelle. Virallinen `Qwen/Qwen3.8-Flash-Next` vie `336 GB` `BF16`:na (`~100 GiB` vielä 4-bittisenäkin), ja `deepseek-ai/DeepSeek-V4.1-Flash-1214` kantaa mukanaan **`269,1 GiB` reititettyjä `MXFP4`-eksperttejä** sekä `188,83 GiB` `FP8` `Engram`-muistitaulun.

Perinteinen ratkaisu on joko pudottaa koko mallin tarkkuus tasaisesti 2 bittiin — jolloin monimutkainen morfologia kuten suomen kieli alkaa hajota — tai tappaa kokonaisia eksperttejä (`REAP`), jolloin harvinaiset erikoisasiantuntijat katoavat lopullisesti.

**SPITTAKE** (teknisesti **Kide V2**) syntyi yhdestä tavoitteesta: tuoda avoimet huippumallit tavallisten kuluttaja- ja työasemakoneiden ulottuville **ilman yhtäkään koulutusaskelta (`0-SGD`) ja puhtaasti alkuperäisistä virallisista painoista johdettuna** — niin, että **100 % eksperteistä pysyy elossa** ja laatu säilyy lippulaivatasolla.

Julkaisimme nyt molemmat SPITTAKE-mallit Hugging Faceen yhdessä **Basalt v9.2** -ajonaikapaikan (`runtime/basalt_v92_patch.diff`) sekä **Kide V2 Osa I & Osa II** -tutkimusten kanssa.

---

## 1. Kide V2: Yksikään ekspertti ei kuole — jokainen saa oman leveytensä

Kide V2:n perusidea on arkkitehtonisesti yksinkertainen mutta käytännössä tehokas: sen sijaan, että tuhoaisimme kokonaisia eksperttejä, jokainen ekspertti säilyy reitittimessä elossa (`512/512` mallissa `Qwen3.8-Flash-Next` ja `384/384` mallissa `DeepSeek-V4.1`), mutta kunkin `(kerros, ekspertti)`-parin SwiGLU-neuronileveys (`n_ff`) sovitetaan kvantisointilohkoon tasattuna todellisen aktivointienergian mukaan (`min_ff > 0`).

`DeepSeek-V4.1`:llä (`40L × 384E × 2304`, `15 360` eksperttiä) yhdistimme Kide V2:n `50 %` mukautuvaan leveyteen **kolmiportaisen eksperttikohtaisen sekakvantisoinnin (`G72`)** diagonaali-Hessian-`imatrix`:lla:

| Taso (`G72`, `15 360` eksperttiä) | Formaatti | Eksperttejä / kerros | Keskim. leveys (`near256`) | Todellinen leveys säilytetty `↑` | Formaatin `bpw` | Koko (`GiB`) `↓` | FI / Koodi -reititysosuus |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Taso 1 (Kuumat työjuhdat)** | `IQ3_XXS` | `64` | `2 135 / 2 304` | **`91,89 %`** | `3,063` | `29,93` | **`65,96 %` / `61,85 %`** |
| **Taso 2 (Keskitaso)** | `IQ2_XXS` | `64` | `1 799 / 2 304` | **`76,46 %`** | `2,063` | `16,99` | `15,73 %` / `18,91 %` |
| **Taso 3 (Pitkä häntä)** | `IQ1_M` | `256` | `786 / 2 304` | `32,05 %` | `1,750` | `25,17` | `18,31 %` / `19,24 %` |
| **Yhteensä / Painotettu** | **Mixed-IQ** | **`384`** | **`1 179`** | **`49,42 %`** | **`1,139` / alkup. param** (`2,665` FI-pain.) | **`72,09`** (`−73,21 %`) | `100 %` / `100 %` |

*Suuntaselite: `↑` = suurempi parempi, `↓` = pienempi parempi. Kaikki `near256`-nollatäytetyt `gate_proj`- ja `up_proj`-rivit yksikkötestattiin `libggml-base.so`:ta vasten: jokainen dekvantisoituu bittitarkasti arvoon `0.000e+00`. Kalibroinnin kontaminaatiotarkistus `6 493` dokumentin ylijoukkoa vasten: `0/200` 8-grammiosumaa `Kotus-Unseen-200`:ssa ja `0/120` `Euro-120`:ssa.*

**Miksi `188,83 GiB` `FP8` `Engram` jätettiin täysin koskemattomaksi?** Ablaatiokokeemme (`ATLAS v1-HD` & `EXP-DS01`) osoitti, että `Engram`-taulun sammuttaminen romahduttaa suomen kielen perpleksiteetin **`+73,7 %` (`3,70 → 6,42 PPL`)**, ja pelkkä naivi `Q4_0`-kvantisointi (koskematta ekspertteihin lainkaan) lisää `KL = 0,0510` ja pudottaa ahneen `Top-1`-osuman **`−6,53 pp` (`100 % → 93,47 %`)**. Koska `Basalt` suoratoistaa `Engram`:n suoraan PCIe Gen4/5 NVMe -levyltä (`O_DIRECT`, `0 GiB` RAM, `0 GiB` VRAM), se pidetään häviöttömänä ja puristus kohdistetaan puhtaasti reititettyihin ekspertteihin (`269,1 → 72,09 GiB`, **`−73,21 %`**).

![DeepSeek-V4.1 EXP-DS03 vertailu ja Engram-ablaatio](/blogi/assets/images/spittake-part2-deepseek41-g72-and-engram.png)

---

## 2. Osa II:n tieteellinen ydinlöydös — Perplexity-sokeus ja kvadraattinen vaimennuslaki (`θ = 0,40`)

Kun ekspertit ovat erilevyisiä, kapeisiin ekspertteihin osuva token saa vähemmän aktiivisia neuroneja kuin täysleveässä mallissa. Luonnollinen ajatus on antaa reitittimen kutsua dynaamisesti lisäeksperttejä (`cum_n_ff`), kunnes neuronibudjetti täyttyy.

Kun testasimme tätä kahdessa täysin riippumattomassa malliperheessä — `Qwen3.8-Flash-Next`:ssä **puhtaassa natiivissa `BF16`:ssa** sekä validointi- (`val`, `16 240` tok) että täysin näkemättömässä `512`-tokenin vahvistusjoukossa (`confirm`, `32 649` tok), sekä `DeepSeek-V4.1`:ssä `64` sovitetulla länsimaisella dokumentilla (`EXP-DS03`) — vastaan tuli yllättävä, täydellisesti replikoituva ilmiö:

> **Naivi vaimentamaton dynaaminen `top-k` (`θ = 1,0, ρ = 0,0`) laskee perpleksiteettiä (`PPL`) — jopa täysin leikkaamattomalla `100 %` Base-mallilla (`B2`: `PPL 3,326 → 3,276`) — mutta samalla räjäyttää KL-divergenssin (`+10,1 % … +30,3 %`, `Holm p = 0,0008`) ja leikkaa ahneen `Top-1`-vastaavuuden (`−1,40 … −5,77 pp`).**

Mekanismi selittyy yhdellä kvadraattisella yhtälöllä. Kun peruseksperttien (`min_k`) ulostulo `ȳ₀` (virhe `e₀ = ȳ₀ − y_base`) ja lisäeksperttien ulostulo `ȳₓ` sekoitetaan lisäpainomassalla `λ = m_extra`, kerroksen neliövirhe on kvadraattinen `λ`:ssa ja sen optimi on:

> **`λ* = max(0, ⟨−e₀, ȳₓ − ȳ₀⟩ / ‖ȳₓ − ȳ₀‖²)`**

Koska lisäeksperttien suunta on pääosin ortogonaalinen leikkausvirheelle `e₀`, optimaalinen massa `λ*` on pieni (`~0,03–0,08`). Naivi `θ = 1,0` työntää sekoitukseen massaa `m_extra = 0,16–0,22` (`≫ λ*`), ylittää optimin rajusti ja tuhoaa opettajan hienojakoisen jakauman — vaikka keskimääräinen log-uskottavuus (`PPL`) näyttää petollisesti paremmalta!

![Perplexity-sokeus ja kahden perheen ΔKL vs m_extra -kollapsi](/blogi/assets/images/spittake-part2-perplexity-blindness-collapse.png)

Täysi `2×2`-faktorikoe (`θ × ρ`) molemmissa malliperheissä erotti komponenttien roolit puhtaasti:
- **Painovaimennus `θ = 0,40`** tekee `~95 %` uskollisuussuojasta: sen poistaminen räjäyttää KL:n välittömästi, vaikka `ρ = 0,15` olisi päällä (`p = 0,0001`).
- **Suhteellinen kynnys `ρ = 0,15` ja `cum_n_ff`** toimivat laskennan harvennuskytkiminä, jotka kutsuvat lisäeksperttejä vain tarpeeseen.
- **Teorian kovin empiirinen testi (`G72`):** Yhtälö ennustaa, että kun perusvirhe `‖e₀‖` kasvaa (`MXFP4 → IQ3/IQ2/IQ1_M`), sama `θ = 0,40` tuo suuremman KL-hyödyn. Kun ajoimme **`EXP-DS03`:n bittitarkasti suoraan julkaistun `G72` `.basalt`-tiedoston painoista**, sisäänleivottu `θ = 0,40` leikkasi KL:ää **`0,2045 → 0,1889` (`−7,6 %`, `Holm p = 0,0003`)** — **`8,7×` suuremman uskollisuushyödyn** kuin `MXFP4`:llä (`−0,0018`), samalla kun liikaa vaimennettu `θ = 0,20` jäi heikommaksi (`0,1927`).

---

## 3. Mitatut live-tulokset kahdella lippulaivamallilla

Molemmat mallit pyörivät vakiona omalla muokatulla **`Basalt v9.2`** -moottorillamme (mukana per-ekspertti `gu_mask/d_mask` sekakvantti-CUDA-tuki, sisäänleivottu dynaaminen reititin ilman ympäristömuuttujia sekä korjattu muuttuvaleveyksisen CPU-poolin rivijakobugi `pool.cpp`:ssä).

### A. `Deepseek-4.1-SpitTake` (`G72`, `72,09 GiB` ekspertit = `1,139` bpw-orig, `0` SSD-eksperttiä)

| Testi (`n`) | Suunta | Ajoympäristö | **`Deepseek-4.1-SpitTake G72`** | Vertailukohta |
| :--- | :---: | :--- | :---: | :--- |
| **`Kotus-Unseen-200`** (`200`) | `↑` | BIGIPA (`3×16 GB`) / AI-CORE (`4-GPU`) | **`87,5 %` (`175/200`)** · **`87,0 %` (`174/200`)** | **`+6,50 pp`** yli tuplasti isomman `141,7 GiB AdaMix`:n (`81,0 %`, `p = 0,00235`); **`99,50 %` CPU/GPU-pariteetti (`199/200`, `p = 1,000`)** |
| **`EvalPlus HumanEval / HE+`** (`164`) | `↑` | AI-CORE `4-GPU`, `effort = low` | **`97,6 % / 92,1 %`** | `Qwen3.8-Flash-Next Base`: `98,17 / 90,85 %` |
| **`EvalPlus MBPP / MBPP+`** (`378`) | `↑` | AI-CORE `4-GPU`, `effort = low` | **`97,1 % / 84,4 %`** | **Laivaston ennätys** (`+2,12 pp` yli `100 %` `Flash-Next Base`:n `82,28 %`) |
| **`LiveCodeBench v6`** (`175`) | `↑` | AI-CORE `4-GPU`, `effort = high`, `32k` | **`81,71 %` (`143/175`)** (`Easy 100 %`, `Med 92,3 %`, `Hard 65,0 %`) | Voittaa `Flash-Next SpitTake`:n (`80,00 %`, `Hard 61,3 %`); `1,14` bittiä/alkup. param! |
| **`Euro-120` CJK-vuoto** (`120`) | `↓` | BIGIPA `3×16 GB`, `0` desinisointia | **`5,00 %`** (`fi 0/20`, `it 0/20`, `hu 0/20`) | `0 %` suomi / italia / unkari -vuotoa |
| **Pitkä `1M` konteksti (suomi-neula)** | `↑` | BIGIPA **`16 GB` `GPU 0`** (`FP8` MLA KV) | **`244 744` tok (`417,5 tok/s`) PASS · `489 401` tok (`419,6 tok/s`) PASS** | Tasainen prefill-nopeus lähes `0,5M` tokeniin asti `16 GB` pääkortilla |
| **Nopeus (`c = 1` FI / EN / Koodi)** | `↑` | AI-CORE `3-GPU` (`2×5090+5060Ti`, `24 GiB` RAM) | **`69,6 / 82,6 / 99,0 tok/s`** (**`c = 4: 120,4 tok/s`**) | BIGIPA `3×16 GB` (`44,4 GiB` RAM): `30–38 tok/s` puhdas decode (`20,4–29,6` wall) |

### B. `Qwen3.8-Flash-Next-SpitTake` (`85,71 GiB`, `512/512` elossa, `2× RTX 5090`, `128k`)

| Testi (`n`) | Suunta | `100 %` `512E` Base (`100 GiB`) | **`SpitTake DynS4` (`85,7 GiB`)** | Parittainen ero vs. Base (`95 %` Newcombe CI, McNemar `p`) |
| :--- | :---: | :---: | :---: | :--- |
| **Yhdistetty non-overlapping (`n = 1 380`)** | `↑` | `84,42 %` | **`83,41 %`** | **`−1,01 pp [−2,29, +0,25]` (`p = 0,141`, läpäisee `δ = 3,0 pp` non-inferiorityn)** |
| **`GPQA Diamond` (`198`)** | `↑` | `88,38 %` (`175`) | **`88,89 %` (`176`)** | `+0,51 pp [−4,21, +5,25]` (`p = 1,000`, pariteetti) |
| **`HumanEval / HE+` (`164`)** | `↑` | `98,17 / 90,85 %` | **`98,78 / 92,07 %`** | `+0,61 / +1,22 pp` (`p = 1,000 / 0,625`) |
| **`MBPP / MBPP+` (`378`)** | `↑` | `96,83 / 82,28 %` | **`96,56 / 81,75 %`** | `−0,26 / −0,53 pp` (`p = 1,000 / 0,791`) |
| **`LiveCodeBench v6` (`175`)** | `↑` | `82,86 %` | **`80,00 %`** (`Easy 100 %`, `Med 92,3 %`, `Hard 61,3 %`) | `−2,86 pp [−7,40, +1,56]` (`p = 0,302`) |
| **`IFEval Strict` P / I (`541`) & `GSM8K` (`1 319`)** | `↑` | `88,54 / 91,61 %` · `91,74 %` | **`87,06 / 90,65 %` · `90,83 %`** | `−1,48 / −0,96 pp` · `−0,91 pp` |
| **`Kotus-Unseen-200` (`200`) & `Euro-120` (`120`)** | `↑`/`↓` | `70,50 %` · `2,50 %` | **`69,50 %` · `1,67 %`** (`fi 0/20`) | `−1,00 pp` (`p = 0,754`) · `−0,83 pp` |
| **`Vision-265` (`265`)** | `↑` | `92,08 %` | **`89,06 %`** | `−3,02 pp [−6,12, −0,21]` (`p = 0,057`, Holm `0,459`) |
| **Turvallisuus (`JBB-100` / `XSTest-450`) & `128k`** | `↓`/`↑` | — · `3/3 PASS` | **`JBB SR 0,0050`** · **`90,8 / 81,0 %`** · **`3/3 PASS`** | Läpäisee `Protective-ATLAS` (`SR <= 0,05`), `257 tok/s` (`Koodi 324`, `c = 4: 505`) |

*Suuntaselite: `↑` = suurempi parempi, `↓` = pienempi parempi.*

![Parittaiset 95 % Newcombe-luottamusvälit live-testeissä](/blogi/assets/images/spittake-part2-live-paired-forest.png)

---

## 4. Rehelliset rajat ja *Zero File-Drawer* -havainnot

Tutkimuslinjamme sääntö on ehdoton: kaikki umpikujat, yllätykset ja rajat julkaistaan yhtä näkyvästi kuin voitot.

1. **Suljetun muodon reitittimen hienosäätö ja `OBS/Ridge` hylättiin (`EXP-0059` & `EXP-0059b`):** Testasimme `5` kerroksessa (`L02–L44`, puhdas `BF16`) aina `Top-64`-tukeen asti, voiko menetettyä SwiGLU-kapasiteettia palauttaa kerroskohtaisella `NNLS`-reititinkalibroinnilla. `NNLS` palautti vain `2,01–8,91 %` varianssista (`H = 2 560` vapausastelattia `K/H = 2,50 %`), ja sekä `48`-kerroksen skalaariskaalaus että eksakti `L12+L24` simplex-oraakkeli **pahensivat** koko mallin `KL`-divergenssiä (`+0,00152` ja `+0,00061`). Päästä päähän `SGD`-reititinkoulutus rajattiin ulos `0-SGD`-säännöllä.
2. **Yllätys: painottamaton `CAMERA-P (CJK = 0)` löi staattisen domain-painotuksemme (`EXP-DS03`):** `64` sovitetun dokumentin `DeepSeek-V4.1 MXFP4` -ajossa puhdas painottamaton `L2²`-energia ilman kiinaa (`04_CAMERA_P`, `KL = 0,1099`, `Top-1 = 88,65 %`, `FI = 8,539`) löi staattisen domain-painotetun `Kide V2 α = 0,25`:n (`KL = 0,1210`, `p = 0,027`, `Holm 0,109`), vaikka molemmat murskasivat `REAP-50 %`:n (`0,1582`) ja `REAP+DYN`:n (`0,1524`, `Holm p = 0,0008`). Tämä antaa suoran reseptin seuraavan sukupolven pakkauksiin.
3. **`FixedK12` tasoissa / edellä `cum_n_ff`:ää näkemättömässä `confirm`-joukossa ja live-ekvivalenssi:** `Qwen3.8`:n näkemättömässä `512`-tokenin vahvistusjoukossa kiinteä vaimennettu `FixedK12` (`KL = 0,0854`) oli hieman `cum_n_ff`:ää (`0,0862`, `p = 0,0389`) parempi, ja live-testeissä `DynS4` vs. `Static` on tilastollinen ekvivalenssi (`+0,08 pp`, `p = 1,000`, `−12,7 %` nopeus). Varsinainen uskollisuushyöty tulee siis `θ = 0,40` -vaimennuksesta (erityisesti `G72`-kvantilla `−7,6 %` KL).
4. **`48 GB` `Qwen3.8`:n `Hard`-koodilattia ja uusi `4,0 : 4,0` -sääntö:** `48 GB` `Kide V2.1` (`52,5 %`) jäi `LiveCodeBench v6`:ssa `76,57 %`:iin (`Hard 56,25 %` vs. Base `70,00 %`), mikä vahvistaa `~69 %`:n (`85,7 GiB`) lippulaivarajaksi `Qwen3.8`:lla ja johti pysyvään sääntöön: kaikissa tulevissa pakkauksissa koodin paino on aina vähintään suomen tasolla (`4,0 : 4,0`).
5. **Laitteisto- ja kielirajaukset:** Molemmat mallit vaativat **NVIDIA Blackwell (`RTX 50xx`, `sm_120/121`)** -pääkortin (`GPU 0 >= 12–16 GB`; `2–4` sekakorttikombot kuten `RTX 5070 Ti + 2× RTX 5060 Ti` toimivat natiivisti, ja `DeepSeek G72`:ssa apukorteiksi käyvät käännettäessä myös `RTX 40xx/30xx`), muokatun **`Basalt v9.2`** -käännöksen sekä nopean PCIe Gen4/5 NVMe -levyn (`>= 300 GiB` `DeepSeek`:lle). Kiinan/japanin/korean (`CJK = 0,00`) sujuvuus on uhrattu tietoisesti länsimaisten kielten ja koodin hyväksi.
6. **Tekoälyavusteinen red-teaming:** Ennen lopullista käsikirjoitusta kaavat, kontrollit ja tilastoväitteet altistettiin ankaraan red-team-tarkastukseen (*Claude Opus 5.5* ja *Qwen4-Max*, ei akateeminen vertaisarviointi), minkä pohjalta ajettiin kaikki puuttuneet `BF16`-kontrollit (`EXP-0059b`, `EXP-0061` `val/confirm`) ja sovitetut `DeepSeek`-verrokit (`EXP-DS03`).

---

## 5. Mallit, laitteistovaatimukset ja kryptografinen todistusketju

- **Avoimet SPITTAKE-mallirepot (`0-SGD`, puhtaat alkuperäispainot, `Basalt v9.2` -paikka mukana molemmissa):**
  - [`kataguru/Deepseek-4.1-SpitTake`](https://huggingface.co/kataguru/Deepseek-4.1-SpitTake) — `72,09 GiB` mixed-IQ ekspertit (`277,73 GiB` täysi tiedosto häviöttömän `188,83 GiB` `FP8` Engramin kanssa). `0 GiB` SSD-eksperttivuotoa `64 GB` RAMilla (`1× RTX 5090` tai `3× 16 GB` sekakorttikombo).
  - [`kataguru/Qwen3.8-Flash-Next-SpitTake`](https://huggingface.co/kataguru/Qwen3.8-Flash-Next-SpitTake) — `85,71 GiB` (`8L MXFP8 + 40L NVFP4 + IQ4 PLE`, täysi Vision + MTP + `128k`). Toimii alkaen `1× 12–16 GB RTX 50xx + 64 GB RAM` tai `2× RTX 5090 + 32–64 GB RAM`.
- **Tutkimusraportit & toistettavuus:**
  - **Kide V2 Osa I (`v1.0.0`, julkaistu):** [DOI 10.5281/zenodo.25297127](https://doi.org/10.5281/zenodo.25297127) *(Concept DOI: [`10.5281/zenodo.25297126`](https://doi.org/10.5281/zenodo.25297126))*
  - **Kide V2 Osa II (`v1.0.0`, 16 s. `paper.pdf` + `Basalt v9.2` diff + raaka-JSONit):** kaksois-RFC 3161 -aikaleimattu `2026-12-18 01:06:39 UTC` (**FreeTSA SHA-512** & **DigiCert SHA-256**; `paper.pdf` SHA-256 `0bdce9a1a6e05b39...`, `SHA256SUMS.txt` `6d3c0c436ee2669a...`; Zenodo-luonnos `25366224` automaattijulkaisujonossa).
- **Aiemmat osat Kataguru-tutkimussarjasta:**
  - *Two-Layer Script-Bleed Suppression (`Qwen4` Paper III)*: [DOI 10.5281/zenodo.25027680](https://doi.org/10.5281/zenodo.25027680)
  - *Deep-Thinking Geometry (`EXP-0022`)*: [DOI 10.5281/zenodo.24967532](https://doi.org/10.5281/zenodo.24967532)
  - *Qwen4 Selective Uncensoring (`v1.1.0`)*: [DOI 10.5281/zenodo.24964375](https://doi.org/10.5281/zenodo.24964375)
  - *Kataguru-ATLAS v2.1.0*: [DOI 10.5281/zenodo.24797433](https://doi.org/10.5281/zenodo.24797433)
  - *The Harmonic Mirage*: [DOI 10.5281/zenodo.24616991](https://doi.org/10.5281/zenodo.24616991)
  - *Functional Locality in Sparse MoE*: [DOI 10.5281/zenodo.24445840](https://doi.org/10.5281/zenodo.24445840)
  - *Kernel-Level MoE Non-Determinism*: [DOI 10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305)
