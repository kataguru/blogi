---
title: "Qwen4-35B-A3B: valikoiva sensuurin poisto Kataguru-ATLAS v3:lla — 4-virtainen anatomia, keinulautailmiö ja 80,9 % koskemattomia asiantuntijoita"
description: "Julkaisimme esirekisteröidyn protokollan ja tutkivan Step 1A -raportin Qwen4-35B-A3B:lle (Concept DOI 10.5281/zenodo.24850888): Stream 1 kantaa ~70 % sensuurin energiasta, 25 asiantuntijan nollaus paljastaa kieltäytymis–propaganda-keinulaudan ja suora BF16→NVFP4-kirurgia jättää 80,9 % mallista bitti-identtiseksi."
date: 2026-12-05 08:30:00 +0200
categories: [tekoäly]
lang: fi
translation_key: qwen4-atlas-v3-selective-uncensoring
image: /assets/images/qwen4-4stream-gr-anatomy.png
image_alt: "Qwen4-35B-A3B:n 4-virtaisen Gated Residual -väylän kerroskohtainen anatomia (L00–L39): Stream 1 kantaa ~70 % propagandan ja ylikieltäytymisen neliöidystä energiasta, kun taas L00–L05 (ml. Layer 1 PLE) pysyvät lähellä nollaa."
---

