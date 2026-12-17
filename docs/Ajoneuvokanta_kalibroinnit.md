---
title: Ajoneuvokannan kalibroinnit
parent: Ajoneuvokannan mallin ohjeistus
---

# Ajoneuvokannan malliparametrit ja kalibrointi
Tällä sivulla esitellään ajoneuvokannan malliparametrit ja kalibrointitulokset.

## Ajoneuvojen sijoittelumalli

| Parametri | Arvo | Selite | Kalibrointitermi |
| --- | --- | --- | --- |
| ASC_DIESEL | -0.927084 | | |
| ASC_EV | -2.778516 | | |
| ASC_NEW_M | -1.074867 | | |
| ASC_NEW_L | -1.542638 | | |
| ASC_OLD_M | 0.399294 | | |
| ASC_OLD_L | 1.084257 | | |
| ASC_PHEV | -2.557050 | | |
| ASC_SIZE_L | -0.155280 | | | 
| ASC_SIZE_S | -0.863092 | | |
| B_CHILDREN_LARGE | 0.079491 | Koko vaikuttaa vain tilanteissa jossa taloudessa lapsia |  |
| B_CHILDREN_SMALL | -0.208760 | Koko vaikuttaa vain tilanteissa jossa taloudessa lapsia | |
| B_MIDDLE_DIESEL | 0.281920 | Middle-alue on kaupunki-maaseutuluokituksen mukaiset luokat 3-5 | |
| B_MIDDLE_OLD | 0.412832 | Middle-alue on kaupunki-maaseutuluokituksen mukaiset luokat 3-5+ | MIDDLE_OLD_CORR |
| B_RURAL_DIESEL | 0.467640 | Rural-alue on kaupunki-maaseutuluokituksen mukaiset luokat 6-7 |
| B_RURAL_OLD | 0.668197 | Rural-alue on kaupunki-maaseutuluokituksen mukaiset luokat 6-7 | RURAL_OLD_CORR |
| B_PKS_EV | 0.307154 | PKS-alue on kaupunki-maaseutuluokituksen mukaiset luokat 1-2 pääkaupunkiseudun kunnissa | PKS_EV_CORR |
| B_PKS_OLD | -0.131452 | PKS-alue on kaupunki-maaseutuluokituksen mukaiset luokat 1-2 pääkaupunkiseudun kunnissa | PKS_OLD_CORR |

**Kalibrointi:**  
PKS_EV_CORR = 0.5  
PKS_OLD_CORR = -0.3  
MIDDLE_OLD_CORR = 0.2  
RURAL_OLD_CORR = 0.3

Kuvassa esitetty mallin tulokset kalibroinnin jälkeen. X-akseli kuvaa osuutta vuoden 2025 tilastoissa ja Y-akseli mallin mukaista vuoden 2025 tulosta. Pääkaupunkiseutu eroaa vahvasti muista alueista, minkä vuosi se on käsitelty mallissa omana alueenaan. Muiden polttomoottorien osalta on syytä huomioida, että kalibrointi on tehty kuvassa esitetylle kolmen variantin tasolle. Muiden polttomoottoreiden sisällä bensiinin ja dieselin osuuksien vaihtelu voi olla alueittain tässä esitettyä laajempaa.
  
![Aluemallin tulokset](images/aluetulokset.png)

