---
title: "BF16, Q8_0 ja KLD ovat rikki — kaikkien kolmen korjaaminen vakio-llama.cpp:ssä"
description: "Mitasimme nollamuutoksen KLD-lattiat ja Q8_0-kvantisoinnin kolmella arkkitehtuurilla PyTorchissa ja muokkaamattomassa llama.cpp:ssä (Zenodo DOI 10.5281/zenodo.25823124). PyTorch BF16 kätkee jopa 78–94 % 8-bittisen mallin virheestä, MoE-reititys moninkertaistaa llama.cpp:n oman f32-lattian 19–30×, ja vakio-Q8_0 heittää tärkeysmatriisin roskiin."
date: 2026-12-31 07:35:00 +0200
categories: [tekoäly]
lang: fi
translation_key: bf16-q8-kld-are-broken-clean-signal-quantization
image: /assets/images/quantwise-v5-engine-kld-floors.png
image_alt: "Kuvio 1: Moottori- ja arkkitehtuuririippuvaiset KLD-nollalattiat PyTorch BF16:ssa, FP32 lm_head -erottelussa ja muokkaamattomassa llama.cpp b13709 (-ub 2048) -moottorissa."
---

*Kirjoittanut **Jari Katajisto** (Kataguru Research) · Julkaistu Zenodossa (`v1.0.1`, 12-sivuinen PDF, kaikki 17 skriptiä, 17 raaka-JSONia, molemmat sokkoauditointikierrokset ja 5× kaksois-RFC 3161 -aikaleimat DigiCert + FreeTSA): [DOI 10.5281/zenodo.25823124](https://doi.org/10.5281/zenodo.25823124) · [zenodo.org/record/25823124](https://zenodo.org/record/25823124) (konsepti-DOI: [10.5281/zenodo.25817935](https://doi.org/10.5281/zenodo.25817935))*

---

Jos jokin mittaustulos ei käy järkeen, kysyn yleensä ääneen typerältä kuulostavan peruskysymyksen. Tällä kertaa kysymys oli yksinkertainen:

> *Jos 8-bittisen `Q8_0`-mallin sanotaan olevan "lähes häviötön", miksi mittarit heittelevät villisti, miksi vakio-`llama.cpp` ei edes käytä kalibrointidataa `Q8_0`:ssa — ja mistä me ylipäätään tiedämme, että vertailukohtana pidetty `BF16`-malli on nollataso?*

Kun aloimme mitata asiaa kolmella täysin erilaisella arkkitehtuurilla — tiheällä 42-kerroksen mallilla (`google/gemma-4-E4B`), 16-kerroksen asiantuntijaverkolla (`allenai/OLMoE-1B-7B-0125-Instruct`) ja 52-kerroksen hybridimallilla (`edama-petit-0.1-31B-A3B`, Mamba-2 + MoE) — paljastui kolme järjestelmätason sokeaa pistettä.

---

## 1. `BF16` on rikki mittanauhana — ja MoE-reititys rikkoo jopa `llama.cpp`:n nollapisteen

Kuvittele, että mittaat koulun luokkahuoneessa kahden oppilaan vihkojen paksuutta, mutta viivoittimesi on kumista ja venyy joka mittauksella sentin. Jos kahden vihkon oikea ero on kaksi millimetriä, mittaat oikeasti vain viivoittimesi tärinää.

Juuri näin tapahtuu, kun kielimallin 8-bittistä kvantisointia (pakkausvirhettä) mitataan `BF16`-tarkkuudella (16-bittinen aivojen liukuluku, jossa on vain 7 bittiä tarkkuutta) PyTorchissa.

Teimme täysin reilun **nollakokeen**: emme muuttaneet yhtäkään mallin painoa. Ajoimme täsmälleen saman `BF16`-mallin kahdesti niin, että ainoa ero oli eräkoko (`batch 1 → 2`) tai yhden ainoan bitin (`1 ULP`) tönäisy 1 prosentissa ensimmäisen kerroksen painoja. Mittasimme todennäköisyysjakauman etäisyyden eli **KLD:n** (*Kullback–Leibler-divergenssi*, `↓` pienempi parempi).

Tulos pysäytti:
- **Tiheä `Gemma-4-E4B` (`42` kerrosta, `0` MoE-kytkintä):** PyTorch `BF16` -nollalattia oli **`0,001420`** natia/tokeni.
- **Harva `OLMoE-1B-7B` (`16` kerrosta, `64` asiantuntijaa, `top-8`):** nollalattia hyppäsi **`0,005106`**:een (`3,6×` korkeampi).
- **Hybridi `edama-petit-31B` (`52` kerrosta, `128` asiantuntijaa, `top-6`):** nollalattia räjähti **`0,012125`**:een — mikä oli peräti **`78–94 %` koko `31B`-mallin `Q8_0`-kvantisoinnin mitatusta KLD:stä (`0,0136–0,0139`)**!

Toisin sanoen: kun tutkijat vertailevat syvien MoE-mallien 8-bittisiä kvantteja PyTorch `BF16`:ssa, lähes yhdeksän kymmenesosaa mittarin lukemasta voi olla pelkkää `BF16`-pyöristyskaaosta.

### Miksi `BF16` tärisee — ja mitä tapahtui `llama.cpp`:n sisällä?

Sokkoauditointimme (*Claude Opus 5.6 Maksimi*) haastoi meidät purkamaan juurisyyn kahtia: tuleeko lattia lopun `lm_head`-sanastoprojektiosta vai kerrosten välisestä laskentavirrasta, ja mikä on tilanne aidon `llama.cpp`-ajomoottorin sisällä?

Mitasimme molemmat suoraan laitteistolla (`Gemma-4-E4B`, `OLMoE-1B-7B`, `edama-petit-31B`):
1. **Pelkkä `FP32 lm_head` PyTorchissa leikkasi tiheän mallin lattiasta `46,2 %`** (`0,001420 → 0,000764`). Lähes puolet PyTorchin tiheästä `BF16`-lattiasta syntyy pelkästä lopputuloksen 7-bittisestä pyöristyksestä.
2. **Siirtymä vakio-`llama.cpp b13709`:ään (`FP32`-residuaalivirta + `FP32`-logitit, `GGML_CUDA_CUBLAS_COMPUTE_TYPE=f32`) pudotti tiheän mallin lattian vielä `10,6×` alemmas tasolle `0,000072 ± 0,000003` (`1,9 %` Naive `Q8_0` KLD:stä).** Tiheällä mallilla `llama.cpp`:n sisällä mitattu KLD on `98,1 %`:sti aitoa kvantisointivirhettä!
3. **Mutta sitten löytyi illan isoin yllätys:** Kun ajoimme saman `f32`-nollalattiatestin kahdella MoE-mallilla muokkaamattomassa `llama.cpp b13709`:ssä (`-ub 2048`, jotta kaikki asiantuntijat menevät `cuBLAS`-polulle `mmf.cu#L167-L172`), diskreetti `top-k`-reititys (kuin joukkuejako, jossa yksi sentti siirtää oppilaan eri joukkueeseen) vahvisti **jopa `llama.cpp`:n oman `f32`-lattian `18,8×` (`OLMoE`: `0,001354` = `36,7 %` `Q8_0`-virheestä) ja `29,8×` (`31B`: `0,002148` = `46,0 %` `Q8_0`-virheestä)!**

Juuri tästä syystä mittaus pitää tehdä aina suoraan siinä moottorissa, jossa mallia ajetaan: älä koskaan mittaa PyTorchissa mallia, jota ajat `llama.cpp`:ssä — ja muista, että MoE-malleilla jopa `llama.cpp`:llä itsellään on merkittävä reitityslattia.

---

## 2. Vakio-`Q8_0` on rikki — `llama.cpp` heittää tärkeysmatriisin roskiin

Kun avaa `llama.cpp`:n lähdekoodin (`ggml/src/ggml-quants.c:2305`, commit `4d2408eae`), sieltä paljastuu yllättävä yhden rivin totuus:

```c
(void)quant_weights;
```

`llama.cpp`:n vakio-`quantize_q8_0` **sivuuttaa kokonaan tärkeysmatriisin (`imatrix`)** ja pakkaa jokaisen 32 painon lohkon sokealla pyöristyksellä (`d = max|w| / 127`). Se ei tiedä, mitkä painot ovat kielimallin kannalta kriittisiä, ei kompensoi virhettä sarakkeiden välillä, eikä optimoi lohkon `FP16`-skaalaa.

Rakensimme **formaatin säilyttävän pudotettavan korjauksen (`QuantWise Q8_0 v2`)**:
- **`0` lisätavua** (täsmälleen sama 34 tavun `block_q8_0`-rakenne, sama tiedostokoko, `−46,8 %` `BF16`:sta).
- **`0` moottoripatchia** (toimii suoraan tavallisessa `llama.cpp`:ssä ja LM Studiossa ilman kääntämistä).
- **Kolme puhdasta fysiikkavaihetta:**
  1. **Vain eksaktisti taittuva `R2` (`V ↔ O`) Hadamard-kierto** siellä missä se on matemaattisesti tasan `0`-virheinen (`FP32` todennettu: `max|Δlogit| = 1,86 × 10⁻⁵` `OLMoE`:lla, `max|Δy| = 6,68 × 10⁻⁶` `Gemma-4`:llä; ei koskaan RoPE:n, SwiGLU:n, Mamban tai reitittimien läpi).
  2. **Vaimennettu Hessian-painotettu Cholesky-GPTQ**, joka siirtää lohkon pyöristysvirheen jäljellä oleviin sarakkeisiin.
  3. **Harjakerroinohjattu `FP16`-lohkoskaala (`Locked Crest d*`):** Jos 32 painon lohko on sileä (`κ ≤ 3,8`, `~98,6 %` lohkoista), etsitään kapea ylöspäin kohdistava ikkuna (`α ∈ [1,00, 1,04]`, `0 %` leikkausta). Jos lohkossa on yksittäinen piikki (`κ > 3,8`, `~1,4 %`), sallitaan varovainen Hessian-painotettu mikroleikkaus (`α ∈ [0,75, 0,99]`).

![Kuvio 2: Yksi lukittu QuantWise Q8_0 v2 -resepti voittaa 3/3 vakio-llama.cpp:ssä ja puolittaa Gemma-4:n vastausflipit](/blogi/assets/images/quantwise-v5-llamacpp-3arch-q8v2.png)

*Kuvio 2: Vasemmalla yksi lukittu `Locked Crest Q8_0 v2` -resepti saavuttaa alimman `Q8_0` KLD:n kaikilla kolmella arkkitehtuurilla muokkaamattomassa `llama.cpp b13709 (-ub 2048)` -moottorissa. Oikealla `Gemma-4-E4B`:n täysi ablaatio PyTorchissa ja `ARC-C + HellaSwag` (`n = 2 172`) -vastausflippien puolittuminen (`46 → 24`, `−47,8 %`).*

### Koko 3 arkkitehtuurin taulukko muokkaamattomassa `llama.cpp`:ssä

*Mittausasetukset: AI-CORE NVIDIA Blackwell (`1× RTX 5090` malleille `Gemma-4-E4B` ja `OLMoE-1B-7B`; `3× Blackwell -ts 30,30,14` mallille `edama-petit-31B`), muokkaamaton `llama-perplexity b13709` (`commit 4d2408eae`, `-ngl 99 -c 2048 -b 2048 -ub 2048 --chunks 64 -fa on -ctk f16 -ctv f16`), näkemätön `Wikitext-2 test + Code + Kotus-1000` -korpus (`23–26` pisteytettyä ikkunaa, `5 000` paritettua ikkunabootstrap-otosta; suoritettu post hoc Round 2 -auditoinnin jälkeen yhdellä lukitulla reseptillä).*

| Malli (`llama.cpp -ub 2048`) | Haara | Koko (`GiB`) ↓ | Keskihämmennys (`PPL`) ↓ | Paritettu `ΔNLL` ↓ | Keskipoikkeama (`KLD`) ↓ | `ΔKLD` vs. vakio `Q8_0` (`95 %` ikkuna-CI) ↓ | Sama kärkitokeni (`Top-1`) ↑ |
|---|---|---:|---:|---:|---:|---|---:|
| **`Gemma-4-E4B`** (`42L` Dense+PLE, `23` ikk.) | `00_BF16_f32_Floor` (`0` kvant.) | `14,019` | `2,69353` | `+0,00005` | **`0,000072`** (`1,9 %`) | nollalattia | `99,664 %` |
| | `01_Stock_Naive_Q8_0` | `7,454` (`−46,8 %`) | `2,70007` | `+0,00248` | `0,003849` | vertailukohta | `97,747 %` |
| | `02_GPTQ_Only_Q8_0` | `7,454` (`−46,8 %`) | **`2,69951`** | **`+0,00227`** | `0,002751` | **`−28,5 %`** `[−0,00151, −0,00072]`† | `98,062 %` |
| | **`03_Locked_Crest_Q8_0_v2`** | **`7,454` (`−46,8 %`)** | `2,69955` | `+0,00229` | **`0,002647`** | **`−31,2 %`** `[−0,00166, −0,00076]`† | **`98,117 %`** |
| | `04_Stock_Q6_K` | `5,777` | `2,74383` | `+0,01856` | `0,020969` | `7,9×` huonompi vs. Crest† | `94,904 %` |
| **`OLMoE-1B-7B`** (`16L` MoE `64E`, `24` ikk.) | `00_BF16_f32_Floor` (`0` kvant.) | `12,894` | `3,53533` | `+0,00099` | **`0,001354`** (`36,7 %`) | `18,8×` Dense-lattia | `99,088 %` |
| | `01_Stock_Naive_Q8_0` | `6,854` (`−46,8 %`) | `3,53325` | `+0,00040` | `0,003692` | vertailukohta | `98,228 %` |
| | `02_GPTQ_Only_Q8_0` | `6,854` (`−46,8 %`) | `3,53478` | `+0,00083` | `0,003688` | `−0,1 %` `[−0,00023, +0,00026]` | `98,269 %` |
| | **`03_Locked_Crest_Q8_0_v2`** | **`6,854` (`−46,8 %`)** | `3,53402` | `+0,00062` | **`0,003541`** | `−4,1 %` `[−0,00036, +0,00004]` | **`98,306 %`** |
| | `04_Stock_Q6_K` | `5,294` | `3,53083` | `−0,00028` | `0,008107` | `2,3×` huonompi vs. Crest† | `97,194 %` |
| **`edama-petit-31B`** (`52L` Mamba+MoE, `26` ikk.) | `00_BF16_f32_Floor` (`0` kvant.) | `58,179` | `2,79490` | `+0,00157` | **`0,002148`** (`46,0 %`) | `29,8×` Dense-lattia | `99,113 %` |
| | `01_Stock_Naive_Q8_0` | `30,924` (`−46,8 %`) | `2,78895` | `−0,00057` | `0,004671` | vertailukohta | **`98,395 %`** |
| | `02_GPTQ_Only_Q8_0` | `30,924` (`−46,8 %`) | `2,79368` | `+0,00113` | `0,004765` | `+2,0 %` `[−0,00031, +0,00052]` | `98,353 %` |
| | **`03_Locked_Crest_Q8_0_v2`** | **`30,924` (`−46,8 %`)** | `2,79011` | `−0,00015` | **`0,004506`** | `−3,5 %` `[−0,00043, +0,00008]` | `98,349 %` |
| | `04_Stock_Q6_K` | `30,852` | `2,78781` | `−0,00098` | `0,006415` | `1,4×` huonompi vs. Crest† | `98,109 %` |

*† `95 %` ikkunatason paritettu bootstrap-luottamusväli poissulkee nollan. Lyhenteet: `KLD` = Kullback–Leibler-divergenssi (`↓`); `PPL` = keskihämmennys (`↓`); `ΔNLL` = paritettu häviöero `BF16`:een (`↓`); `Top-1` = täsmälleen sama kärkitokeni kuin `BF16`:ssa (`↑`); `PLE` = kerroskohtainen sanastotaulu; `MoE` = asiantuntijaverkko; `-ub` = `llama.cpp`:n fyysinen mikroeräkoko.*

Mitä taulukko opettaa rehellisesti?
- **Tiheällä mallilla (`Gemma-4-E4B`) vaikutus on massiivinen:** **`−31,2 %` KLD** (`−35,7 %` vakio-`-ub 512`:lla), `95 %` luottamusväli selvästi alle nollan, ja PyTorchin `ARC-C + HellaSwag` (`n = 2 172`) -testissä **vastausflipit puolittuivat (`46 → 24`, `−47,8 %`)**! Pelkkä `GPTQ-Only` toi `~92 %` tiheän mallin KLD-hyödystä, ja `R2 + Crest` hioi loput.
- **MoE- ja hybridimalleilla fysiikka selittää rajat:** `Locked Crest` otti alimman `Q8_0` KLD:n myös `OLMoE`:lla (`−4,1 %`) ja `31B`:llä (`−3,5 %`, eli `−6,5 %` `f32`-lattian yläpuolella) ja pelasti pelkän `GPTQ`:n `+2,0 %` lipsahduksen `31B`:llä. Mutta koska `36,7–46,0 %` koko `Q8_0` KLD:stä on moottorin omaa MoE-lattiaa ja `llama.cpp` pyöristää `Q8_0`-ajossa myös aktivaatiot 8-bittisiksi (`W8A8 mmq.cu`), pelkkä painojen optimointi ei voi poistaa aktivaatiopyöristyksen osuutta.
- **Kaikilla 3 arkkitehtuurilla `Locked Crest Q8_0 v2` voittaa vakio-`Q6_K`:n tilastollisesti merkitsevästi** (`7,9×`, `2,3×` ja `1,4×` pienempi KLD).

### Entä Mamba-2-hybridin pitkä konteksti (`4K → 32K`)?

Koska Mamba-2-kerrokset laskevat rekursiivisen tilan aikavakiot (`in_proj`), monet pelkäävät Mamba-painojen pakkaamisen kasaavan virhettä pitkässä kontekstissa. Testasimme `31B`-hybridillä jatkuvia `4K`, `16K` ja `32K` dokumentteja (`n = 3` dok./pituus, `f16` KV-välimuisti, `23` MoE-reititintä pidetty `BF16`:ssa vain `7,4 Mt` hintaan).

![Kuvio 3: 31B Mamba-2 + MoE pitkän kontekstin vakaus 4K:sta 32K:hon](/blogi/assets/images/quantwise-v5-31b-longctx-stability.png)

*Kuvio 3: `edama-petit-31B` (`4K → 32K`, `n = 3` dok./pituus, reitittimet `BF16`, `f16` KV-välimuisti). Emme havainneet rekursiivista Mamba-virheen kasaantumista `32K`:hon asti (`Q4/Q1 = 1,00×` pelkällä Mamballa ja `1,08×` koko paketilla vs. ennakkoraja `1,50×`), ja `top-6`-reititys pysyi tasaisena (`97,48–97,81 %`). Rajaamme väitteen rehellisesti `Q8_0`-painoihin ja `32K`-pituuteen.*

---

## 3. Kolmas oppi (*Zero File-Drawer*): Mitä kaksi sokkoauditointia leikkasi pois — ja miksi se teki työstä paremman

Alkuperäinen hypoteesimme oli vielä rohkeampi: ajattelimme, että myöhäisten kerrosten spektraalinen siivous (`W_LASER*`) poistaisi yleispätevästi "koulutuskohinan" ja antaisi uuden universaalin nollamittarin (**`QWD`**) vanhan `KLD`:n tilalle.

Altistimme luonnoksen kahdelle erilliselle sokkoauditoijalle (*Claude Opus 5.6 Maksimi* ja *Qwen4-Max* — automatisoitu tekstiarvio, ei akateeminen vertaisarviointi) **kahdella peräkkäisellä kierroksella**. Ensimmäinen kierros antoi tylyn tuomion (`3/10`) ja listasi kuusi kovaa kontrollikoetta. Ajoimme ne kaikki — ja opimme tarkan fysiikkarajan:

![Kuvio 4: Eksploratiivinen aktivaatiovalkaistu spektraalileikkaus ja istutetun kohinan QWD-raja](/blogi/assets/images/quantwise-v5-exploratory-laser-qwd.png)

*Kuvio 4 (Liite A): Vasemmalla `Gemma-4-E4B`:n aktivaatiovalkaistun operaattorin `erank(W·L_H)` putoaa `37,5 → 6,0` (kun taas painottamattoman painomatriisin aste pysyy tasolla `1 978 / 2 560`). Oikealla istutetun kohinan totuuskoe (`OLMoE-1B-7B`, `8` aitoa GGML-kvanttia `Q6_K..IQ1_M`): `QWD` voittaa `8/8` rakenteellisessa häntäkohinassa (`−11,8 % … −27,7 %` MAE), mutta häviää `0/8` isotrooppisessa kohinassa.*

Tässä on rehellinen tulos, joka jäi akateemisen julkaisun Liitteeksi A:
- **Aktivaatiovalkaistu spektraalileikkaus (`L34–L41`)** nosti `Gemma-4-E4B`:n `ARC-C + HellaSwag` -tulosta `+0,87` prosenttiyksikköä (`+20` netto-oikeaa / `2 172`, korjaamaton McNemar `p = 0,0225`), mutta monivertailukorjattuna (`Holm`) `p = 0,11` ja perpleksiteettihäviö kasvoi `+0,0118` (klassinen LASER-vaihtokauppa). Suomen kielen suojaus (`Kotus-994 PPL`) oli suuntaa-antava (`52,06 < 52,11 < 52,18`), ei tilastollisesti merkitsevä.
- **Istutetun kohinan totuuskoe:** Entropiavääristymä suljettiin pois (`T = 1,00051` plasebo ei tuottanut ilmiötä). `QWD` voitti `KLD`:n `8/8` kvantilla **vain rakenteellisessa häntäkohinassa**, mutta epäonnistui `0/8` pienessä isotrooppisessa kohinassa.

Se oli tämän koko prosessin arvokkain opetus: **kun uskaltaa kysyä ääneen ja testata omat suosikkihypoteesinsa rikki, käteen jää jotain paljon kovempaa** — mitattu, toistettava ja moottorikohtainen totuus siitä, missä 8-bittisen kvantisoinnin kohinalattia oikeasti syntyy ja miten vakio-`llama.cpp`:n `Q8_0` korjataan ilman yhtäkään moottoripatchia.

---

## 4. Julkaisu, koodit ja kryptografiset aikaleimat

- **Zenodo-julkaisu (`v1.0.1`, PDF + kaikki 17 Python-skriptiä + 17 raaka-JSONia + kierrosten 1 ja 2 sokkoarviot + 5× kaksois-RFC 3161 DigiCert & FreeTSA -aikaleimat):** [DOI 10.5281/zenodo.25823124](https://doi.org/10.5281/zenodo.25823124) · [zenodo.org/record/25823124](https://zenodo.org/record/25823124)
- **Aiemmat Kataguru-julkaisut:**
  - *QuantWise 4.1 (`Zero-Patch GGUF`)*: [DOI 10.5281/zenodo.25700661](https://doi.org/10.5281/zenodo.25700661)
  - *QuantWise v3 (`ReLU²` polariteetti)*: [DOI 10.5281/zenodo.25645040](https://doi.org/10.5281/zenodo.25645040)
  - *QuantWise v2 (`DeepSeek-V4.1 MXFP4`)*: [DOI 10.5281/zenodo.25586970](https://doi.org/10.5281/zenodo.25586970)
  - *Kide v3 (`Router Steering`)*: [DOI 10.5281/zenodo.25561145](https://doi.org/10.5281/zenodo.25561145)
  - *Kide V2 / SPITTAKE (Osa I–II)*: [DOI 10.5281/zenodo.25297127](https://doi.org/10.5281/zenodo.25297127) · [DOI 10.5281/zenodo.25440775](https://doi.org/10.5281/zenodo.25440775)
  - *Two-Layer Script-Bleed Suppression (`Qwen4` Paper III)*: [DOI 10.5281/zenodo.25027680](https://doi.org/10.5281/zenodo.25027680)
  - *Deep-Thinking Geometry (`EXP-0022`)*: [DOI 10.5281/zenodo.24967532](https://doi.org/10.5281/zenodo.24967532)
  - *Qwen4 Selective Uncensoring (`v1.1.0`)*: [DOI 10.5281/zenodo.24964375](https://doi.org/10.5281/zenodo.24964375)
  - *Kataguru-ATLAS v2.1.0*: [DOI 10.5281/zenodo.24797433](https://doi.org/10.5281/zenodo.24797433)
  - *The Harmonic Mirage*: [DOI 10.5281/zenodo.24616991](https://doi.org/10.5281/zenodo.24616991)
  - *Functional Locality in Sparse MoE*: [DOI 10.5281/zenodo.24445840](https://doi.org/10.5281/zenodo.24445840)
  - *Kernel-Level MoE Non-Determinism*: [DOI 10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305)
