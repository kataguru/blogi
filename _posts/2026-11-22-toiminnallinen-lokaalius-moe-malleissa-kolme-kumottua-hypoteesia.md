---
title: "Toiminnallinen lokaalius MoE-malleissa: kolme kumottua hypoteesia, itse falsifioitu laki ja fail-closed-sertifikaatit"
description: "Erilliset eksperttipainot eivät takaa erillistä toimintaa. Avaamme modulaarisen MoE-tutkimuksen menetelmäjulkaisun, kolme raudalla kumottua hypoteesia, Laki 2:n itsekritiikin, kandidaattilaki 7:n sekä koneellisesti pakotetun fail-closed-sertifikaatin."
date: 2026-11-22 06:00:00 +0200
categories: [tekoäly]
lang: fi
translation_key: 2026-11-22-functional-locality-moe
---

*Kirjoittaja: **Jari Katajisto** (Kataguru Research) · Koodi, raportti ja sertifikaatit: [github.com/kataguru/functional-locality-moe](https://github.com/kataguru/functional-locality-moe) · DOI: [10.5281/zenodo.24445840](https://doi.org/10.5281/zenodo.24445840) · Rinnakkaisjulkaisu (Systems): [github.com/kataguru/moe-longcot-nondeterminism](https://github.com/kataguru/moe-longcot-nondeterminism) ([DOI: 10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305), [blogiartikkeli](https://kataguru.github.io/blogi/2026/11/22/yksi-ymparistomuuttuja-korjaa-moe-mallien-vastausflippaukset/))*

Kun harvaa asiantuntijaverkkoa (Sparse Mixture-of-Experts, MoE) yritetään laajentaa jälkikäteen modulaarisilla "kaseteilla" ilman koko mallin uudelleenkoulutusta, ensimmäinen insinööri-intuitio on houkuttelevan yksinkertainen: jos kasetti A muokkaa vain omia eksperttejään ja kasetti B omiaan, niiden ei pitäisi häiritä toisiaan.

Mittauksissa tuo intuitio murtui. **Erilliset eksperttinumerot poistavat painotason törmäyksen, mutta ne eivät takaa toiminnallista riippumattomuutta.** Kun kolme täysin erillisiin ekspertteihin koulutettua kasettia (`Coder-12`, `Cyber-4` ja `Testing-QA-4`) liitettiin yhteen (`Union-3`), reititin alkoi ohjata testauskysymyksiä koodauskasetin läpi ja pudotti `Testing-QA-4`:n säilyvyyden tasolle `61,46 %` — vaikka yhtään yhteistä painoa ei ollut.

Tänään julkaistu menetelmäjulkaisu **[kataguru/functional-locality-moe](https://github.com/kataguru/functional-locality-moe)** ([DOI: 10.5281/zenodo.24445840](https://doi.org/10.5281/zenodo.24445840)) dokumentoi koko tutkimusohjelman menetelmät, kolmen arkkitehtuurin avoimen toiston sekä — mikä tärkeintä — **sen, mikä ei toiminut**. Viiden ulkopuolisen auditointikierroksen aikana sekä kolme uskottavaa kilpailevaa hypoteesia että yksi oma ennustemallimme kumottiin suoraan laitteistomittauksilla.

### 1. Kolme uskottavaa hypoteesia, jotka kaatuivat mittauksissa

Järjestelmätutkimuksessa eniten oppii silloin, kun siisti teoria viedään raudalle ja katsotaan, kestääkö se. Auditointikierrosten aikana testasimme kolme järkevältä kuulostanutta selitysmallia, ja jokainen niistä osoittautui vääräksi:

- **Piilotilojen Grassmann-päällekkäisyys (Laki 7 -vaihtoehto):** Hypoteesi kuului, että kasettien keskinäinen häiriö selittyisi niiden sisäisten piilotilojen (hidden-state) aliavaruuksien geometrisellä päällekkäisyydellä. Mittauksessa kävi täsmälleen päinvastoin: epäonnistuneella parilla aliavaruuksien päällekkäisyys oli **pienempi** kuin onnistuneella parilla (`0,2015 < 0,2292`). Häiriö ei syntynyt geometrisesta samankaltaisuudesta vaan reitittimen massavallasta.
- **Pelkkä binäärinen alkukerroslippu `1[L00–L05 auki]` (Laki 2 -vaihtoehto):** Kun alkukerrosten (`L00–L05`) haavoittuvuus paljastui, luonteva kysymys oli, riittääkö pelkkä kyllä/ei-ehto "ovatko alkukerrokset auki?" ennustamaan muun osaamisen hajoamisen. Ei riittänyt. Koko 11 kasetin ristiinvalidioinnissa (`LOCO-11`, `44` arviointiparia) pelkkä binäärilippu **epäonnistui täysin** (`R² = −0,1231`, `TP = 0/5`, `FN = 5/5`, `perm_p = 0,3978`), koska `7/11` kasetista piti alkukerrokset auki, mutta niistä `5/7` pysyi silti täysin turvallisina. Ratkaisevaa ei ollut pelkkä aukiolo vaan jatkuva paikallinen painemuutos.
- **Jatkuva eräajo tai `TP=2`-synkronointi vastausflippausten syynä:** Alkuperäinen epäilys pitkien päättelyketjujen epädeterminismille kohdistui rinnakkaiseen eräajoon (continuous batching) ja monikorttiseen `TP=2`-AllReduce-summaan. Kun kaikki rinnakkaisuus riisuttiin pois (`TP=1`, `batch=1`, `--enforce-eager`), samat painot flippasivat yhä **`15/30` (`50 %`)** GPQA-vastauksista. Todellinen juurisyy paikantui `vLLM`-palvelimen Marlin MoE -kerneliin ([`vllm#52525`](https://github.com/vllm-project/vllm/issues/52525#issuecomment-7082387518)), jonka käsittelimme erillisessä [Systems-julkaisussa](https://github.com/kataguru/moe-longcot-nondeterminism) ([DOI: 10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305)).

### 2. Oman mallin falsifiointi: painottamaton Laki 2 vs. jatkuva alkukerrosaltistus

Emme jättäneet itsekritiikkiä pelkästään kilpaileviin hypoteeseihin. Oman synteettisen mallin (`T1`) pohjalta johdettu painottamaton lokaaliustulo `sum(p_touch · relRMS²)` saavutti simulaatiossa erinomaisen selitysasteen (`T1 R² = 0,982–0,993`), mutta kun sama kaava vietiin todellisen 32B-MoE-mallin 11 kasetin ristiinvalidointiin (`LOCO-11`, `44` paria: `5` hajoamispari yli `+0,003` natsia ja `39` turvallista paria), **oma kaavamme romahti** (`R² = −0,1003`, `FN = 4/5`). Pelkkä painojen muutosnormi `||ΔW||²` oli vielä heikompi (`R² = −0,1347`, `FN = 5/5`).

Vasta kun jatkuva altistus rajattiin mallin yhteiseen kieli- ja syntaksihubiin — kerroksiin `L00–L05` (`L05_continuous_only`) — ennustavuus nousi tasolle **`LOCO-11 R² = +0,5787`**, **`MAE = 0,00150` natsia**, **`TP = 5/5`**, **`FN = 0/5`** ja **`TN = 36/39`**.

Rehellisen tieteen nimissä raportoimme myös kaksi tiukkaa tilastollista rajausta, jotka nousivat esiin viimeisissä auditoinneissa:

- **NNLS-nollaus oli rajakiinnitys, ei vapaa nolla (C1):** Epänegatiivinen pienimmän neliösumman sovitus (NNLS) asetti syvien kerrosten (`L06–L39`) painoksi nollan. Rajoittamattomassa kahden muuttujan regressiossa (OLS) `w_L639` on kuitenkin negatiivinen: leikatuilla vasteilla `−0,00792` (`95 % LV [−0,01653, +0,00069]`, ei tilastollisesti merkitsevä) ja raakavasteilla `−0,03891` (`95 % LV [−0,04917, −0,02865]`, merkitsevä). Lisäksi malli yliennustaa hieman turvallisten kasettien siirtymää (`+0,00094` nollaan leikattuna, `+0,00336` raakadatassa).
- **Tarkat äärellisen populaation permutaatiot ja `n_bad = 2` -rajoitus (C2):** Kaikki 5 hajoamisparia ovat peräisin **kahdesta** alkukerrokset auki koulutetusta `Cyber-4`-kasetista (yksi vikaantumismuoto). Siksi laskimme Monte Carlo -arvioiden rinnalle eksaktit permutaatiojakaumat: **`p = 5/990 = 0,00505`** jatkuville 4-domeenivektoreille (alaraja `1/990`), **`p = 1/110 = 0,00909`** järjestetylle huonolle parille ja **`p = 1/55 = 0,01818`** järjestämättömälle binääriparille `C(11, 2)` (tarkka matemaattinen minimi). Signaali on todellinen, mutta se tarvitsee vielä uusia vikaantumismuotoja ennen yleispätevän lain asemaa.

### 3. Välttämätön ei ole riittävä — ja kandidaattilaki 7 (`6/6` paria)

Tutkimus osoitti neljä **välttämätöntä** ehtoa paikalliselle MoE-kasettien koulutukselle: erilliset eksperttinumerot (`M[i][j] = 0 %`, järjestysherkkyys `0 %`, yhdistysaika `0 s`), alkukerrosten `L00–L05` jäädytys (**Laki 5**, todistettu vastaavan `34/40`-kapasiteetin kontrollilla, jossa `L34–L39`-jäädytys hajosi), `FP32`-isäntäpainot (`autocast(bf16) + AdamW8bit`, **C-006**) sekä mallin jo osaaman matalan NLL:n ankkuridata.

Silti nämä neljä ehtoa **eivät ole riittäviä**: `2/4` kasettia (`Testing-QA-4` yhdistelmässä ja `Estonian-4` kahden epookin ylisovituksessa) epäonnistui samoilla ehdoilla. Kun mittasimme syvien kerrosten (`L06–L39`) reititinmassan kaikille **`6/6` suunnatuille parille** `Union-3`-yhdistelmässä, syntyi **kandidaattilaki 7** (*erillinen parametrituki ei tarkoita erillistä toiminnallista tukea*): kasetti säilyttää toimintansa yhdistelmässä, jos minkään toisen kasetin suhteellinen reititinvalta sen omalla testidatalla ei ylitä ykköstä (`max_j ρ(j → i) < 1,0`).

| Kasetti (`Union-3`, `L06–L39`, erilliset ekspertit) | Suurin vieraan kasetin suhteellinen massa `max_j ρ(j → i)` | Säilyvyys yhdistelmässä | P6-portin tulos |
|---|---:|---:|---|
| **`Coder-12`** | `0,1611×` (`< 1,0`) | **`98,11 %`** | **PASS** |
| **`Cyber-4`** | `0,6014×` (`< 1,0`) | **`110,72 %`** | **PASS** |
| **`Testing-QA-4`** | **`1,8723×` (`> 1,0`, `Coder-12` dominoi)** | **`61,46 %`** | **FAIL P6** |

Kutsumme tätä tietoisesti **kandidaattilaiksi**: se selittää täydellisesti `3` domeenin ja `6` suunnatun parin matriisin, mutta se vaatii laajemman domeenijoukon vahvistuksen ennen yleisen lain asemaa.

### 4. Kolmen arkkitehtuurin avoin toisto (`./reproduce.sh`)

Jotta tulokset eivät nojaa pelkästään suljettuun 32B-tuotantomalliin, ajoimme rakenteelliset päätestit myös kahdella täysin julkisella Apache-2.0-arkkitehtuurilla (`allenai/OLMoE-1B-7B-0125-Instruct`, jonka toisto vie noin 16 minuuttia yhdellä RTX 5090 -kortilla, sekä `Qwen/Qwen3.5-35B-A3B-Base`).

| Rakenteellinen laki / testi | `OLMoE-1B-7B` (Julkinen, `64E, top-8, 16L`) | `Qwen3.5-35B-A3B-Base` (Julkinen, `256E, top-8, 40L`) | Yksityinen `32B-A4B` (`232E, top-10, 40L`) |
|---|---|---|---|
| **Laki 6: Raaka Top-k Jaccard hajoaa** | `eps=0,01` → **L15 `J = 0,9792`** | `eps=0,005` → **L35 `J = 0,9050`** | `0,08 %` no-op → **L21 `J = 0,9301`** |
| **Laki 1: Evakuatio (`rank1`, `α = 0,00`)** | `code +0,03374`, `stem +0,03348` | `code +0,00533`, `stem +0,00070` | `noncode +0,00871` (vs. `rank10`: `−0,00169`) |
| **Laki 1: FP64-neutraali `u` (`α = 1,00`)** | Leikkaa shokin **`10,9×`** (`stem +0,00375`) | Leikkaa shokin **`186×`** (`code +0,000139`) | Leikkaa shokin **`39×`** (`noncode +0,00086`) |
| **Laki 1: `u`-rivien `BF16` vs. `FP32`** | `BF16` syö **`93,7 %`** `+0,003`-budjetista (`0,00281`) | `FP64 max_std = 0,00084` | **Reitittimen `u`-rivit pidettävä `FP32`:ssa (`1,3 MB`)** |
| **C-006: `BF16` vs. `FP32 + 8-bit`** | `bf16` jumiutui (`1,07 %`) vs. `fp32_8bit` (`1,80 %`) | *(vain inferenssi)* | `fp32_8bit == fp32` 6 desimaalilla |

Laki 1:ssä löytyi myös tärkeä käytännön varoitus: vaikka matemaattisesti johdettu neutraalisuunta `u` leikkaa uuden ekspertin lisäysshokin kymmen- tai satakertaisesti, pelkkä `BF16`-tarkkuuteen muuntaminen syö **`93,7 %`** koko `+0,003` natsin turvamarginaalista. Reitittimen `u`-rivit on siis pakko säilyttää **`FP32`-tarkkuudessa** myös inferenssissä — kustannus on vain `1,3 MB`.

### 5. Koneellisesti pakotettu fail-closed-sertifikaatti (7 mutaatiotestiä)

Kun raportoinnin ja tuotannon välillä on luottamuspula, pelkkä tekstiohje ei riitä. Rakensimme julkaisuun validin **JSON Schema Draft 2020-12 (`v1.4`)** -sertifikaatin (`certificates/certificate.schema.json`) ja validaattorin (`validate_certificate.py`), jotka hylkäävät puutteelliset tai ristiriitaiset ajot automaattisesti (*fail-closed*).

Järjestelmä pysäytti **`4/4` viallista kasettia** ja hyväksyi **`3/3` kelvollista** (`0/7` false-safe; `95 %` Clopper-Pearsonin yläraja `34,8 %`). Koko julkaisupaketin `./reproduce.sh --verify` -komento ajaa CPU:lla 7 tahallisesti rikottua mutaatiotestiä varmistaen muun muassa, että:

1. `carries_neutral_u: true` **vaatii koneellisesti** `engine.router_dtype == "float32"` (BF16 hylätään heti).
2. `P2` (raaka Top-k Jaccard) on **kielletty** hyväksyntäporttina (siirretty diagnostiikkaan).
3. `n_a_single_forward`-ajoissa kovakoodattu `flip_rate: 0.0` hylätään (pakotettu `null`), kun taas `base_substrate` / `candidate` -ajoissa `null` hylätään (pakotettu mitattu numero).
4. `CERTIFIED_PASS`-leima yhdessä yhdenkin epäonnistuneen portin kanssa kaatuu semanttiseen tarkistukseen.

### 6. Avoimet konfirmatoriset portit — mitä emme vielä väitä

Empaattisen insinöörin sääntö on selvä: kerro tarkalleen, missä todistusvoima päättyy. Tässä julkaisussa viisi ovea on merkitty tietoisesti avoimiksi:

- **Monivertailu ja käyttäytymisbenchmarkit (Blocker B):** Kun `Base Seed-1 == Base Seed-2` -suodatus poisti yksittäisen siemenen valintaharhan, `LCB-Medium`-koodaustestin p-arvo heikkeni tasolta `0,00781` tasolle `0,03125` (`b = 6, c = 0`, `45/52` vakaata tehtävää). Koko `6 benchmarkia × 2 kandidaattia = 12` testin perheessä **yksikään tulos ei selviä perhekohtaisesta korjauksesta** (`p_min = 0,03125 > 0,00417`). Siksi `LCB-Medium` on post-hoc-primääri, ja tuore holdout-toisto (`EXP-0017`) vaaditaan ennen julkista koodausparannusväitettä.
- **Laki 2:n otoskoko:** Kaikki 5 hajoamisparia tulivat `n_bad = 2` varhaisesta kasetista.
- **Kandidaattilaki 7:** `6/6` paria `3` domeenista — laajennus uusiin domeeneihin tarvitaan.
- **Laki 5:n kieliraja (`R4 OPEN 2/3`):** Viron kielen koe (`771` riviä × 2 epookkia) ylisovitti kaikilla kerrosrajoilla; 1-epookkinen kontrolli (`EXP-0013b`) vaaditaan erottamaan datakonfoundi kerroshypoteesista.
- **LR-aikataulun tuotantoristiriita:** Synteettinen `240` ajon kokeemme (`EXP-0016-T1`) osoitti, että 1 epookin ainutkertaisella datalla vakio-LR voittaa kosinikäyrän `1,32×` keskimääräisessä oppimisessa (ja sijoitti `WSD`:n vakio-LR:n alle). Koska tuotanto käyttää tällä hetkellä `WSD`:tä, emme muuta reseptiä ennen oikean kielimallin vahvistusajoa (`EXP-0016-T3` `OLMoE-1B-7B`:llä).

### Repro ja viitteet

Voit ajaa CPU-varmennuksen (kaikki 7 mutaatiotestiä + McNemar/Clopper-Pearson-yksikkötestit) sekunnissa ilman GPU:ta ja ilman mallilatauksia:

```bash
git clone https://github.com/kataguru/functional-locality-moe.git
cd functional-locality-moe
./reproduce.sh --verify
```

- **Methods-julkaisu (`v1.0.1`):** [github.com/kataguru/functional-locality-moe](https://github.com/kataguru/functional-locality-moe) · **Zenodo DOI:** [10.5281/zenodo.24445840](https://doi.org/10.5281/zenodo.24445840)
- **Systems-rinnakkaisjulkaisu (`v1.0.1`):** [github.com/kataguru/moe-longcot-nondeterminism](https://github.com/kataguru/moe-longcot-nondeterminism) · **Zenodo DOI:** [10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305) · **Upstream:** [vllm#52525](https://github.com/vllm-project/vllm/issues/52525#issuecomment-7082387518)
- **IP-raja:** Kaikki suljetut painot, kasetit, ekspertti-ID-manifestit ja koulutusreseptit on pidetty tiukasti julkisen repositorion ulkopuolella (`NOTICE-weights.md`). Kaikki menetelmäkoodi on julkaistu Apache-2.0-lisenssillä ja raportit CC-BY-4.0-lisenssillä.
