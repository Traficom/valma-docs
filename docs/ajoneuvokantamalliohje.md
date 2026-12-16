---
title: Ajoneuvokannan mallin ohjeistus
has_children: true
---

# Ajoneuvokannan malli
Tällä sivulla kuvataan ajoneuvokannan ajamisen kokonaisprosessi.

## Lähtötiedot ja valmistelevat toimepiteet
Ajoneuvokantamallin osalta kaikki olennaiset skriptit löytyvät [valma-fleet](https://github.com/Traficom/valma-fleet)-reposta. Autonomistuksen tarkempi lähtötieto tuotetaan kuitenkin [valma-model-systemin](https://github.com/Traficom/valma-model-system) avulla. Molemmissa ympäristöissä on käyttössä pipenv, mutta vaatimukset paketeille eroavat hieman, joten ajoneuvokannan osalta suositellaan käyettäväksi omaa ympäristöä. Valma-model-systemillä tehtävien autonomistustulosten ajoo voi käyttää olemassa olevaa ympäristöä, mikä model-system on jo otettu käyttöön.

### Kantalähtötietojen ajo
Ensimmäisellä kerralla, tai mikäli ajoneuvokannan lähtötiedot ovat päivittyneet, tulee huomioida ajoneuvokannan lähtötietojen ajo oikeaan formaatiin. Vaikka tämä on valmisteluvaihe, on se esitetty vasta ajoneuvokannan skenaariolaskennan yhteydessä, sillä se käyttää samoja lähtötietoasetuksia.

### Autonomistuksen ajaminen
Autonomistuksen laskenta tehdään zonedata-lähtötietojen avulla, ja se on suositeltavaa tehdä jokaisella saatavissa olevalle poikkileikkausvuodelle. Laskenta tapahtuu seuraavasti:
1. Avaa */Scripts/dev-config.json* -tiedosto ja tarkista, että allamainitut tiedot ovat vastaavasti. Projekti- ja skenaarionimen sekä tuloskansion voi täyttää haluamakseen, se vaikuttaa vain tulosten kansiorakenteeseen. 
```json
"SUBMODEL": "koko_suomi",
"ZONE_DATA_FILE": "polku kyseisen vuoden zonedata.gpkg -tiedostoon"
"OPTIONAL_FLAGS": ["DO NOT USE EMME"]
```
2. Kun json on tallennettu, voidaan ajaa */Scripts/valma_cars.py* (huomioi että model-system-pipenv ympäristö on valittu, jotta kaikki pakettiriippuvuudet on huomioitu).
3. Ajon lopputuloksena skenaarionimen mukaisesta results-kansiosta löytyy tiedosto *xone_car_ownership_by_segment.txt*, jota tarvitaan ajoneuvokannan laskennan lähtötietona
4. Kopioi tiedosto talteen tai nimeä se uudelleen (esim. *zone_car_ownership_by_segment_2023.txt*) käytössä olleen zonedatan vuoden mukaisesti.
5. Toista ylläolevat tiedot kaikkien lähtötietovuosien osalta päivittämällä kunkin vuoden .gpkg-lähtötieto ja ajamalla *valma-cars.py* uudelleen. **Mikäli et edellisessä vaiheessa kopioi tai uudelleennimeä tulostiedostoa, kirjoittaa se seuraavan vuoden ajo sen yli.**
6. Kun kaikki vuodet on ajettu, ota tulostiedostot talteen seuraavaan vaiheeseen.

## Ajoneuvokannan ajaminen
valma-fleet sisältää kaksi erillistä tiedostoa, jotka määrittävät ajossa käytettävät asetukset: *run-config.json* ja *export-config.json*. Repossa on molemmista erillinen .example-versio, jonka rakenne ja sisältö on malliksi oikeanlainen. Kun teet muutoksia tiedostoon, huomioi tallennus ilman .example -osaa, jotta tiedosto luetaan oikein (oletuksena git ei seuraa näitä varsinaisia config -tiedostoja). *run-congig* keskittyy nimensä mukaisesti ajoneuvokanta-ajon parametrien säätämiseen ja *export-config* vastaavasti kannan kehityksen jälkeisten koontitulosten ajamiseen.

Ajomaisen ensivaiheessa tarvittavan *run-config.json* -tiedoston rakenne ja täyttöohjeet on esitetty tällä sivulla, siinä viitatut lähtötiedot (*) parametreineen on eritelty [omalla ohjesivullaan](Ajoneuvokanta_lahtotiedot.md)

| Parametri | Sisältömuoto | Lisätiedot |
| --- | --- | --- |
| SCENARIO_NAME | tekstimuotoinen nimi | Ajattevan skenaarion nimi, vaikuttaa talennuskansion nimeen, esim. VLE 26 |
| POPULATION_SCENARIO | tekstimuotoinen nimi | Ajettevan väestöskenaarion nimi, vaikuttaa VAIN tallennuskansion nimeen, erilaiset väestövaikutukset on lisäksi huomioitava esim. zonedata-viittauksissa |
| START_YEAR | numero (int) | Laskennan aloitusvuosi, 1.0 versiossa käytännössä aina 2026, tulee olla lähtötietoja vastaava |
| END_YEAR | numero (int) | Viimeinen mallinnettava vuosi (esim. ennusteissa 2060), lähtöparametreissä tulee olla tiedot tähän vuoteen asti |
| SNAPSHOT_YEARS | lista numeroita (int) | Vuodet, jolta kustannuslähtötiedot tuotetaan muuhun mallijärjestelmään, esim. [2025, 2030, 2040] |
| RESULTS_FOLDER | kansiopolku | Polku, mihin kaikki tulostiedostot tallennetaan, voi olla sama kaikissa ajoissa, sillä skenaarionimi ja väestöskenaario erotellaan vielä omakseen tämän kansion sisällä |
| ZONEDATAS | dictionary: avain vuosi, arvo tiedotopolku | Lista aluetietoja (zonedata, gpkg), vähintään kaksi, josta ensimmäisen tulee olla ennen lähtövuotta, ja viimeisen viimeistä laskentavuotta vastaava tai myöhempi, mitä usempi tiedosto alku- ja loppuvuoden väliltä on käytössä, sitä tarkemmin tulos voidaan muodostaa |
| OWNERSHIP_DATAS | dictionary: avain vuosi, arvo tiedotopolku | Vastaava kun yllä, mutta edellisen vaiheen alueomistustiedostoille (zone_car_ownership_by_segment, txt), vaatimukset ja rajoitukset kuten ylläolevassa |
| LOADED_FLEET_DATA | kansiopolku | Kansiopolku, jossa lähtötiedoksi saadut ajoneuvokannan lähtötiedot, nimien tulee vastata alkuperäistä |
| STORED_FLEET_DATA | kansiopolku | Kansiopolku, johon lähtötiedot tallennetaan jatkossa, tulee olla eri kuin yllä |
| FUTURE_FLEET_PATH * | tiedostopolku | Excel-tiedosto, joka kuvaa mm. keskimääräisen kantaan tulevan henkilöauton kulutus- ja päästötietoarvot mallin käyttöön |
| OPTIONAL_FLAGS | Lista tekstimuotoisia parametreja | Paikka mahdollisille laskennan lisäparametreille, ei laajamuotoisesti käytössä |
| CAR_COSTS * | tiedostopolku | JSON-tiedosto, jossa on kuvattuna eri automallivarianttien hankintahintojen kehitys |
| FUEL_COSTS * | tiedostopolku | JSON-tiedosto, jossa on kuvattuna eri polttoaineiden kokonaishinnat |
| VAT_LEVELS * | tiedostopolku | JSON-tiedosto, jossa on kuvatta laskennan pohjalla oleva vuosittainen arvonlisäverotaso |
| CAR_TAX_LEVELS * | tiedostopolku | Excel-tiedosto, jossa on kuvattuna auto- ja ajoneuvoverokomponenttien tasot eri mallivuosille |
| AV_PROXY * | tiedostopolku | JSON-tiedosto, jossa on kuvattuna eri automallivarianttien saatavuus ja saatavuuden kehitys |
| MILEAGE_DEVELOPMENT * | tiedostopolku | Excel-tiedosto, jossa on kuvattu katsastustiedoista tuotettu keskimääräinen vuosisuorite iän suhteen eri ajoneuvotyypeille |
| RESULT_AGGREGATION_LEVEL | tekstimuotoinen muuttujanimi | zonedata-aineiston aggregointimuuttuja, jolle autokannan aluejakauma lasketaan, oletuksen county. Mikäli zonedataan on tehty oma ryhmittely (esim. kaupunkiseutu), voidaan tässä viitata siihen, jolloin autojakauma tulee sen mukaisesti. Huomioi mahdollinen kalibrointitarve, mikäli aluetaso poikkeaa |
| TRUCK_UNIT_COSTS * | tiedostopolku | JSON-tiedosto, johon on kuvattu kuorma-autoliikenteen laskennan lähtöoletukset |
| FREIGHT_TYPE_DATA * | tiedostopolku | JSON-tiedosto, johon on kuvattu eri tavaralajien laskentaoletukset |
| FREIGHT_PARAMETERS | tiedostopolku | JSON-tiedosto, jossa kuvattu ajoneuvotyypin-valintamallin laskentaparametrit. Osa lähtötietoja, ei muokkaustarvetta |
| EURO_KEY * | tiedostopolku | JSON-tiedosto, joka kuvaa EURO-päästöluokkien osuudet eri ensirekisteöintivuosina, minkä mukaan mallissa päätellään uuden auton luokitus |
| FREIGHT_TONNAGE_FOLDER | kansiopolku | Tavaraliikenteen mallista tuotetut pituustonnijakaumatiedot, polun tulee johtaa kansioon, jossa eri vuosien tulokset ovat omissa kansioissaan, ja kunkin kansioimenn 4-ensimmäistä merkkiä kuvaa tulosvuotta |
| GOVERNANCE_COST_FACTOR | numero (float) | Tavaralliikenteen kustannuksissa hintoihin lisättävä hallintokulu, arvon tulee olla sama kun tavaraliikenteen mallissa käytetty (oletus 1.15) |
| PASSENGER_CAR_MAINT_COST_KM | numero (float) | Henkilöauton arvioitu huoltokustannus kilometriä kohden (€/km), vaikuttaa suoraan kilometrikustannukseen, oletus 0.0545 |
| PHEV_ELECTRIC_SHARE | numero (float) | Lataushybrien sähkökäytön osuus kustannuslaskennassa, oletuksena 0.35 (= 35 % suoritteessa ajetaan lataussähköllä) |
| VEHICLE_WEIBULL_PARAMETERS | dictionary-rakenne, avain ajoneuvotyyppi, arvo dictoronary-rakenne parametreistä | Poistumafunktiot eri ajoneuvotyypeille, joita käytetään ajoneuvojen poistuman laskentaan. Arvioitu tilastopohjaisesti mallin taustalle (kts. dokumentaatio), mutta muutettavissa mikäli arviot päivittyvät. min_level -parametrillä on mahdollista säätää vuotuista kiertotasoa esim. skenaarioiden välillä |
| ADDITIONAL_FLEET_PARAMETERS * | tiedostopolku | JSON-tiedosto, jossa kuvatut muiden ajoneuvoluokkien mallinnuksen lähtötiedot |

Kun ylläoleva tiedosto on tallennettu nimelle *run-config.json* ja siihen on tehty tarvittavat muutokset sekä korjattu tiedostopolut vastaamaan nykyistä ajoa, voidaan yksittäiset mallin osat ajaa läpi.

### Ensimmäisellä kerralla tarvittavat
Mikäli mallia ajateaan ensimmäistä kertaa, ja ajoneuvokannan lähtötietojen osalta on saatu uudet lähtötiedot, pitää ennen malliajoa ajaa lähtötiedot käsittelevä skripti. Tarkista, että valittuna on valma-fleet python-ympäristö ja aja *valma_import_data.py*. Tämä siirtää lähtötiedot valmistelutuna "STORED_FLEET_DATA" kansioon, mistä ne voidaan jatkossa hakea käyttöön.

### Mallin osien ajaminen
Ajoneuvokannan laskenta tehdään kolmessa osassa: *valma_carfleet.py*, *valma_freightfleet.py* ja *valma_additional_fleet.py*. Tiedostojen laskentajärjestestyksellä ei ole merkitystä, mutta kaikki tiedostot tulee olla ajettuna ennen seuraavaa vaihetta. Ajoissa raskain on *valma_carfleet.py*, jonka kehitysvaiheen ajo 2026-2060 otti n. 15 minuuttia. Kahden muun tiedoston osalta ajoaika on alle minuutin. Kun tiedostot on ajettu läpi, muodostuu tuloskansioon lista tiedostoja, sisältäen mm. kustannustiedot, ajoneuvokannan vuotuisen koostumuksen ja tavaraliikenteen osalta tarkemman jaottelun eri ajoneuvotyypeille tavaralajeissa. Lisäksi ajojen aikaiset log-tiedostot tallentuu tuloskansioon.

**Mikäli** tavoitteena on ajaa useita erilaisia skenaarioita (hinnoittelu, väestö, yms. yhdistelmät), voi tässä vaiheessa käydä muuttamassa *run_config.json* tiedostoon uuden skenaarion mukaiset nimet ja lähtötiedot, ja ajaa nämä kolme vaihtetta kaikille skenaarioille uudelleen.

**Mikäli** tavoitteena on muodostaa uudet hinnoittelulähtötiedot henkilö- ja/tai tavaraliikennemallin käyttöön, voidaan tässä vaihessa ajaa erillinen *valma_road_costs.json*, mikä yhdistää henkilö- ja tavaraliikenteen tiekustannukset yhteen JSON-tiedostoon, jonka avulla voidaan muodoostaa hinnoittleulähtötiedot. Tämä hinnoittelu tapahtuu valma-model-system -repon puolella.

**Mikäli** yhden yksittäisen skenaarion (yleensä perusskenaario) osalta tarvitaan tarkemmat suoritekehitystiedot, mikä tarkoittaa valma-model-system -ajamista, uusilla edellisessä kappaleessa kuvatuilla hintatiedoilla. Seuraavaan vaiheeseen (tulosten koostaminen) voidaan siirtyä vasta tämän ajon jälkeen, tai mikäli perusskenaarion tuottamat suoritekehitystiedot on jo tiedossa.

## Tulosten koostaminen
Tässä vaiheessa tulee tarkistaa, että *export-config.json* -tiedosto on täytetty ajoja vastaavasti. Mallitiedosto löytyy reposta *.example*-lisämääreellä.

| Parametri | Sisältömuoto | Lisätiedot |
| --- | --- | --- |
| BASE_FOLDER | kansiopolku | Polku sen skenaarion tuloskansioon, jolla valma-model-system on ajettu läpi (skenaario, minkä kustannustasolla on laskettu henkilöliikenteen suoritteet) |
| SCENARIO_FOLDER | kansiopolku | Tyhjä, mikäli halutaan ajaa perusskenaarion (yllä määritetty) tulokset ulos. Vaihtoehtoisesti polku sen skenaarion tuloskansioon, jonka tulokset halutaan ajaa. BASE_FOLDER -tiedoston on aina oltava täytetty ja vastattava ajoa, jolla valma-model-system on ajettu, koska skenaariotulokset lasketaan niiden perusteella! |
| EXPORT_CSV | true tai false | Laskentaanko ja tulostetaanko CSV-muotoinen ajoneuvokannan tulostiedosto |
| EXPORT_CONS_CSV | true tai false | Lasketaanko ja tulostetaanko CSV_muotoinen arvio polttoaineen kokonaiskulutuksesta ajoneuvoittain (**työn alla, tulokset vain suuntaa antavia!**) |
| EXPORT_COPERT | true tai false | Lasketaanko ja tulostetaanko COPERT-laskentaa varten muodostettavat lähtötiedot |
| EXPORT_DIAGNOSTICS | true tai false | Tulostetaanko erillisiä tarkistetiedostoja (**pääpaino testauksessa, ei yleistä tarvetta**) |
| EXPORT_ENRICHED_HA | true tai false | Tulostetaanko erillinen henkilöautokannan suoritetiedosto (CSV), jossa esitetty hinnoittelun ja automäärän vaikutus skenaarion ja perusuran välillä |
| SHOW_PLOT | true tai false | Tallennetaanko ylläoleva kuvana |
| EXPORT_VEHICLE_LOGIC | tiedostopolku | JSON-tiedosto, jossa määritellään mm. erilaiset COPERT-ryhmittelyt ja kulutustietooletukset |
| COPERT_TEMPLATE_PATH | tiedostopolku | EXCEL-tiedosto, joka sisältää COPERT-lähtötietojen mukaiset sarakkeet. Käytetään, jotta COPERT-tuloksen tiedot ja sarakejärjestys muoodustuu vastaavaksi |
| COST_ELASTICITY | numero (float) | valma-model-system tulosten pohjalta arvioitu hintajousto henkilöautosuoritteelle. Päivitettävissä tarvittaessa, mutta oletusarvo (-0.43) vastaa VLE 2026 -ajojen aikana havaittua tulosta |
| MILEAGE_CHANGES | dictionary-rakenne, avain vuosi, arvo eri ajoneuvotyypit suoritteineen | Eri ajoenuvoryhmien (icev, bev, phev) suoritetulokset valma-model-system -ajosta. Käytä koikkia saatavilla olevia poikkileikkausvuosituloksia tarkimman arvion saavuttamiseksi. Vuosia voi olla myös useampi, lisää vastaavaan rakenteen mukaisesti uusia vuosia, kunhan avain on aina kyseinen vuosi! Suoritetulokset tallennetaan numerona (int) ja ne kuvaavat päivän kokonaissuoritetta Suomessa (suoraan valma-model-system -tulosten mukaisesti) |

Kun tiedosto on ajettu ja tallennettu, voidaan ajaa läpi *valma-export.py*. Ajossa kestää n. 5 minuuttia ja tulokset muodostuvat skenaarion tuloskansiossa omaan export-alikansioon. Ajon log-tiedosto muodostuu logs-kansioon muiden lokitiedostojen kanssa. Tulostiedostojen listaus ja sisältö on esitetty erikseen [omalla ohjesivullaan](Ajoneuvokanta_tulostiedostot.md).