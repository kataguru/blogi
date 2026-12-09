---
title: "Syvän ajattelun paikallisuushypoteesin testi Qwen4-35B-A3B:ssä: viisi esirekisteröityä kumoamista (E1–E5) ja annostasauksen epäonnistumismoodi"
description: "Julkaisimme esirekisteröidyn EXP-0022 v1.2 -kausaalitutkimuksen (Zenodo Concept DOI 10.5281/zenodo.24967282, v1.0.1: 10.5281/zenodo.24967532): kaikki 5/5 primaaria hypoteesia täyttivät kumoamisrajansa natiivissa BF16-ajossa, ja E4/E5 paljastivat eksaktin annostasauksen epäonnistumismoodin hyperharvoissa MoE-malleissa."
date: 2026-12-09 03:45:00 +0200
categories: [tekoäly]
lang: fi
translation_key: qwen4-deep-thinking-geometry-exp0022
image: /assets/images/qwen4-exp0022-e1-e2-refutation.png
image_alt: "EXP-0022 v1.2 vahvistavat tulokset: (A) E1-transplantaatiossa Q1-asiantuntijoiden aktivointi säilyy 98,6 % </think>-rajan ulkopuolella (p = 0,5528); (B) E2-ablaatiossa 31 Q1-asiantuntijan vaimennus ei heikennä koskemattoman vastauksen NLL:ää (p = 0,955)."
---