## Ajoneuvon valintamalli
Laajempi katsaus tuloksiin on esitetty julkaisussa [Estimating Finnish Car Choice Model (Viri & Supponen 2027)](https://doi.org/10.1007/978-3-032-37170-6_116)

| Parametri | Arvo | Selite |
| --- | --- | --- |
| b_acost | -0.000129 | Ajoneuvon käyttökustannus vuodessa |
| b_house_ev | 0.664558 | Kotitalouden tyyppi on omakoti- tai rivitalo, jaetaan alueen jakauman mukaisesti |
| b_house_phevb | 0.387693 | Kotitalouden tyyppi on omakoti- tai rivitalo, jaetaan alueen jakauman mukaisesti |
| b_price | -0.000057 | Ajoneuvon hankintakustannuksen perusosa |
| b_price_inc2 | 0.000022 | Ajoneuvon hankintakustannuksen lisäosa keskitulotasolle |
| b_price_inc3 | 0.000054 | Ajoneuvon hankintakustannuksen lisäosa korkealle tulotasolle |
| b_price_res | 0.000043 | |
| d_fuel_diesel | -0.671774 | Mallista havaittu käyttövoimakohtainen perusosa |
| d_fuel_diesel_2016 | -0.271248 | Estimointiaineistossa tapahtumavuoden mukainen lisäosa käyttövoimaa kohti |
| d_fuel_diesel_2017 | -0.506520 | |
| d_fuel_diesel_2018 | -0.968240 | |
| d_fuel_diesel_2019 | -1.233583 | |
| d_fuel_diesel_2020 | -1.722204 | |
| d_fuel_diesel_2021 | -1.626899 | |
| d_fuel_diesel_2022 | -2.375056 | |
| d_fuel_diesel_2023 | -2.231524 | |
| d_fuel_ev | -10.104578 | |
| d_fuel_ev_2016 | -2.739650 | |
| d_fuel_ev_2017 | 3.634818 | |
| d_fuel_ev_2018 | 4.361645 | |
| d_fuel_ev_2019 | 6.249964 | |
| d_fuel_ev_2020 | 7.213133 | |
| d_fuel_ev_2021 | 7.877907 | |
| d_fuel_ev_2022 | 8.344467 | |
| d_fuel_ev_2023 | 9.512922 | |
| d_fuel_phevb | -4.082099 | |
| d_fuel_phevb_2016 | 1.784320 | |
| d_fuel_phevb_2017 | 1.396888 | |
| d_fuel_phevb_2018 | 2.161381 | |
| d_fuel_phevb_2019 | 2.215422 | |
| d_fuel_phevb_2020 | 2.176664 | |
| d_fuel_phevb_2021 | 2.691287 | |
| d_fuel_phevb_2022 | 2.642878 | |
| d_fuel_phevb_2023 | 2.808904 | |
| d_has_diesel_diesel | 0.921611 | Vaikutus saman käyttövoiman valintaan taloudessa olevan auton perusteella, jaetaan kyseisen alueen ajoneuvokannan mukaisesti |
| d_has_ev_ev | 2.500521 | |
| d_has_petrol_petrol | 0.195949 | |
| d_has_phevb_phevb | 1.134447 | |
| d_make_bmw | 0.402712 | Merkkikohtainen vaikutus, käytetty hintavaikutusarvioiden tukena, mutta estimoinnissa, mutta ei mallinneta |
| d_make_byd | -2.614687 | |
| d_make_citroen | -0.824340 | |
| d_make_cupra | -0.629785 | |
| d_make_dacia | -0.463391 | |
| d_make_ds | -1.099608 | |
| d_make_fiat | -2.030741 | |
| d_make_ford | 0.827151 | |
| d_make_honda | -0.226138 | |
| d_make_hyundai | 0.183949 | |
| d_make_jaguar | -0.475467 | |
| d_make_jeep | -1.651846 | |
| d_make_kia | 0.983709 | |
| d_make_lexus | -2.074820 | |
| d_make_maxus | -0.914769 | |
| d_make_mazda | -0.516350 | |
| d_make_mercedes_benz | 0.927184 | |
| d_make_mini | -1.512685 | |
| d_make_mitsubishi | -0.350475 | |
| d_make_nissan | 0.803090 | |
| d_make_opel | 0.379669 | |
| d_make_peugeot | -0.202573 | |
| d_make_polestar | 1.325402 | |
| d_make_porsche | 0.618981 | |
| d_make_renault | -0.118448 | |
| d_make_seat | -0.446639 | |
| d_make_skoda | 0.644026 | |
| d_make_ssangyong | -2.043543 | |
| d_make_subaru | -0.693412 | |
| d_make_suzuki | -0.413328 | |
| d_make_tesla | 2.747889 | |
| d_make_toyota | 1.426706 | |
| d_make_volkswagen | 0.622304 | |
| d_make_volvo | 1.199750 | |
| d_size_large | -0.170459 |  Ajoneuvon koon perusosa |
| d_size_large_children1 | 0.027169 | Ajoneuvon koon lisäosa kotitalouden lapsimäärän mukaisesti |
| d_size_large_children2 | 0.176152 | |
| d_size_large_children3 | 0.375997 | |
| d_size_medium | 0.215197 | |
| d_size_medium_children1 | 0.072356 | |
| d_size_medium_children2 | 0.166943 | |
| d_size_medium_children3 | 0.183309 | |
    
### Arvio käyttövoimakohtaisen vakion kehityksestä:
Arvio tehty trendiperusteisesti aiempien vuosien havainnoista. Dieselin osuus pidetty vakiona, koska ajoneuvomallien tarjonnan havaittiin vääristävän sen arviointia.

| Parametri | Arvo |
| --- | --- |
|d_fuel_diesel_2024 | -1.4 |
|d_fuel_diesel_2025 | -1.4 |
|d_fuel_diesel_2026 | -1.4 |
|d_fuel_diesel_2027 | -1.4 |
|d_fuel_diesel_2028 | -1.4 |
|d_fuel_diesel_2029 | -1.4 |
|d_fuel_diesel_2030 | -1.4 |
|d_fuel_diesel_2031 | -1.4 |
|d_fuel_diesel_2032 | -1.4 |
|d_fuel_diesel_2033 | -1.4 |
|d_fuel_diesel_2034 | -1.4 |
|d_fuel_diesel_2035 | -1.4 |
|d_fuel_ev_2024 | 9.68604194433766 |
|d_fuel_ev_2025 | 10.2576754220392 |
|d_fuel_ev_2026 | 10.5747808025676 |
|d_fuel_ev_2027 | 11.0468610284248 |
|d_fuel_ev_2028 | 11.4811327389076 |
|d_fuel_ev_2029 | 11.8832055418276 |
|d_fuel_ev_2030 | 12.25752636608 |
|d_fuel_ev_2031 | 12.6076801125119 |
|d_fuel_ev_2032 | 12.936598998177 |
|d_fuel_ev_2033 | 13.2467119724656 |
|d_fuel_ev_2034 | 13.5400536814675 |
|d_fuel_ev_2035 | 13.8183454501672 |
|d_fuel_phevb_2024 | 3.18577146428569 |
|d_fuel_phevb_2025 | 3.36378334523803 |
|d_fuel_phevb_2026 | 3.54179522619042 |
|d_fuel_phevb_2027 | 3.71980710714282 |
|d_fuel_phevb_2028 | 3.89781898809522 |
|d_fuel_phevb_2029 | 4.07583086904756 |
|d_fuel_phevb_2030 | 4.25384274999996 |
|d_fuel_phevb_2031 | 4.43185463095235 |
|d_fuel_phevb_2032 | 4.60986651190469 |
|d_fuel_phevb_2033 | 4.78787839285709 |
|d_fuel_phevb_2034 | 4.96589027380949 |
|d_fuel_phevb_2035 | 5.14390215476188 |

### Käytetyt kalibrointiarvot
Uuden auton hankinnan osalta arvoihin on tehty seuraava lisäkalibroinnit:

| Parametri | Arvo |
| --- | --- |
| d_large_corr_petrol | -0.4 |
| d_large_corr_diesel | 2.0 |
| d_large_corr_phevb | 1.5 |
| d_large_corr_ev | 0.85 |
| d_medium_corr_diesel | 0.5 |
| d_medium_corr_phevb | 0.9 |
| d_fuel_petrol_2024 | 0.20 |
| d_fuel_petrol_2025 | 0.30 |
| d_fuel_petrol_2026 | 0.30 |
| d_fuel_petrol_2027 | 0.30 |
| d_fuel_petrol_2028 | 0.30 |
| d_fuel_petrol_2029 | 0.30 |
| d_fuel_petrol_2030 | 0.30 |
| d_fuel_petrol_2031 | 0.30 |
| d_fuel_petrol_2032 | 0.30 |
| d_fuel_petrol_2033 | 0.30 |
| d_fuel_petrol_2034 | 0.30 |
| d_fuel_petrol_2035 | 0.30 |

### Käytetyn auton valinta
Käytetun auton osalta käytetään vastaavaa mallia kun uuden auton valinnassa, mutta lähtötaso on kohdistettu kalibrointiarvoilla paremmin käytettyjen autojen tilastoja vastaavaksi.

| Parametri | Arvo |
| --- | --- |
| corr_import_diesel | 1.8 |
| corr_import_phevb | 0.6 |
| corr_import_ev | 0.9 |
| corr_import_large_ev | 0.4 |
| corr_import_large_phevb | 0.3 |
| corr_import_large_petrol | 0.4 |
| corr_import_small_ev |-0.2 |
| corr_import_small_petrol |-0.15 |

### Mallin tulokset
Alla on esitetty mallin tuottamat tulokset käyttövoimittain. Tilastoista arvioitu toteuma on esitetty kiinteällä viivalla ja mallin vastaaville vuosille antamat tulokset on esitetty katkoviivalla.  

![Ajoneuvovalintamallin tulokset](images/ajoneuvovalintamallitulos.png)
