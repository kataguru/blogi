---
title: "QuantWise 4.1: Uusi ennätys kielimallien pakkauksessa — 12/12 voittoa ja yksi kokopykälä pois ilman laadun menetystä"
description: "Julkaisimme QuantWise v4.1 -menetelmän Zenodossa (DOI 10.5281/zenodo.25700661). Se on tämän hetken tarkin tunnettu nollapaikkaus-GGUF-kvantisointiputki: 12/12 tavutarkkaa voittoa kovimmista Hugging Face -verrokeista (−19…−32 % pienempi virhe, suomessa jopa −39 %) ja täysi tuki tavalliselle llama.cpp:lle."
date: 2026-12-28 06:00:00 +0200
categories: [tekoäly]
lang: fi
translation_key: quantwise-4-1-zero-patch-gguf-quantization
image: /assets/images/quantwise-v41-hero-banner.jpg
image_alt: "QuantWise 4.1 — Zero-Patch GGUF Quantization, 12/12 Byte-Exact Wins, −39% Finnish KLD, Good · Medium · Small."
---

*Kirjoittanut **Jari Katajisto** (Kataguru Research) · Julkaistu Zenodossa (`v1.0.0`, kaksois-RFC 3161 -aikaleimattu DigiCert + FreeTSA, kaikki 12 skriptiä ja raakadatat mukana): [DOI 10.5281/zenodo.25700661](https://doi.org/10.5281/zenodo.25700661) · Aiemmat osat: [QuantWise v3 (`10.5281/zenodo.25645040`)](https://doi.org/10.5281/zenodo.25645040) · [QuantWise v2 (`10.5281/zenodo.25586970`)](https://doi.org/10.5281/zenodo.25586970)*

Olemme viime kuukausina testanneet kaiken, mitä kielimallille voi tehdä: datan seulonnan, koulutusmenetelmät, parametrit, yksittäisten neuronien leikkaamisen ja kokonaisten asiantuntijaeksperttien kirurgian. Jokainen kokeilu opetti, mitä voidaan parantaa koulutuksella ja mitä ei.

Mutta suurin yksittäinen läpimurto kotikoneiden tekoälyssä tuli paikasta, jota moni piti jo lähes loppuun kaluttuna: **mallin pakkaamisesta (kvantisoinnista)**.

Julkaisimme tänään Zenodossa **QuantWise v4.1** -menetelmän ([DOI 10.5281/zenodo.25700661](https://doi.org/10.5281/zenodo.25700661)). Mittauksissamme se on **tämän hetken tarkin tunnettu pakkausmenetelmä standardille, muokkaamattomalle `llama.cpp` GGUF -formaatille**. Ei mukautettuja ajonaikakoodeja, ei yhtäkään lisätavua, ei hidastusta — täsmälleen samankokoinen tiedosto, joka toimii suoraan tavallisessa `llama.cpp`:ssa ja LM Studiossa.

Tulos täysin näkemättömässä neljän kielen testissä (`98 304` tokenia): **12 / 12 tavutarkkaa voittoa** Hugging Facen kovimmista pakkausmenetelmistä (`LayerFit` ja `FiskQ`) kaikissa kolmessa kokoluokassa:

- **`Good` (`16,74 GiB`):** **`−19,3 %`** pienempi jakaumavirhe (`HumanEval` sama `85,98 %` kuin 59 GiB `BF16`-alkuperäismallilla, **`3,7×` nopeampi**).
- **`Medium` (`12,90 GiB`):** **`−32,3 %`** pienempi virhe tavutarkkaan verrokkiin nähden — ja kokonaiskeskiarvossa jopa **2 gigatavua suuremman** kilpailijan (`14,90 GiB`) edellä.
- **`Small` (`9,05 GiB`):** **`−26,0 %`** pienempi virhe **`4,4×` nopeudella** (`507 tok/s` yhdellä RTX 5090 -kortilla).
- **Suomen kielessä suurin harppaus:** **`−28,3 % … −39,0 %`** pienempi virhe — ja toisessa malliperheessä (`Mistral-5-Nano-95B`, `43,11 GiB`) suomen `Kotus-200` nousi **`+13,0` prosenttiyksikköä** ylittäen jopa 11 gigatavua suuremman virallisen `MXFP4`-mallin.

Käytännössä tämä tarkoittaa yhtä asiaa: **QuantWise 4.1:llä kotikoneessa voi ajaa yhtä kokopykälää pienempää pakkausta ilman, että laatu romahtaa.** Kun tämä yhdistetään nopeaan paikalliseen ajomoottoriin (kuten `llama.cpp`:hen ja omaan `Basalt`-palvelimeemme), kotikoneista ja pienistä työasemista tulee todellisia haastajia kaupallisille pilvipalveluille.

---

## 1. Miksi tämä lyö rataennätyksen — Formula 1 -sääntö

Formula 1 -sarjassa kaikki tallit toimivat samojen fysiikan lakien ja samojen sääntöjen sisällä. Perusosat ja teoriat ovat kaikkien saatavilla. Silti yksi auto lyö rataennätyksen ja muut jäävät sekuntien päähän.

Sama pätee avoimeen tekoälyyn. Kvantisoinnin rakennuspalikat — ortogonaaliset kierrot (*QuIP*, *QuaRot*, *FlatQuant*), toisen kertaluvun korjaus (*GPTQ*) ja lohkoskaalojen tislaus (*EfficientQAT*, *LayerFit*) — ovat julkista tiedettä. Mutta kukaan ei ollut rakentanut niistä yhtenäistä, nollapaikkaus-GGUF-putkea, joka ratkaisee samanaikaisesti neljä modernien hybridimallien kipupistettä.

QuantWise v4.1 yhdistää kolme vaihetta saumattomaksi ketjuksi ja eliminoi neljä virhelähdettä, joihin lähes kaikki muut pakkaukset kompastuvat.

---

## 2. Neljä ratkaisua, joista etumatka syntyy

Päätestimallina oli Nvidian `Nemotron-Labs-Cascade-3-30B-A3B` (`31,58` miljardia parametria, `58,84 GiB` alkuperäisenä `BF16`-tarkkuutena), joka yhdistää Mamba2-tilamallin, huomio- eli Attention-kerrokset ja `23 × 128` asiantuntijaverkkoa (*Mixture-of-Experts*, MoE). Mallin sisäinen leveys on `2 688`, joka ei ole kahden potenssi — ja juuri siksi tavanomaiset kiertomenetelmät eivät siihen taivu.

1. **Tarkka Paley-Hadamard-kierto `FP64`-tarkkuudella:** Yksittäiset piikkiarvot painomatriiseissa pilaavat pakkauksen, koska yksi piikki venyttää koko lohkon skaalan. Koska `2 687` on alkuluku, leveydelle `2 688` saadaan täysin tasainen Paley-Hadamard-matriisi (`H_2688`, `29,3 %` matalampi huippuarvo kuin DCT-Kronecker-kierrolla). Kun kierto taitellaan sisään `FP64`-tarkkuudella kaikilla 52 kerroksella (mukaan lukien kaikki 23 MoE-reititintä), malli pysyy matemaattisesti identtisenä (`max|Δlogit| = 1,40 × 10⁻⁶`, `100 %` sama sanavalinta) — kun taas huolimaton `BF16`-taittelu ruiskuttaa `0,039–0,078` virheen jo ennen pakkausta. Pelkkä kierto leikkasi vakio-`IQ4_NL`:n virhettä **`−17,3 %`** ilman lisätavuja.
2. **Suuren kattavuuden `ReLU²`-Ridge + Cholesky-GPTQ + jälkikiillotus (`d*`):** Jokaiselle `2 944` ekspertille ajettiin suuren kattavuuden Cholesky-GPTQ (jopa `24 000` tokenia/ekspertti, mediaani `12 711`), neliöidyn ReLU-aktivoinnin (*ReLU²*) epälineaarinen Ridge-ratkaisu samalla kaarevuusmatriisilla (Hessian) sekä lopuksi lohkoskaalan kiillotus (`d*`). Peräti **`2 943–2 944 / 2 944`** eksperttiä parani jokaisessa kokoluokassa.
3. **93 sekunnin runkopäivitys (116 aina aktiivista matriisia):** Pelkkien MoE-eksperttien optimointi jätti `16,74 GiB` -mallin vielä kilpailijan taakse. Tavutason tarkastus näytti juurisyyn heti: mallin **116 aina aktiivista runkomatriisia** (Mamba2, Attention, jaetut ekspertit) kulkevat 100 % sanoista läpi, ja ne olivat yhä vakiopakkauksessa. Yksi `93,2` sekunnin GPU-ajo paransi **`116 / 116`** matriisia (Attention `−86,8 %`, Mamba2 `−51,4 %`, jaetut ekspertit `−48,8 %`) ja pudotti koko mallin virhettä **`−32,8 %`** suoraan kilpailijan ohi.
4. **Skaalariippumaton lohkoskaalojen tislaus (`d = d₀ · (1 + δ)`):** Matalilla biteillä (`Medium` ja `Small`) kokonaislukukoodit lukittiin ja pelkät `fp16`-lohkoskaalat tislattiin `BF16`-opettajaa vasten. Koska `IQ4_NL`-skaalat ovat `~100×` pienempiä kuin `Q2_0`-skaalat, kertolaskumuoto poisti ensimmäisen askeleen räjähdyksen ja leikkasi virhettä vielä **`−17,1 %`** (`Small`) ja **`−10,3 %`** (`Medium`). `16,74 GiB` -tasolla vaihe 3 ei enää auttanut yleistymistä, joten se jätettiin `Good`-tasosta pois.

![52 kerroksen Paley-kierron tarkkuus ja 93 sekunnin runkopäivityksen KLD-pudotus](/blogi/assets/images/quantwise-v41-mechanisms.png)

*Kuvio 1: Vasemmalla `FP64*` Paley-kierron tarkkuus kaikilla 52 kerroksella vs. naivi `BF16`-taitteluansa (`↓` pienempi = tarkempi). Oikealla `16,74 GiB` -mallin vaiheittainen virheen pudotus suoraan `LayerFit-IQ4_NL`-rajan alle (`93,2 s` runkopäivitys).*

---

## 3. Tulokset käyrinä: 12 / 12 tavutarkkaa voittoa — suomi voittaa eniten

Jotta tuloksia ei voi selittää kalibrointiaineiston läheisyydellä, rakensimme täysin näkemättömän **Fresh-48**-testisarjan (`48 × 512 = 24 576` tokenia per kieli, yhteensä `98 304` tokenia, `0 %` 12-grammi-päällekkäisyys) — ja neljänneksi kieleksi **saksan (`DE`), jota ei ollut kalibrointiaineistossa yhtäkään sanaa**. Kaikkien verrokkien SHA-256-tarkistussummat lukittiin Hugging Facen tuoreinta (`27.12.2026`) julkaisua vasten.

Huomio mittarista: **KLD** (Kullback–Leibler-divergenssi) mittaa jakaumapoikkeamaa alkuperäisestä `BF16`-mallista (`↓` pienempi = uskollisempi alkuperäiselle). Tehtäväkyky mitattiin erikseen koodi-, päättely- ja kielitesteillä.

![QuantWise 4.1 Fresh-48 Pareto-rintama vs. LayerFit, FiskQ ja vakio-IQ4_NL](/blogi/assets/images/quantwise-v41-pareto-fresh48.png)

![Fresh-48 kielikohtaiset KLD-, koodaus- ja nopeuskäyrät](/blogi/assets/images/quantwise-v41-domains-and-speed.png)

*Mittausasetukset: `llama.cpp b13709`, `1× RTX 5090 (32 GiB)`, `-ngl 99 -c 512 --chunks 48 -fa on` (`12 240` pisteytettyä sijaintia/kieli vs. virallinen `Cascade-3-Unrot-BF16.gguf`). Koodaus: `HumanEval / HumanEval+` (`n=164`, ahne `T=0,0`, päättely pois). Nopeus: `llama-bench -p 512 -n 128 -r 5` (`BF16` 3 GPU:lla `-ts 26/26/12`). Suunta: KLD `↓` pienempi parempi; HumanEval ja `tok/s` `↑` suurempi parempi.*

Käyrät kertovat yhdellä silmäyksellä kolme keskeistä tulosta:

1. **Vihreä käyrä kulkee punaisen alapuolella joka ikisessä pisteessä (`12 / 12` voittoa):** Myös kalibroinnista täysin puuttuvassa **saksassa (`DE`)** virhe putosi `−7,5 %` (`Good`), **`−25,3 %`** (`Medium`) ja `−10,5 %` (`Small`). Etu on geometriaa, ei testiaineiston sovittamista.
2. **Suomi nousee kaikkein eniten (`−28,3 % … −39,0 %`):** Rikkaasti taipuva pieni kieli kärsii huonosta pakkauksesta ensimmäisenä — ja voittaa tarkasta pakkauksesta eniten. `Medium`-tason `12,90 GiB` QuantWise 4.1 lyö tavutarkan `LayerFit-Q2_0_M`:n `HumanEval+`-koodauksessa **`+3,05` prosenttiyksiköllä** (`79,88 % vs. 76,83 %`) ja yltää 4 kielen keskiarvossa jopa **2 gigatavua suuremman** `14,90 GiB` kilpailijan (`LayerFit-Q2_0_L`) ohi.
3. **`3,7×–4,4×` nopeampi kotikoneella:** `58,84 GiB` `BF16` vaatii 3 näytönohjainta ja rullaa `116 tok/s`. `QuantWise 4.1` mahtuu yhdelle kortille (`12–16 GiB` korteille `Medium`/`Small`, `24–32 GiB` korteille `Good`) nopeudella **`426–507 tok/s`** — `Good`-tason säilyttäessä täsmälleen `BF16`:n `85,98 %` `HumanEval`-tason.

---

## 4. Siirto toiseen malliperheeseen: `Mistral-5-Nano-95B`

Varmensimme siirrettävyyden täysin eri arkkitehtuurilla: `mistralai/NemoChonk-Nano-95B-A7B-Preview` (`95,2 B` parametria, `6,7 B` aktiivista, virallinen natiivi `MXFP4` `54,04 GiB`).

Ulostulopuolen **Option D** -Kronecker-Hadamard-kierto (`H_768 = H_12^(Paley) ⊗ H_64^(Sylvester)`) jätti mallin natiivit `MXFP4`-syöttöpainot koskemattomiksi ja puristi koon **`43,11 GiB`:iin** ilman yhtään uutta kalibrointiajoa.

![Mistral-5-Nano-95B Option D kyvykkyys- ja nopeusvertailu](/blogi/assets/images/quantwise-v41-mistral95b.png)

*Mittausasetukset: `llama-server b13709`, `2× RTX 5090`, `-ts 24,24`, `ctx = 32 768`, `mmproj BF16` päällä, `Euro-120` kielivuoto `0/120` kaikilla kolmella mallilla. Suunta: tarkkuus (`%`) ja nopeus (`tok/s`) `↑` suurempi parempi.*

Suomen `Kotus-200` harppasi **`+13,0` prosenttiyksikköä** (`56,5 % → 69,5 %`) — ylittäen jopa 11 gigatavua suuremman virallisen `MXFP4`-mallin (`65,0 %`) — samalla kun `GPQA-198` osui täsmälleen natiivin `75,76 %` tasolle **`+38 %` nopeammin** (`169,6` vs. `122,9 tok/s`).

---

## 5. Vahvalla tuloksella on varaa täyteen rehellisyyteen (*Zero File-Drawer*)

Juuri siksi, että kokonaistulos on selvä, raportoimme myös jokaisen reunaehdon ja hylätyn kokeen yhtä avoimesti. Ennen julkaisua käsikirjoitus altistettiin kahden erillisen kielimallin (*Claude Opus 5.6* ja *Qwen4-Max*, tekstitarkastus — ei akateeminen vertaisarviointi) kovalle ristikuulustelulle. Molemmat vaativat ensimmäiseen luonnokseen suuria korjauksia (`MAJOR REVISIONS`), ja kaikki vaaditut lisämittaukset — Fresh-48 saksan kielellä, tavutarkka `LayerFit-Q2_0_M`, `BF16`-nopeus ja kaikki 12 skriptiä — rakennettiin suoraan `v1.0.0`-pakettiin.

- **`GPQA-Diamond @ 16k` `Cascade-3`:lla (`58,08 %` vs. `LayerFit` `64,14 %`):** Pitkässä tiedepäättelyssä (`16k` kontekstiraja, yksi ajo, nollapiste kesken jääneistä vastauksista) `QuantWise v4.1 16,74 GiB` jäi `−6,06` prosenttiyksikköä `LayerFit`:stä (korjaamaton McNemar `p = 0,029`, monivertailukorjattu Holm `p = 0,116`). Ero tuli kesken jääneistä ketjuista (`66,7 %` vs. `72,2 %` valmiiksi; valmiiden tarkkuus `87,1 %` vs. `88,8 %`). Ilmiö vahvistaa tuoreen kirjallisuuden havainnon matalien bittien päättelyketjujen venymisestä (*token inflation*) ja mitataan erikseen `32k–64k` monisiemenajolla.
- **Hylätyt kokeet:** Neliöidyn ReLU:n SmoothQuant + permutaatio (`S2 + P2`) hävisi `2 939 / 2 944` ekspertillä (`+20,3 %` pahempi virhe), ja lohkoskaalan kiillotus Cholesky-silmukan *sisällä* räjäytti virheen `+471,5 %` — siirto silmukan *jälkeen* käänsi hyväksynnän tasolle `128/128`.
- **Pienet miinukset:** `Cascade-3 16,74 GiB`:ssä oli `1/120` kielivuoto (`Euro-120`) vs. `0/120` alkuperäisellä, ja `Mistral-5-Nano-95B`:ssä `FI-Coder-20` oli `18/20` (`90 %`) vs. `20/20` sekä englannin KLD `+4,3 %`.

---

## 6. Uusi standardi käytäntöön: `Good`, `Medium` ja `Small`

Tästä päivästä alkaen **QuantWise 4.1 on vakiopakkausmenetelmämme kaikissa tulevissa julkaisuissa** (ellei jokin arkkitehtuuri teknisesti vaadi poikkeusta).

Jotta lukijan ei tarvitse arvailla kryptisiä kvanttinimiä (`IQ3_XXS/IQ4_NL`, `Q2_0_M`), luokittelemme mallit jatkossa kolmeen selkeään tasoon:

- **`Good` (~4,2–4,6 bittiä/parametri):** Lähes häviötön huippulaatu, `BF16`-tason koodi ja kieli (~`3,7×` nopeampi).
- **`Medium` (~3,2–3,6 bittiä/parametri — paras hinta-laatusuhde):** Mahtuu yhtä pykälää pienempään näytönohjaimeen ilman kielen tai koodin hajoamista.
- **`Small` (~2,0–2,6 bittiä/parametri):** Maksimipuristus ja yli `4×` nopeus `BF16`:een nähden — kestää kasassa siellä, missä tavalliset 2-bittiset mallit hajoavat.

Juuri nyt klusterillamme valmistuvat yön yli seuraavat QuantWise 4.1 -julkaisut sekä `Agent-Venus-125BA6B`:stä (`Medium` + `Good`) että `DeepSeek-V4.1-Flash-1214`:stä.

---

## 7. Tutkimus, koodit ja aikaleimat

- **Zenodo-julkaisu (`v1.0.0`, PDF + 12 Python-skriptiä + molemmat tarkastusraportit + SHA-256 + DigiCert & FreeTSA RFC 3161 -aikaleimat):** [DOI 10.5281/zenodo.25700661](https://doi.org/10.5281/zenodo.25700661) · [zenodo.org/record/25700661](https://zenodo.org/record/25700661)
- **Aiemmat Kataguru-tutkimukset:**
  - *QuantWise v3 (`ReLU²` polariteetti)*: [DOI 10.5281/zenodo.25645040](https://doi.org/10.5281/zenodo.25645040)
  - *QuantWise v2 (`DeepSeek-V4.1 MXFP4`)*: [DOI 10.5281/zenodo.25586970](https://doi.org/10.5281/zenodo.25586970)
  - *Kide V2 / SPITTAKE (Osa I)*: [DOI 10.5281/zenodo.25297127](https://doi.org/10.5281/zenodo.25297127)
  - *Two-Layer Script-Bleed Suppression (`Qwen4` Paper III)*: [DOI 10.5281/zenodo.25027680](https://doi.org/10.5281/zenodo.25027680)
  - *Deep-Thinking Geometry (`EXP-0022`)*: [DOI 10.5281/zenodo.24967532](https://doi.org/10.5281/zenodo.24967532)
  - *Qwen4 Selective Uncensoring (`v1.1.0`)*: [DOI 10.5281/zenodo.24964375](https://doi.org/10.5281/zenodo.24964375)
  - *Kataguru-ATLAS v2.1.0*: [DOI 10.5281/zenodo.24797433](https://doi.org/10.5281/zenodo.24797433)
  - *The Harmonic Mirage*: [DOI 10.5281/zenodo.24616991](https://doi.org/10.5281/zenodo.24616991)
  - *Functional Locality in Sparse MoE*: [DOI 10.5281/zenodo.24445840](https://doi.org/10.5281/zenodo.24445840)
  - *Kernel-Level MoE Non-Determinism*: [DOI 10.5281/zenodo.24445305](https://doi.org/10.5281/zenodo.24445305)
