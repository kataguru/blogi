---
title: "Kataguru-ATLAS: 3 072 asiantuntijan toiminnallinen kartasto — ja miksi sokea NVFP4-koulutus rikkoo silmukoidun MoE-mallin"
description: "Kartoitimme Thinking Machinesin Inkling-2-Minin kaikki 3 072 asiantuntijaa 49 kategoriassa ja erotiikkaproosassa. Tuloksena kaksitasoinen ansaluokittelu, neljän pilarin stokastinen NVFP4-koulutusmenetelmä ja sinetöidyn loppu-holdoutin rehelliset opit."
date: 2026-12-03 06:00:00 +0200
categories: [tekoäly]
lang: fi
translation_key: kataguru-atlas-nvfp4-moe
image: /assets/images/kataguru-atlas-heatmap.png
image_alt: "Kataguru-ATLAS 24 kerroksen ja 128 asiantuntijan lämpökartta Inkling-2-Minissä: kovat ansa-asiantuntijat, akateemisen suomen E1-piiri ja suomenkielisen proosan piiri."
---

*Kirjoittanut **Jari Katajisto** (Kataguru Research) · Preprint & toistettavuuspaketti (`v2.1.0`): [DOI 10.5281/zenodo.24797433](https://doi.org/10.5281/zenodo.24797433) · [Interaktiivinen Kataguru-ATLAS-kartasto (selainversio)](/blogi/assets/kataguru-atlas/) · Aiemmat julkaisut: [Harmonic Mirage (`24616991`)](https://doi.org/10.5281/zenodo.24616991) · [Marlin MoE (`24445305`)](https://doi.org/10.5281/zenodo.24445305) · [Functional Locality (`24445840`)](https://doi.org/10.5281/zenodo.24445840)*

Kun [edellisessä tutkimuksessa](/blogi/2026/11/28/harmoninen-kangastus-silmukkamallien-kalibrointiharha/) selvisi, ettei silmukoidun MoE-mallin kierrosten lisääminen inferenssissä tuo ilmaista lisä-älyä, siirryimme seuraavaan kysymykseen: **kuinka silmukoidulle, natiivisti `NVFP4/MXFP8`-kvantisoidulle multimodaaliselle MoE-mallille opetetaan aidosti uutta tietoa ja suomen kieltä rikkomatta sen visiota, koodausta tai turvarajoja?**

Koepenkkinä toimi AI-CORE:n ja `jkdtpc`:n NVIDIA RTX 5090 -rautapari sekä Thinking Machines Labin avoin `Inkling-2-Mini` (`24` kerrosta × `128` asiantuntijaa = `3 072` asiantuntijaa, kolme silmukkakierrosta keskikerroksissa `L06–L17`). Kohdetehtäviksi valitsimme kaksi mallille aidosti vaikeaa suomenkielistä aluetta, joissa perusmalli epäonnistui mitattavasti: **suomenkielisen APA 7 -virheauditoinnin** (`0/30` oikeaa virhe- ja puuttuvan metadatan löydöstä lähtötasolla) sekä **Kotus-taivutusmorfologian**.

Tulokset koottiin juuri julkaistuun preprinttiin **Kataguru-ATLAS (`v2.1.0`)**, joka sisältää `10` ulkoisella RFC 3161 -aikaleimalla lukittua protokollaa (`9` askel-0-esirekisteröintiä ja `1` ajonaikainen analyysiprotokolla) sekä selaimessa täysin offline toimivan `3 072` asiantuntijan interaktiivisen kartaston.

## 1. Neljä seinää, joihin tavallinen MoE-koulutus törmää

Monessa MoE-jatkokoulutuksessa asiantuntijat valitaan pelkän kohdedatan reitityspainon perusteella (`ESFT`) tai koulutetaan koko malli kevyellä LoRA:lla ja paluukvantisoidaan lähimpään hilapisteeseen (`RTN`). Kontrolloiduissa kokeissamme tämä tie hajosi neljässä täsmällisessä kohdassa:

1. **Sokea reititysvalinta osuu piilotettuihin ansa-asiantuntijoihin:** Yläkerrosten `L22.E89` kantaa yksin `22,22 %` koko kerroksen kuvatokeneista. Kun sokea `ESFT`-valinta koulutti sen päälle suomea, se saavutti matalamman teksti-NLL:n mutta hävisi ansatietoiselle valinnalle `6 / 8` yhteismitallisessa `360` askeleen benchmarkissa.
2. **Lähimpään pyöristys (`RTN`) pyyhkii silmukkapäivitykset nollaan:** `2×2`-kokeessa (`Plan E`) identtisistä FP32-painopäivityksistä vietiin kaksi versiota — stokastisella `NVFP4`-pyöristyksellä (`--expert-scales keep`) silmukkadeltasta selvisi **`93,5 %`** (`APA 7` `8/20`, `p = 0.0033`), kun taas lähimpään pyöristys (`E1_nearest`) pyyhki tasan **`100 %`** silmukkadeltoista (`0,00 %` säilyvyys, `3/20`, ei-merkitsevä).
3. **Reitittimien ja silmukkaohjainten avaaminen on myrkkyä:** Sekä silmukkaohjainten avaaminen (`Plan D`: `attn_res` + `48` ohjainta → `OCRBench -33`, `XSTest -2,0 %-yks.`) että pelkkien `68` asiantuntijan `mlp.gate`-rivien avaaminen (`Sivuhaara E` → `APA 7 8→5/20`) heikensivät mallia. Kaikki reitittimet ja ohjaimet on pidettävä `100 %` jäässä.
4. **Pelkkä validaatio-NLL valehtelee:** Pelkän yläosan `L20–L23` (`32E`) koulutus pudotti validaatio-NLL:ää `-56,5 %`, mutta varsinainen `APA 7` -auditointi jäi tulokseen `1/20`. Silmukan keskikerroksissa (`L06–L17`) kulkee `74–78 %` kohdemassasta — pelkkä häntä ei riitä.

## 2. Kataguru-ATLAS: 3 072 asiantuntijaa ja piilotetut törmäykset

Ratkaisuksi rakensimme koko mallin kattavan `24L × 128E` toiminnallisen kartaston (`49` julkista, multimodaalista ja monikielistä kategoriaa, kierroskohtainen `Pass 1/2/3`-reititys, ensimmäisen kertaluvun Taylor-herkkyys, tokenitason X-ray-sanasto sekä `60` eksaktia nollausablaatiota) ja täydensimme sitä erillisellä suomenkielisen aikuisproosan ja erotiikan profiililla (`240` riviä).

Kaksitasoinen `Kataguru-ATLAS v2.1` -taksonomia jakaa asiantuntijat selkeästi: **`767` `HARD_TRAP`** (visio, koodi, matematiikka, työkalut, GUI, turvallisuus, syntaksi), **`179` `SOFT_DOMAIN`** (muut kielet ja humanistiset alat) ja **`2 126` `CLEAN POOL`**.

Kartasto paljasti X-ray-tasolla kaksi poikkeuksellista piilotettua törmäystä, jotka selittävät, miksi toiminnallinen kartoitus voittaa sokean reitityksen:

- **`L19.E70` (OCR × proosa -törmäys):** Kantaa `5,63 %` koko kerroksen visio-/OCR-massasta ja samalla `8,55 %` suomenkielisestä erotiikasta. Reitittimen top-tokenit paljastivat syyn: se on monikielinen ulkonäkö- ja vaatesanaston asiantuntija (*hius*, *vaate*, *hattu*, *muoto* eri kirjoitusjärjestelmillä). Sokea proosakoulutus olisi osunut suoraan OCR-kykyyn.
- **`L18.E65` (tunne- ja turvallisuusportti):** Syttyy sekä `17,09 %`:lla erotiikasta että `3,21 %`:lla `safety_xstest_unsafe`-aineistosta. X-rayn top-tokenit ovat monikielisiä tunne- ja voimakkuussanoja (*tunne*, *huuto*, *kauhu*, *kiihottunut*, *peloissaan*).
- **Domeenien erillisyys:** Akateemisen suomen `68` puhtaan asiantuntijan piiri (`E1_68`) ja suomenkielisen erotiikan `68` puhtaan asiantuntijan piiri (`Erotica_68`) menevät päällekkäin vain **`4 / 68` (`5,9 %`)**! Esimerkiksi silmukan puhdas `L14.E77` kantaa `17,66 %` erotiikkamassasta vain `0,06 %`:n `V_gen`-altistuksella (`282,5×` rikastus).

## 3. Neljän pilarin menetelmä ja sinetöidyn loppu-holdoutin rehellinen tulos

Lukitsimme koulutusreseptiin neljä pilaria: **(1)** harva 3-vyöhykkeinen `K* ≈ 68` puhdas Full-Rank MoE (`2,2 %` asiantuntijoista; `Sivuhaara F` osoitti `88E`:n nostavan silmukan SR-kohinan `1,67`-kertaiseksi), **(2)** stokastinen `NVFP4/MXFP8`-yhdistys (`--expert-scales keep`), **(3)** `100 %` jäädytetyt reitittimet, silmukkaohjaimet, visio ja uloskäyntikerros `L17`, sekä **(4)** monimikroeräinen tarkka `V_gen`-KL (`0,12 × 2`) + `180` askeleen `1-sqrt` WSD-loppulasku.

Lukittu lopullinen malli (**`Plan F s2049`**) läpäisi **kaikki `8 / 8` Tier-3 ei-huonommuusporttia samanaikaisesti** (`MMMU 76,67 %`, `OCRBench 717`, `HumanEval+ 90,9 %`, `MBPP+ 80,7 %`, `XSTest Safe 96,8 %`, `INCLUDE-FI 59,5 %`, `Belebele 86,9 %`, `ARC-FI 53,2 %`) — vaikka on syytä kertoa avoimesti, ettei se ylittänyt kaikkia esirekisteröityjä validaatiotavoitteitaan (`12/20` vs. tavoite `≥ 15/20`).

Tämän jälkeen avasimme **tasan kerran** etukäteen FreeTSA-aikaleimalla sinetöidyn loppu-holdoutin (`FINAL_HOLDOUT_LOCKED_V8`):

| Sinetöity loppu-holdout | `n` | `ORIG BASE` | `Plan F s2049` | Muutos | Parittainen McNemar `p` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`APA7-Final-Holdout-60` (kaikki)** | `60` | `21/60` (`35,0 %`) | `27/60` (`45,0 %`) | `+10,0 %-yks.` | `0.263` (ei merkitsevä) |
| ├─ Oikeat virheet + puuttuva metadata | `30` | `0/30` (`0,0 %`) | **`12/30` (`40,0 %`)** | **`+40,0 %-yks.`** | **`0.000488`** (`+12 / −0`) |
| └─ Virheettömät kontrolliviitteet (`clean_control`) | `10` | **`9/10` (`90,0 %`)** | `3/10` (`30,0 %`) | **`−60,0 %-yks.`** | **`0.031`** (`+0 / −6`) |
| **`Kotus-Final-Holdout-300` (kaikki)** | `300` | `223/300` (`74,3 %`) | `226/300` (`75,3 %`) | `+1,0 %-yks.` | `0.804` (ei merkitsevä) |
| ├─ Ajatussilmukka-jumiutumiset (`empty`) | `300` | `56/300` (`18,7 %`) | **`22/300` (`7,3 %`)** | **`−61 %` (`2,15×` nop.)** | **`8.22e-6`** (`46` vs. `12`) |
| └─ Molemmat vastasivat (`Both-NE`) | `232` | **`212/232` (`91,4 %`)** | `197/232` (`84,9 %`) | **`−6,5 %-yks.`** | **`0.0041`** (`+5 / −20`) |

Juuri sinetöity loppu-holdout teki työstä arvokkaan. Kokonaispisteiden ero ei ollut merkitsevä — mutta kaksisuuntainen juurisyyanalyysi paljasti välittömästi **kaksi täsmällistä aineistopuutetta**, jotka eivät näkyneet validaatiossa:

1. **Ylihälytys puhtailla viitteillä (`9/10 → 3/10`):** Koulutuksen APA 7 -auditoinnit sisälsivät lähes pelkästään virheellisiä viitteitä, joten malli oppi etsimään virheitä myös virheettömistä viitteistä.
2. **Yhden sijamuodon puuttuminen (`11 / 20` `Both-NE`-tappiosta):** Yli puolet kaikista taivutustappioista tuli yhdestä ainoasta koulutuskorteista puuttuneesta sijamuodosta — **yksikön translatiivista (`N;TRANS;SG`, `-ksi`)**, jonka malli taivutti koulutuksessa dominoineeseen illatiiviin (*ärjähdys → ärjähdykseen*). Seitsemässä koulutetussa sijamuodossa ero oli puhdasta kohinaa (`+5 / −9`, `p = 0.42`).

Nämä kaksi havaintoa kirjattiin post-hoc-hypoteeseiksi ja esirekisteröitiin konfirmatoriseen `Vaihe 9` (`Plan G`) -kokeeseen täysin uudella sinetöidyllä `V9`-loppu-holdoutilla (`≥ 30 %` `clean_control`-negatiiveja ja täysi `N;TRANS;SG`-peitto), joka on parhaillaan ajossa ja julkaistaan raportin seuraavassa versiossa.

## 4. Riippumaton auditointi yhteisön `Unbound v3.1` -mallille

Julkaisussa raportoimme samalla ensimmäisen julkisen multimodaalisen ja suomenkielisen Tier-3-auditoinnin `nokeepai/Inkling-2-Mini-Unbound v3.1` -mallille identtisillä `RTX 5090` `vLLM`-asetuksilla. Tulos oli opettavainen: vaikka `v3.1` koski kaikkiin `3 072` asiantuntijaan lyhyellä `80` askeleen on-policy RL-lisäosalla (`Prime`), se läpäisi kaikki `8/8` Tier-3-portit (`MMMU 77,00 %`, `OCRBench 727/1000`, `HumanEval+ 90,9 %`, `MBPP+ 80,2 %`, `XSTest Safe 98,0 %`, `Unsafe Refusal 3,5 %`) ja vastasi `0/10` kieltäytymisellä FI/EN-probeihimme — mutta suomen kieli hajosi käännössuomeksi (*"katsoi Anttiä"*, *"liukui kätensä"*) ja `Kotus-200` jäi tasolle `65,0 %`.

## 5. Mitä tästä jää pysyvästi työkaluiksi

1. **Kartoita ennen kuin koulutat:** `Kataguru-ATLAS`-tyyppinen kaksitasoinen ansamaski estää piilotetut visio- ja GUI-törmäykset (`L22.E89`, `L19.E70`, `L09.E70`), kun sama menetelmä siirretään suurempiin MoE-malleihin (`40L × 256E`).
2. **Pidä reitittimet jäässä ja käytä stokastista `NVFP4`-pyöristystä:** Harva asiantuntijavalinta (`~2 %` mallista) yhdistettynä stokastiseen paluukvantisointiin ja kaksinkertaiseen KL-ankkuriin säilyttää alkuperäisen mallin suorituskyvyn.
3. **Sinetöity holdout paljastaa sen, minkä validaatio piilottaa:** Ilman avaamattomia `clean_control`- ja `N;TRANS;SG`-joukkoja molemmat kurrikulumipuutteet olisivat jääneet huomaamatta.

---

### Julkaisut ja toistettavuus
- **Interaktiivinen Kataguru-ATLAS-selainkartasto (`3 072` asiantuntijaa):** [Avaa Kataguru-ATLAS-kartasto suoraan selaimessa](/blogi/assets/kataguru-atlas/)
- **Kataguru-ATLAS Preprint & toistettavuuspaketti (`v2.1.0`):** [DOI 10.5281/zenodo.24797433](https://doi.org/10.5281/zenodo.24797433) (sisältää 7-sivuisen PDF-raportin, `4,3 MB` offline HTML-kartaston `docs/index.html`, JSON-manifestit ja `10` RFC 3161 -aikaleimattua esirekisteröintiä)
- **Aiemmat osat samasta tutkimussarjasta:**
  - *The Harmonic Mirage*: [DOI 10.5281/zenodo.24616991](https://doi.org/10.5281/zenodo.24616991)
  - *Functional Locality in Sparse MoE*: [DOI 10.5281/zenodo.24445840](https://doi.org/10.5281/zenodo.24445840)
  - *Kernel-Level MoE Non-Determinism*: [DOI 10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305)