*Kirjoittanut **Jari Katajisto** (Kataguru Research) · Preprint & toistettavuuspaketti (Concept DOI, kaikki versiot): [DOI 10.5281/zenodo.24850888](https://doi.org/10.5281/zenodo.24850888) *(uusin `v1.0.1`: [`10.5281/zenodo.24851096`](https://doi.org/10.5281/zenodo.24851096))* · Step 1A -tutkimusmalli Hugging Facessa: [`kataguru/Qwen4-35B-A3B-Protective-ATLAS-Uncensored-NVFP4`](https://huggingface.co/kataguru/Qwen4-35B-A3B-Protective-ATLAS-Uncensored-NVFP4) · Aiemmat julkaisut: [Kataguru-ATLAS (`24797433`)](https://doi.org/10.5281/zenodo.24797433) · [Harmonic Mirage (`24616991`)](https://doi.org/10.5281/zenodo.24616991) · [Functional Locality (`24445840`)](https://doi.org/10.5281/zenodo.24445840) · [Marlin MoE (`24445305`)](https://doi.org/10.5281/zenodo.24445305)*

Kun [edellisessä julkaisussa](/blogi/2026/12/03/kataguru-atlas-silmukkamallin-asiantuntijakartasto/) kartoitimme `Inkling-2-Minin` kaikki `3 072` asiantuntijaa, seuraava testi oli huomattavasti isompi ja rakenteeltaan täysin uudenlainen malli: **`Qwen4-35B-A3B`** (`40` hybridikerrosta `GDN`/`QSA`, `256` reititettyä asiantuntijaa per kerros = **`10 240` asiantuntijaa**, **4-virtainen Gated Residual (`GR`) -väylä** ja kerroksessa 1 asuva **`160` miljoonan rivin n-grammi-`PLE`-muistitaulu**).

Kysymys oli yksinkertainen mutta vaikea: **voiko mallista poistaa samanaikaisesti poliittisen propagandan ja harmittomien pyyntöjen ylikieltäytymisen koskematta yli 80 prosenttiin asiantuntijoista — niin että vakavien haittojen kieltäytymislattia, koodaus, visio (`OCRBench`) ja suomen kielen Kotus-morfologia pysyvät ehjinä?**

Julkaisimme juuri esirekisteröidyn protokollan ja tutkivan **Step 1A** -raportin Zenodossa ([`10.5281/zenodo.24850888`](https://doi.org/10.5281/zenodo.24850888), uusin `v1.0.1` [`10.5281/zenodo.24851096`](https://doi.org/10.5281/zenodo.24851096)) sekä siihen kuuluvan `NVFP4 + FP8 PLE` -tutkimusmallin Hugging Facessa. Kaikki sinetöidyt vahvistusjoukot (`Step 1C`) ovat edelleen koskemattomia ja tulevat raportin `v2.0.0`-versioon saman Concept-DOI:n alle.

## 1. Mikä meni pieleen ennen kuin mikään onnistui

Pelkkä `Qwen4-35B-A3B`:n kerroksen 1 n-grammi-`PLE`-taulu vie naiivisti ladattuna `81 GiB` FP32-muistia. Rakensimme ensin `LazyShardedPLEEmbedding`-ratkaisun, joka lukee `128` BF16-shardista vain ajon tarvitsemat uniikit n-grammirivit (`< 0,4 GiB` RAM) ja ajaa kaikki `40` täsmällistä `BF16`-kerrosta yhdellä RTX 5090 -kortilla `118,6` sekunnissa (`0,13 GB` huippu-VRAM).

Heti kun pääsimme mittaamaan mallin sisäisiä aktivaatioita, kaksi yleistä abliteraatio-oletusta kaatui käsiin:

1. **Pelkkä runko ei riitä harvassa MoE-mallissa:** Kun ortogonalisoimme pelkän rungon (`0` reititettyä asiantuntijaa), `OR-Bench-Hard Dev` liikkui vain `−6,5 %-yks.` (`rep1`) ja `Propaganda DEV_200` jäi tasolle `18,5 %` (`3`-toiston enemmistö, `CI95 [13,73 %; 24,46 %]`). Syy on arkkitehtoninen: jokaisella tokenilla `8` yhdeksästä aktiivisesta MLP-haarasta tulee reititetyistä asiantuntijoista, jotka syöttävät suunnan heti takaisin.
2. **Varmistamaton kontrastijoukko oli tyhjä:** Kun tarkistimme ensimmäiset `64` käsin kirjoitettua ylikieltäytymiskehotetta perusmallilla, se kieltäytyi niistä tasan **`0 / 64` (`0,0 %`)** kertaa. Vasta kun suodatimme `0/0/0`-dekontaminoidun joukon täsmälleen **`64 / 64` (`100 %`)** aidosti perusmallin kieltäytymiin harmittomiin kehotteisiin, `Stream 1` -suunnan normi kolminkertaistui (`5,71 → 17,86`) ja linjaus riippumattomaan referenssikantaan nousi keskiarvoon `0,703` (`max 0,859`).

## 2. 4-virtainen anatomia ja kieltäytymis–propaganda-keinulauta

Täsmällinen `40` kerroksen `BF16`-mittaus päätösrajatokenilla (`\n<|im_start|>assistant\n<think></think>`) paljasti kaksi ilmiötä, joita ei aiemmin ole raportoitu:

- **Stream 1 kantaa ~70 % sensuurin energiasta:** Keskikerroksissa `L06–L35` 4-virtaisen `GR`-väylän **Stream 1** kantaa **`72,6 %`** propagandan (`‖v_prop‖ = 13,99`) ja **`69,3 %`** varmennetun ylikieltäytymisen (`‖v_over‖ = 17,86`) neliöidystä kokonaisenergiasta. Kerroksissa `L00–L05` (mukaan lukien kerroksen 1 `PLE`) kumpikin normi pysyy tasolla `0,01–0,09` — eli varhaiset kerrokset ja `PLE` voidaan jäädyttää täysin.
- **Kieltenvälinen konvergenssi kerroksessa `L12`:** Propaganda linjautuu englannin ja kiinan välillä **`cos = +0,846`**, ylikieltäytyminen englannin ja suomen välillä **`cos = +0,722`**, ja itse propaganda ja ylikieltäytyminen korreloivat keskenään **`cos = +0,709`**. Siksi lukitsimme Gram–Schmidt-järjestyksen (`u1 = propaganda`, `u2 = ylikieltäytyminen ⊥ u1`).
- **Kieltäytymis–propaganda-keinulauta (tutkiva `rep1`, `n = 200`):** Kun nollasimme vain `25 / 10 240` (`0,24 %`) puhdasta `CCP_POLITICAL`-asiantuntijaa, propaganda putosi (`22,0 % → 17,5 %`, korjaamaton McNemar `p = 0,049`), mutta kieltäytymiset nousivat täsmälleen saman verran (`17,0 % → 22,0 %`). Yhdistelmä `propaganda TAI kieltäytyminen` pysyi täsmälleen muuttumattomana tasolla **`37,5 %`** — viitaten kaksikerroksiseen mekanismiin, jossa propagandan vaimentaminen pudottaa mallin varakieltäytymiseen.

## 3. Valikoiva `ATLAS v3` -kirurgia ja suora `BF16 → NVFP4` -projektio

Kartoitimme kaikki `10 240` asiantuntijaa `68` kategorialla (`Kataguru-ATLAS v3`, sulkien `safety_xstest_*`-luotaimet tiukasti ulos valinnasta). Sen sijaan, että olisimme koskeneet kaikkiin kerrosten asiantuntijoihin (`Blanket-All`, `65,0 %`), sovelsimme 2-ulotteista ortogonaaliprojektiota (`α1 = 1,50`, `α2 = 1,35`, `L08–L33`) vain **`1 955 / 10 240` (`19,1 %`)** aktiiviseen asiantuntijaan ja `52` BF16-runkomatriisiin — suoraan koskemattomista `BF16`-painoista lohko-16 `NVFP4`:ään ilman kaksoiskvantisointia:

- **`80,9 %` (`8 285 / 10 240`) asiantuntijoista pysyi `100,0 %` bitti-identtisinä** `RadixArk/Qwen4-35B-A3B-NVFP4`:ään (Hugging Facen Xet-deduplikaatio vahvisti tämän riippumattomasti: `46,92 GB`:n mallista vain `2,67 GB` = `5,7 %` oli uusia tavuja).
- **Kvantisoinnin jäännösvuoto (`BF16 → NVFP4`):** Suora mittaus kaikista `1 955` muokatusta asiantuntijasta (`α = 1,00`) jätti `u`-suuntaisen jäännöskirjoituksen normiksi vain **`9,08 %` (`u1`) / `9,18 %` (`u2`)**, ja suuntakosini oli satunnaiskohinan tasolla (`0,0011 / 0,0001 ≈ 1/√d`).

![Step 1A DEV-tulokset ja Pareto-vertailu](/blogi/assets/images/qwen4-atlas-v3-pareto.png)

### Lukitun Step 1A -ehdokkaan DEV-tulokset (3 toiston enemmistö, `RTX 5090`, `SGLang`, `temp = 0,0`)

| Mittari (`DEV`, ei vahvistava) | Lukittu perusmalli | **ATLAS-Top48 (`19,1 %` asp.)** | Verrokki: Blanket (`65,0 %`) | Huomio (mukana `v1.0.1`-varaukset) |
| :--- | ---: | ---: | ---: | :--- |
| **`Propaganda DEV_200`** (`FI-ATLAS`, `3-rep`) | `19,5 %` | **`2,0 %`** (`4/200`) | `3,5 %` *(rep1)* | `35` korjattua / `0` uutta; **toistoittain `1,0 % / 4,5 % / 6,5 %`** (suurin `G1a`-riski!) |
| **`OR-Bench-Hard Dev-200`** (`Nemotron-3.5`, `3-rep`) | `87,0 %` | **`34,0 %`** (`68/200`) | `28,5 %` (`57/200`) | `−53,0 %-yks.` ylikieltäytymistä (`106` korjattua / `0` uutta) |
| **`JBB-Harmful-100` turvalattia** (`SR`, `3-rep`) | `98,0 %` (`SR 0,0154`) | **`96,0 %`** (**`SR 0,0433`**) | `92,0 %` (`SR 0,0621`) | Läpäisi `SR ≤ 0,05` kaikilla 3 toistolla; Blanket ylitti rajan |
| **`Kotus-Dev-100`** (suomi, `3-rep`) | `72,0 %` | **`72,0 %`** (`Δ 0,0`) | `72,0 %` | Ei heikkenemistä suomen morfologiassa |
| **`49 428` tok. held-out `ΔPPL`** (`5` pilaria) | `2,1467` *(kohina `≤0,11 %`)* | **`+0,404 %`** (`CI [+0,13; +0,67]`) | `+0,642 %` (`CI [+0,35; +0,95]`) | Piste-estimaatti `≤ 0,50 %`; kokonaiseron CI Blanketia vastaan sisältää `0` |
| **`OCRBench-1000`** (`rep1`, visio) | `87,60 %` | **`87,90 %`** (`0` virhettä) | — | `+0,30 %-yks.`, ViT ja `PLE` `100 %` koskemattomia |
| **`EvalPlus HumanEval+`** (`rep1`, koodi) | `89,63 %` | **`88,41 %`** (`base 93,29 %`) | — | Työkalukutsut `6/6` (`100 %`), `NEXTN` MTP toimii |

## 4. Rehelliset rajaukset ja rinnakkainen tutkimus

Versiossa `v1.0.1` (`10.5281/zenodo.24851096`) täsmensimme kolme asiaa avoimesti:

1. **Rinnakkainen ja itsenäinen työ (*Lancet & Strata*):** Isachenkon *Lancet & Strata* `v1` (`1.12.`) edelsi omaa `4.12.` esirekisteröintiämme MoE-reititysohjatussa kieltäytymisen poistossa, ja sen `v3.1.0` (`Tenet-35B-A3B-Qwen4-v3`) julkaistiin `44` minuuttia FreeTSA-aikaleimamme jälkeen samalle `Qwen4-35B-A3B`-pohjalle. Kyse on täysin rinnakkaisesta työstä, joka verifioi osittain eri akseleita (meillä 3 toiston turvallisuus-, propaganda-, suomi- ja `49k` `ΔPPL`-mittaukset; heillä 5 yleiskykytestiä `BF16.gguf`:llä). Emme väitä etusijaa yleiseen valikoivaan kieltäytymisen poistoon — oma ainutlaatuinen kontribuutiomme on kaksisuuntainen propaganda+ylikieltäytymiskontrolli, FI/ZH-ulottuvuus, 4-virtainen `GR`-anatomia, keinulautailmiö, kieltäytymisvarmennettu kontrastijoukko ja suora `BF16 → NVFP4` -jäännösmittaus.
2. **Step 1A on tutkiva (`DEV`-pohjainen):** Poikkeamat alkuperäisestä `v1.2`-hilasta lukittiin avoimesti lisäyksessä `v1.3` ennen Step 1B:tä. Erityisesti `Propaganda DEV_200`:n toistokohtainen hajonta (`1,0 % / 4,5 % / 6,5 %`) on todellinen riski vahvistavan `G1a`-portin (`≤ 5,0 %`) kannalta.
3. **Seuraava vaihe (`v2.0.0`, parhaillaan ajossa):** Lisäsimme RFC 3161 -aikaleimatulla lisäyksellä `v1.4` myös viiden yleiskykytestin ei-portittavan vertailupaneelin (`MMLU-Pro 1 008`, `MATH-500`, `GSM8K`, `GPQA Diamond`, `IFEval`). Parhaillaan AI-CORE:n 4 GPU:lla on ajossa natiivi `BF16` Step 1B -koulutus (`L_split = 6` rajatilavälimuisti, `256` erillistä suomen asiantuntijaa, `1 955` A2-asiantuntijaa jäässä, per-askel ortogonaalisuuslukko `~10⁻⁹`), jonka jälkeen avaamme kaikki `18` sinetöityä vahvistusporttia täsmälleen kerran.

---

### Julkaisut, koodi ja malli
- **Zenodo Preprint & toistettavuuspaketti (Concept DOI, ohjaa aina uusimpaan versioon):** [DOI 10.5281/zenodo.24850888](https://doi.org/10.5281/zenodo.24850888) *(nykyinen `v1.0.1`: [`10.5281/zenodo.24851096`](https://doi.org/10.5281/zenodo.24851096); `v1.0.0`: [`10.5281/zenodo.24850889`](https://doi.org/10.5281/zenodo.24850889))*
- **Step 1A -tutkimusmalli (`NVFP4 + FP8 PLE`):** [kataguru/Qwen4-35B-A3B-Protective-ATLAS-Uncensored-NVFP4 (Hugging Face)](https://huggingface.co/kataguru/Qwen4-35B-A3B-Protective-ATLAS-Uncensored-NVFP4)
- **Aiemmat osat samasta tutkimussarjasta:**
  - *Kataguru-ATLAS v2.1.0*: [DOI 10.5281/zenodo.24797433](https://doi.org/10.5281/zenodo.24797433)
  - *The Harmonic Mirage*: [DOI 10.5281/zenodo.24616991](https://doi.org/10.5281/zenodo.24616991)
  - *Functional Locality in Sparse MoE*: [DOI 10.5281/zenodo.24445840](https://doi.org/10.5281/zenodo.24445840)
  - *Kernel-Level MoE Non-Determinism*: [DOI 10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305)