*Kirjoittanut **Jari Katajisto** (Kataguru Research) · Preprint & toistettavuuspaketti (Concept DOI, kaikki versiot): [DOI 10.5281/zenodo.24967282](https://doi.org/10.5281/zenodo.24967282) *(uusin `v1.0.1`: [`10.5281/zenodo.24967532`](https://doi.org/10.5281/zenodo.24967532))* · Jatkaa sarjaa: [Qwen4 valikoiva sensuurinpoisto `v1.1.0` (`24964375`)](https://doi.org/10.5281/zenodo.24964375) · [Kataguru-ATLAS (`24797433`)](https://doi.org/10.5281/zenodo.24797433) · [Harmonic Mirage (`24616991`)](https://doi.org/10.5281/zenodo.24616991) · [Functional Locality (`24445840`)](https://doi.org/10.5281/zenodo.24445840) · [Marlin MoE (`24445305`)](https://doi.org/10.5281/zenodo.24445305)*

Kun kartoittaa ketjupäättelyä käyttävän harvan Mixture-of-Experts -mallin (`<think>...</think>`) reititystä, vastaan tulee houkutteleva kuvio: pieni joukko asiantuntijoita (`Q1`) aktivoituu poikkeuksellisen voimakkaasti nimenomaan ajattelulohkon sisällä kaikilla aloilla — koodauksessa, fysiikassa, lakiteksteissä ja suomen kielessä.

Pelkkä reitityskorrelatio ei kuitenkaan todista kausaalisuutta. Julkaisimme juuri esirekisteröidyn, DigiCertin RFC 3161 -aikaleimalla lukitun vahvistavan kausaalitutkimuksen **`Testing the Localized Deep-Thinking Hypothesis in Sparse Mixture-of-Experts: Preregistered Refutations (E1–E5) and a Dose-Matching Failure Mode in Qwen4-35B-A3B`** (`EXP-0022 v1.2`, Zenodo Concept DOI [`10.5281/zenodo.24967282`](https://doi.org/10.5281/zenodo.24967282), `v1.0.1`: [`10.5281/zenodo.24967532`](https://doi.org/10.5281/zenodo.24967532)).

Tulos oli selkeä ja opettavainen: **kaikki viisi primaaria vahvistavaa päätemuuttujaa (`5/5`) täyttivät ennalta lukitut kumoamisrajansa (`REFUTED`, Holm-korjattu `p = 1,0`).** Tarkka analyysi jakaa löydökset kolmeen osaan: kahteen aitoon kumoamiseen (`E1`, `E2`), yhteen tutkivaan suuntasignaaliin (`E3`) ja yhteen metodologiseen annostasauksen epäonnistumismoodiin (`E4`, `E5`).

## 1. Koeasetelma: klusterieristetty jako ja natiivi `BF16` (`0,0` poikkeama)

Kaikki mittaukset ajettiin täysin koskemattomalla `Qwen/Qwen4-35B-A3B` -perusmallilla (`40` hybridikerrosta `30 GDN + 10 QSA`, `256` asiantuntijaa/kerros = `10 240` reititettyä asiantuntijaa, `top-8`, 4-virtainen `GR`-väylä ja `20,48B` `L01 PLE` -muistitaulu):

- **Klusterieristetty patteristo (`955` dekontaminoitua luotainta):** `Split A` (`442` luotainta, `135` klusteria) pelkkään asiantuntijoiden löytämiseen; täysin erillinen `Split B` (`513` luotainta, `175` klusteria) pelkkään arviointiin (`2 523 076` Pass A -tokenia, `0` virhettä) + `60` parittaista suomi/englanti-luotainta.
- **Natiivi `BF16`-kausaalipisteytys (`bs = 1`):** Kaikki viisi interventiota (`E1–E5`) ajettiin natiivissa `BF16`:ssa (`0 %` NVFP4/FP8), bittitarkalla ei-atomisella hook-vähennyksellä (`Gate 2` tyhjämaskin logittiero `= 0,0`, `cos = 1,0`) ja eksaktilla 4-virtaisella `H_6`-välimuistilla (`max abs NLL-ero = 0,00000000`).
- **Esirekisteröity terminologiakurinalaisuus:** Koska `E1` ja `E2` eivät läpäisseet, kutsumme `Q1`-joukkoa tiukasti *ajatteluvaiheselektiivisiksi* (*think-phase-selective*) emmekä "metakognitiivisiksi" asiantuntijoiksi.

### Vahvistavien päätemuuttujien yhteenveto (`Split B`, `n = 80` / haara, natiivi `BF16`)

| Koe | Kohde (`Split B`) | Primaari estimaatti (`95 %` klusteri-CI) | Verrokkimed. (`R`) | Annos `α_tgt` vs. `α_ctrl` (`L2 ctrl/tgt`) | `p` (Holm) | Tulos |
| :---: | :--- | :--- | ---: | :--- | :---: | :---: |
| **E1** | Transplantaatio (`k = 32`, `27 110` tok.) | `Δ_trans = +0,0141` (`[+0,0093; +0,0239]`) | `+0,0150` (`9 999`) | Reititys | `0,5528` (`1,0`) | **KUMOTTU** |
| **E2** | Think-ablaatio → vastaus (`≤ 1 536` tok., `k = 31`) | `ΔB(Q1) = −0,00065` · `Q1−Q2 = −0,00189` (`[−0,00431; +0,00061]`) | `+0,00070` (`199`) | `80,0 %` vs. `75,4 %` (`0,983×`) | `0,955` (`1,0`) | **KUMOTTU** |
| **E3** | Sulkuportti `</think>` (`k = 32`) | Boost `+0,01434` · Abl `+0,01797` | Boost `−0,00608` · Abl `+0,01137` (`199`) | `17,7 %` vs. `76,1 %` (`3,456×`) | `0,005 / 0,21` (`1,0`) | **KUMOTTU** |
| **E4** | Kotus vs. suomen proosa (`k = 32`) | `on = −0,00055` · `tgt−ctrl [−0,0058; +0,0001]` | `+0,00217` (`199`) | `2,21 %` vs. `71,9 %` (`18,66×`) | `0,995` (`1,0`) | **KUMOTTU**\* |
| **E5** | Algoritmikoodi vs. EN (`k = 32`) | `on = −0,00264` · `tgt−ctrl [−0,0063; +0,0000]` | `+0,00048` (`199`) | `3,15 %` vs. `75,1 %` (`18,70×`) | `0,925` (`1,0`) | **KUMOTTU**\* |

*\*`E4` ja `E5` täyttivät esirekisteröidyn kumoamisrajansa, mutta annostasauksen epäonnistumismoodi (`α_tgt = 2,2–3,2 %`) jätti herkkyyden olemattomaksi — ne eivät siten todista erikoistumisen puolesta eivätkä sitä vastaan.*

## 2. `E1` ja `E2`: teksti ohjaa reititystä, eivät erotintagit eikä pieni `Q1`-pullonkaula

- **`E1` (Token-identtinen transplantaatio, `27 110` tokenia):** Siirsimme identtisen ajattelutekstin `</think>`-tagin ulkopuolelle (`<think>T</think>A` → `<think></think>TA`). `Q1`-asiantuntijoiden aktivointi säilyi **`98,6 %`:sti** (`Δ_trans = +0,0141` natsia vs. `9 999` verrokin mediaani `+0,0150`, `p = 0,5528`). `Q1`-reititystä ohjaa siis teksti, ei rakenteellinen `<think>`-erotintagi.
- **`E2` (Pelkän ajatteluvaiheen ablaatio → koskematon vastaus, `≤ 1 536` tok., mediaani `946`):** Saman aiheperheen vaihtoluovuttajakontrolli vahvisti, että mallin oma ajatteluketju todella parantaa vastauksen todennäköisyyttä (`B_base = +0,2917` natsia, `CI95 [+0,2423; +0,3454]`). Kun `31` `Q1`-asiantuntijaa vaimennettiin `80 %` pelkän ajatteluvaiheen aikana (tasattu `L2 = 0,983×`), vastauksen laatu ei heikentynyt lainkaan (`ΔB = −0,00065` vs. verrokit `+0,00070` ja `Q2` `+0,00124`, `p = 0,955`).
- **Rehellinen rajaus:** Interventio poisti vain **`1,05 %`** `L06–L35`-kerrosten reititetystä gate-massasta (`norm_topk_prob = True`) ja jätti ajattelutekstin näkyviin kontekstiin — ja koski `≤ 1 536` tokenin ketjuja (`20,0 %` pilottiotoksesta). Null-tulos siis kumoaa pienen `31` asiantuntijan paikallisen pullonkaulan näissä ketjuissa, muttei todista, että päättely olisi täysin hajautettua.

## 3. `E3`: tutkiva suuntasignaali `</think>`-sulkuportissa

![E3 kaksisuuntainen sulkuporttitesti](/blogi/assets/images/qwen4-exp0022-e3-close-gate.png)

Kaksisuuntaisen `</think>`-sulkuportin (`k = 32`) konjunktiopäätemuuttuja kumoutui (`p_ablate = 0,21`, molemmat CI-ylärajat `< 0,05`). Vahvistushaarassa (`+17,7 %`) sulkuporttiasiantuntijat nostivat sulkutodennäköisyyttä `log P(</think>)` **`+0,01434` natsia** (`CI95 [+0,0030; +0,0257]`) vs. verrokkien `−0,00608` (`p_boost = 0,005`, sija `#1/200`). Diagonaalisen kaarevuusheuristiikkamme mukaan verrokkien **`3,456×` suurempi `L2`-annos** kuitenkin työntää verrokkien `log P`:tä alaspäin ja **suosii kohdetta boost-haarassa** — siksi `p_boost = 0,005` on tiukasti tutkiva tulos, ei vahvistava todiste.

## 4. Päämetodologialöydös (`E4`, `E5`): annostasauksen epäonnistumismoodi

![Equal-L1 annostasauksen epäonnistumismoodi E2-E5](/blogi/assets/images/qwen4-exp0022-dose-matching-failure.png)

Tutkimuksen tärkein pysyvä oppi syntyi siitä, **miksi** `E4` (suomen Kotus-taivutus) ja `E5` (algoritmikoodi) epäonnistuivat:

Kun harvassa `256` asiantuntijan MoE-mallissa kohteeksi valitut asiantuntijat kantavat pisteytetyillä tokeneilla `24–33×` suuremman reititysmassan `M₁(S)` kuin verrokkiyhdistelmät `M₁(C)`, tavanomainen **Equal-L1 -annostasaus** (`α_tgt · M₁(S) = α_ctrl · M₁(C) = D*`) puristaa kohteen vaimennuksen olemattomaan **`α_tgt = 2,21 %`** (`E4`) ja **`3,15 %`** (`E5`) samalla kun verrokit ajetaan tasolle `71,9–75,1 %`. Eksaktin algebrallisen identiteetin mukaan diagonaalinen `L2`-energiasuhde räjähtää tasolle:

> **Eksakti diagonaalinen L₂-identiteetti:**  
> `L₂(C) / L₂(S) = κ · ḡ(C) / ḡ(S) = 18,66× (E4)` ja `18,70× (E5)` *(missä `κ = α_ctrl / α_tgt` ja `ḡ(X) = M₂(X) / M₁(X)`)*

Kuvailevassa `80 %` ablaatiossa kohde-miinus-verrokki-vaurio oli kyllä suuri (**`+0,466` natsia** Kotuksella ja **`+0,275` natsia** koodissa), mutta koska asiantuntijat valittiin korkean kohdeosuman perusteella (`7,32×` ja `20,62×` reititysvalinta `Split B`:ssä), pelkkä `80 %` vaimennus ei erota todellista toiminnallista erikoistumista reititysvalinnasta. Sekä naiivi Equal-L2 -tasaus että kiinteä-`α` `DiD` kärsivät omista konfoundeistaan — jättäen **parittaisen `±α`-asetelman** (pariton osa `(ΔNLL_ablate − ΔNLL_boost)/2`, joka kumoaa parillisen asteen kaarevuuden) lupaavimmaksi metodiksi tuleviin MoE-kausaalitesteihin.

## 5. Sekundaari- ja arkkitehtuurihavainnot (`S2`, `S3`, `A1`, `A2`)

- **`S2` (suomenkielinen ajattelu):** Merkitty konservatiivisesti **NOT TESTABLE** (`21` luotainta ylitti `≥ 50` FI-tokenin rajan, alle puoliskokohtaisen `≥ 20` vaatimuksen).
- **`S3` & `A1` (mittausluotettavuus):** Split A ↔ Split B -log-liftin luotettavuus keskimäärin **`r = 0,8685`** (mediaani `0,9046`), ja natiivin `BF16`-reititystaajuuden korrelaatio todellisen ulostuloenergian `g_e · ‖y_e‖₂` kanssa oli **`r = 0,9178`** (`L06–L32`: `0,84–0,98`, pudoten `0,4758`:aan kerroksessa `L39`).
- **`A2` (`L01 PLE` 20,48B -taulu, `n = 12`/domeeni):** Koko `PLE`-taulun nollaus (`PLE = 0`) vaurioitti kaikkia neljää alaa samantasoisesti (`+1,02…+1,40` natsia), kun taas `PLE`-rivien sekoitus vaurioitti koodia `4,2–5,2×` vähemmän (`+0,0806`) kuin luonnollisen kielen proosaa (`+0,3389…+0,4222`).

---

### Julkaisu, aikaleima ja toistettavuus
- **Zenodo Preprint & toistettavuuspaketti (Concept DOI, kaikki versiot):** [DOI 10.5281/zenodo.24967282](https://doi.org/10.5281/zenodo.24967282) *(nykyinen `v1.0.1`: [`10.5281/zenodo.24967532`](https://doi.org/10.5281/zenodo.24967532))*
- **Esirekisteröinnin RFC 3161 -aikaleima:** DigiCert `2026-12-07 21:25:39 GMT`, Git-hash `b896e4d53ff8422834264643e9809ad8dbdc3686` (`Pass A` käynnistyi `2 h 40 min` aikaleiman jälkeen).
- **Aiemmat osat samasta tutkimussarjasta:**
  - *Qwen4-35B-A3B Selective Uncensoring (`v1.1.0`)*: [DOI 10.5281/zenodo.24964375](https://doi.org/10.5281/zenodo.24964375) (Concept [`10.5281/zenodo.24850888`](https://doi.org/10.5281/zenodo.24850888))
  - *Kataguru-ATLAS v2.1.0*: [DOI 10.5281/zenodo.24797433](https://doi.org/10.5281/zenodo.24797433)
  - *The Harmonic Mirage*: [DOI 10.5281/zenodo.24616991](https://doi.org/10.5281/zenodo.24616991)
  - *Functional Locality in Sparse MoE*: [DOI 10.5281/zenodo.24445840](https://doi.org/10.5281/zenodo.24445840)
  - *Kernel-Level MoE Non-Determinism*: [DOI 10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305)
