---
title: "Harmoninen kangastus: miksi silmukkakielimallin “ilmainen lisä-äly” katosi lämpötilakalibroinnissa"
description: "Silmukkamallin lisäkierros paransi raakaa log-uskottavuutta Holm–Bonferroni-merkitsevästi — kunnes kalibroimme lämpötilan. Uusi Zenodo-julkaisu osoittaa, miten entropian litistyminen valmistaa tilastollisesti merkitseviä kangastuksia."
date: 2026-11-28 06:00:00 +0200
categories: [tekoäly]
lang: fi
translation_key: 2026-11-28-harmonic-mirage-looped-moe
image: /assets/images/harmonic-mirage-calibration.png
image_alt: "Kolmipaneelinen mittauskuva Inkling-2-Mini-mallista (n=60): kalibroimaton NLL suosii p=6-passia, mutta lämpötilakalibrointi ja lämpötilainvariantit ranking-mittarit (Top-1, Top-5, MRR) eivät osoita p=6-etua."
---

*Kirjoittaja: **Jari Katajisto** (Kataguru Research) · Julkaisu ja toistopaketti (`v1.0.3`): [DOI 10.5281/zenodo.24616991](https://doi.org/10.5281/zenodo.24616991) · Aiemmat osat: [Systems-julkaisu (`24445305`)](https://kataguru.github.io/blogi/2026/11/22/yksi-ymparistomuuttuja-korjaa-moe-mallien-vastausflippaukset/) · [Methods-julkaisu (`24445840`)](https://kataguru.github.io/blogi/2026/11/22/toiminnallinen-lokaalius-moe-malleissa-kolme-kumottua-hypoteesia/)*

Malli näytti muuttuvan älykkäämmäksi, kun sen sisäisen laskentasilmukan ajoi kahteen kertaan — ja parannus läpäisi jopa monivertailukorjauksen. Sitten kalibroimme tulosteen lämpötilan, ja koko lisälaskennan hyöty suli tilastolliseksi tasapeliksi.

Silmukkakielimallien (recurrent-depth tai looped transformers) lupaus on insinöörin näkökulmasta poikkeuksellisen houkutteleva. Malli kierrättää samaa keskimmäistä kerroslohkoa useita kertoja alun esikäsittelyn ja lopun purkulohkon välissä. Painomuisti pysyy pienenä, ja vaikeaan tehtävään pitäisi voida ostaa lisäsyvyyttä pelkästään ajamalla silmukkaa useampi kierros (`p > p_train`) vasta kyselyhetkellä.

Kun Thinking Machines Lab julkaisi marraskuussa 2026 avoimen Apache-2.0-lisensoidun **`Inkling-2-Mini`**-mallin (`26,4B` harva asiantuntijaverkko eli Mixture-of-Experts, MoE; 6 esikerrosta, 12 silmukoitavaa ydinkerrosta ja 6 loppukerrosta, koulutettu kiinteään syvyyteen `p = 3` eli 48 efektiiviseen kerrokseen) sekä sen muuttuvalla silmukkasyvyydellä jatkokoulutetun sisarmallin **`TML-d24-varloop-research`**, veimme molemmat suoraan AI-CORE:n RTX 5090 -raudalle ja pyyhkäisimme kaikki silmukkakierrokset `p = 1…12` (`24–156` kerrosta).

Tänään Zenodossa julkaistu raportti **[The Harmonic Mirage (`DOI 10.5281/zenodo.24616991`)](https://doi.org/10.5281/zenodo.24616991)** kertoo, mitä mittauksissa löytyi — ja miksi kumosimme oman ensimmäisen innostuksemme omilla kontrollimittauksillamme.

### 1. Aito löydös: vaimeneva periodi-3-oskillaatio

Ensimmäinen havainto ei ollut kangastus, vaan täysin todellinen piilotilojen dynamiikka. Kun `Inkling-2-Mini`-mallia ajettiin silmukan ulostulossa (`L17`) kierroksilla `p = 1…12`, välivaiheet (`p = 4, 5, 7, 8, 10, 11`) hajosivat pahasti. Joka kolmas kierros (`p = 6, 9, 12`) kuitenkin palasi lähes samaan vaiheeseen loppukerrosten kanssa: kolmen kierroksen viiveen kosinisamankaltaisuus pysyi korkeana (`cos(h_p, h_{p−3}) = 0,829–0,947`), samalla kun suora kohdistus koulutettuun `p = 3` -tilaan vaimeni tasaisesti (`0,839 → 0,757 → 0,690`) ja piilotilan neliöllinen keskiarvonormi (RMS) kutistui (`4,67 → 3,67 → 3,50 → 3,38`). Kyseessä on selvä **vaimeneva periodi-3-oskillaatio**.

Sisarmalli `TML-d24-varloop-research` käyttäytyi täysin eri tavalla. Sen piilotilat kutistuivat monotonisesti kohti kiintopistettä (`cos(h_p, h_{p−1}) → 0,994`, ulostulon KL-divergenssi `p = 3`:een alle `0,032` kaikilla `p > 3`, maksimi `0,0317`) ilman minkäänlaista periodi-3-heilahtelua — eikä yksikään lisäkierros `p > 3` parantanut sen ennustevirhettä.

Tässä kohtaa on syytä pitää rajaus tiukkana. Koska vertailussa on vain kaksi julkista checkpointia (`n = 1` per luokka) joiden koulutusdata eroaa, ja koska aiemmassa kirjallisuudessa muuttuvalla syvyydellä koulutettu `Huginn-3.5B` (Geiping ym., 2025) näytti silti kiertoradan kaltaisia piilotilaratoja, muuttuvasyvyyskoulutuksen rooli oskillaation poistajana jää hypoteesiksi, ei yleiseksi luonnonlaiksi.

### 2. Kangastus: kun raaka NLL huijaa jopa tilastotestiä

Juuri `p = 6` (`84` kerrosta) näytti aluksi läpimurrolta. Kun mittasimme opettajapakotetun vastaustokenien negatiivisen log-uskottavuuden (`NLL`, pienempi on parempi) 60 testitehtävällä (`15 535` vastaustokenia), `p = 6` voitti koulutetun `p = 3` -syvyyden `−0,0279` natsia `BF16`-tarkkuudella (parittainen bootstrap `95 % LV [−0,0482, −0,0089]`, Holm–Bonferroni-korjattu `p = 0,0090` yhdentoista kierroksen testiperheessä) ja `−0,0211` natsia natiivissa Blackwell `vLLM NVFP4` -ajossa (`boot_p = 0,0422`).

Kun pilkoimme tuloksen kahteen osajoukkoon, ensimmäinen varoitusvalo syttyi. Lähes koko raaka etu tuli alkuperäisestä 20 tehtävän löytöjoukosta (`orig_20`: `−0,0605` BF16, `−0,0450` NVFP4). Täysin tuoreessa 40 tehtävän vahvistusjoukossa (`golden_heldout_40`) ero kutistui merkityksettömäksi (`−0,0117` BF16, `−0,0091` NVFP4, `boot_p = 0,463`), ja jos siitä poisti 8 `cyber_inst`-tehtävää, jäljelle jäävä 32 tehtävän keskiarvo kääntyi `p = 3`:n eduksi (`+0,0107`, `22/32` tehtävää puoltaa `p = 3`:a).

Todellinen selitys löytyi klassisesta neuroverkkojen kalibrointiteoriasta (Guo ym., 2017). Koska `p = 3` oli ulkopuolisilla referenssivastauksilla **ylivarma** (entropia `H = 0,499` natsia, odotettu kalibrointivirhe `ECE = 0,0583`), mikä tahansa häiriö, joka hieman litistää todennäköisyysjakaumaa, pienentää yksittäisten väärien arvausten rangaistusta ja laskee raakaa NLL:ää — vaikka malli ei osaisi valita oikeita tokeneita yhtään paremmin.

Juuri näin `p = 6` teki: sen vaimeneva ajautuma nosti tulosteen entropiaa `+14,6 %` (`0,499 → 0,572`).

### 3. Kalibrointikoe ja ranking-mittarit purkavat harhan

Testasimme selityksen kahdella riippumattomalla tavalla: lämpötilainvarianteilla järjestysmittareilla (jotka eivät muutu skaalaamalla logitteja) ja erillisellä 40 näytteen kalibrointijoukolla sovitetulla lämpötilaskaalauksella (`T*`).

| Asetus (`n = 60`, `15 535` tokenia, `BF16`) | Lämpötila `T` | Vastaus-`NLL` ↓ | `Top-1 %` ↑ | `Top-5 %` ↑ | `MRR` ↑ | Entropia `H` | `ECE` ↓ |
|---|---:|---:|---:|---:|---:|---:|---:|
| **`p = 3` (raaka)** | 1,000 | 1,0188 | **78,24** | **93,30** | **0,8502** | 0,4994 | 0,0583 |
| `p = 6` (raaka) | 1,000 | 0,9909 | 78,11 | 93,04 | 0,8478 | 0,5723 | 0,0472 |
| `p = 9` (raaka) | 1,000 | 1,0141 | 77,53 | 92,69 | 0,8435 | 0,6065 | 0,0485 |
| **`p = 3` @ `T_match` (sama entropia kuin `p = 6`)** | **1,093** | **0,9777** | **78,24** | **93,30** | **0,8502** | **0,5723** | **0,0426** |
| **`p = 3` @ `T_3*` (erillinen kalibrointi)** | **1,284** | **0,9300** | **78,24** | **93,30** | **0,8502** | 0,7502 | **0,0150** |
| `p = 6` @ `T_6*` (erillinen kalibrointi) | 1,191 | 0,9388 | 78,11 | 93,04 | 0,8478 | 0,7680 | 0,0148 |
| `p = 9` @ `T_9*` (erillinen kalibrointi) | 1,180 | 0,9670 | 77,53 | 92,69 | 0,8435 | 0,8106 | 0,0172 |

Tulokset ovat symmetrisellä parittaisella bootstrap-testillä ja Holm–Bonferroni-korjauksella yksiselitteiset:

- **Järjestysmittarit huipentuvat globaalisti kohdassa `p = 3`:** Kun kaikki 12 kierrosta lasketaan, `p = 3` on paras jokaisella ranking-mittarilla (`Top-1 78,24 %`, `Top-5 93,30 %`, keskimääräinen käänteissijoitus `MRR 0,8502`). `p = 6` jää sen kanssa tilastolliseen tasapeliin (`Top-1 −0,123` prosenttiyksikköä, `95 % LV [−0,517, +0,257]`), ja `p = 9` (`−0,702` py) sekä `p = 12` (`−1,618` py) heikkenevät merkitsevästi.
- **Pelkkä lämpötilakerroin nolla-lisälaskennalla riittää:** Kun `p = 3`:n entropia tasataan täsmälleen `p = 6`:n tasolle yhdellä skalaarilla (`T_match = 1,093`), `p = 3` saavuttaa `NLL 0,9777` vs. raaka `p = 6` `0,9909` (`Δ = +0,0132`, ensisijainen bootstrap `p = 0,114`, Holm `0,228` [ei merkitsevä]; toissijainen merkkitesti `40/60`, Holm `p = 0,027`) täysin ilman 1,75-kertaista lisälaskentaa.
- **Erilliskalibroituna `p = 6`:lla ei ole tilastollista etua:** Kalibroitu `p = 3` (`0,9300`, `ECE = 0,0150`) voittaa raa'an `p = 6`:n merkitsevästi (`Δ = +0,0609`, Holm `p < 0,0005`, `50/60`) ja on kalibroitua `p = 6`:ta (`0,9388`) numeerisesti parempi, joskaan ensisijainen bootstrap-ero ei ole merkitsevä (`Δ = +0,0087`, `95 % LV [−0,0050, +0,0224]`, `boot_p = 0,205`, Holm `0,228`; toissijainen merkkitesti `40/60`, Holm `p = 0,027`). Kalibroitu `p = 9` (`0,9670`) on jo merkitsevästi huonompi (`Holm p = 0,0006`).

Lisäksi 64 päättelyketjun (Chain-of-Thought) tarkastuksessa `p = 6` laski ajattelun päättävän `<|end_message|>`-tokenin todennäköisyyden piste-estimaattia `70,74 % → 63,80 %` (marginaaliset 95 % luottamusvälit menevät päällekkäin, joten raportoimme CoT-erot piste-estimaatteina ilman merkitsevyysväitettä). Tärkeä käytännön huomio on myös se, että kalibrointilämpötila `T*` on nimenomaan **arviointikontrolli**, ei suositus ajolämpötilaksi: `T > 1` laskee mekaanisesti myös oikeiden pysäytystokenien todennäköisyyttä.

### 4. Käytännön rautahavainto: 12-ryhmäinen Hybrid-KV yhdellä RTX 5090:llä

Raportin neljäs havainto koskee suoraan paikallista tuotantokäyttöä yhdellä `32 GiB` RTX 5090 -kortilla (`vLLM`). `Inkling-2-Mini` rekisteröi `vLLM`:ssä 12 yhtenäistä KV-välimuistiryhmää (6 huomiokerrosryhmää ja 6 `INKLING_SCONV_SWA`-tilaryhmää), joiden muistitarve skaalautuu suoraan kerroskäyntien mukaan: `p = 6` (`84` käyntiä vs. `48`) kasvattaa `32 768` tokenin kontekstin KV-vaatimuksen täsmälleen `1,75×` (`4,81 → 8,43 GiB`).

Yllättävä rajoite on `--kv-cache-dtype fp8`: se puolittaa vain 6 huomioryhmää, mutta jättää kaikki 6 `SCONV`-tilaryhmää pakkaamattomiksi (`64 → 64`), joten säästö `32k`-kontekstissa on vain `1,59 GiB` (`8,43 → 6,84 GiB`). Sen sijaan virallinen Blackwell-natiivi `20× NVFP4 + 4× MXFP8` -painoasettelu (`18,24 GiB`) säästää `3,55 GiB` verrattuna `12× MXFP8 + 12× NVFP4` -hybridiin (`21,79 GiB`). Tuo painosäästö kasvattaa `p = 3`:n puhtaan BF16 KV-välimuistin kapasiteetin `1,68`-kertaiseksi (`35 519 → 59 766` tokenia; `vLLM`:n raportoima maksimisamanaikaisuus `32k`-kontekstissa `1,08× → 1,82×`) ja mahdollistaa jopa `p = 6`:n ajon `32 768` kontekstilla puhtaassa BF16 KV-muistissa (`8,70 GiB` käytettävissä).

### 5. Mitä tästä kannattaa ottaa mukaan omiin mittauksiin

Tämä ei ole vain yhden silmukkamallin erikoistapaus. Sama vääristymä voi syntyä missä tahansa arvioinnissa, jossa verrataan kahta arkkitehtuuria, kvantisointia tai päättelysyvyyttä pelkällä kalibroimattomalla perpleksiteetillä tai log-uskottavuudella: lievä kohina tai pehmeneminen voi parantaa ylivarman mallin raakaa NLL-lukua ja näyttää tilastollisesti merkitsevältä parannukselta.

Jos arvioit silmukkamalleja tai testiajan syvyysskaalausta, kolme yksinkertaista sääntöä säästää päivien harharetkiltä:

1. **Raportoi aina erillisellä joukolla lämpötilakalibroitu NLL (`T*`)** raa'an NLL:n rinnalla.
2. **Mittaa aina lämpötilainvariantit ranking-mittarit (`Top-1`, `Top-5`, `MRR`)**, joita pelkkä jakauman litistyminen ei voi kaunistella.
3. **Käytä symmetrisiä tilastotestejä ja määrittele monivertailuperheet etukäteen** — älä todista löydöstä yhdellä testillä ja kumoa sitä toisella.

Koko 9-sivuinen preprint, kaikki raa'at JSON-mittauslokit, 5 kuvaa ja rakenteellinen tarkistusskripti `reproduce_metrics.py` (joka varmistaa automaattisesti jokaisen taulukkosolun 100 % vastaavuuden raakalokeihin alle kahdessa sekunnissa ilman GPU:ta) ovat avoimesti ladattavissa Zenodosta:

- **Preprint ja toistopaketti (`v1.0.3`):** [https://doi.org/10.5281/zenodo.24616991](https://doi.org/10.5281/zenodo.24616991) (`paper.pdf` + `harmonic-mirage-v1.0.3.zip`, CC-BY-4.0 / Apache-2.0)
- **Aiemmat Kataguru Research -julkaisut:** [Systems (`10.5281/zenodo.24445305`)](https://doi.org/10.5281/zenodo.24445305) · [Methods (`10.5281/zenodo.24445840`)](https://doi.org/10.5281/zenodo.24445840)
