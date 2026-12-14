---
title: Lähtötietojen rakenne
parent: Ajoneuvokannan mallin ohjeistus
---

# Ajoneuvokantamallin lähtötiedot ja tiedostorakenne
Tällä sivulla on listattu erilliset lähtötiedot, joita ajoneuvokantamalli käyttää, sekä erilaiset mahdollisuudet ja vaikutukset niiden variointiin. Ajossa suoraan tarvittavat *run-config.json* ja *export-config.json* -tiedostot on kuvattu osana ajoneuvokantamallin ajamisen ohjeistusta.

## JSON-tiedostot

### additional_fleet.json
Tiedosto kuvaa, miten muut ajoneuvoluokat (pakettiautot, bussit, mopot, moottoripyörät ja L-luokan kevyet ajoneuvot) käsitellään mallissa. Ajoneuvoluokkien nimien tulee pysyä samana jos tiedostoa muokataan. Tiedoston rakenne on seuraava:

| Parametri | Sisältömuoto | Lisätiedot
| --- | --- | --- |
| annual_new | dictionary-rakenne, avain ajoneuvoluokka, arvo määrä (int) | Kuvaa keskimääräistä kantaan tulevien ajoneuvojen vuosittaista määrää (uudet ja käytettynä maahantuodut yhteensä). Määrä on muutettavissa skenaarion mukaan. |
| fleet_size | dictionary-rakenne, avain ajoneuvoluokka, arvona sisäinen dictionary, jossa vuosi ja määrän kehitys (float) | Kuvaa kokonaiskannan kehitystä luokittain. Kannan kokonaismäärä annetaan aina suhdelukuna edellisestä vuodesta. |
| bev_levels | dictionary-rakenne, avain ajoneuvoluokka, arvona S-käyrän parametrit. | S_K kuvaa S-käyrän jyrkkyyttä, joka on arvioitu henkilöliikenteen ennusteen pohjilta lähtötiedoissa. S_MIDPOINT kuvaa S-käyrän keskikohtaa (vuosi jolloin 50 % ylittyy). |
| CO2_target | dictionary-rakenne, avain ajoneuvoluokka, arvo lista tavoitevuosista | vuosi kuvaa tavoitevuotta, mikäli tavoite ei täyty, kiristetaan mallissa siirtymää kolmen edellisen vuoden aikana. level on uusien ensirekisteröintien tavoiteltu CO2-taso ja non_ev_est -arvo kuvaa keskimääristä muun kuin täyssähköisen uuden ensirekisteröinnin laskennallista CO2-arvoa, jota käytetään vuotuisen keskipäästötason arviointiin. Ennusteessa toteutettu luokalle N1, mutta voidaan huomioida myös muilla ajoneuvoluokilla vastaavasti (jotka lasketaan osana valma_additional_fleet.py -skriptiä). |
| statistical_age_div_not_new | dictionary-rakenne, avain ajoneuvoluokka, arvo ei-uusien ajoneuvojen ikä (int) ja osuus (float) | Kuvaa, minkä ikäisiä käytettyjä ajoneuvoja malli huomioi laskennassa mukaan ajoneuvoluokittain, ikä kuvaa minkä ikäisenä käytetyt ajoneuvot malliin huomioidaan ja sen arvo, mikä osuus tälle iälle annetaan. Loppuosuus arvioidaan olevan uusia autoja. Vaikka esimerkkitiedostossa on esitetty vain yksi ikä per ajoneuvoluokka, voi sisäinen dictiorany-rakenne sisältää myös useamman eri vuosi - osuus -yhdistelmän. Mikäli ajoneuvoluokkaa ei ole erikseen määritelty, käytetään "Other" -ryhmän arvoja. |
| statistical_dp_div_not_diesel | dictionary-rakenne, avain ajoneuvoluokka, arvo eri käyttövoimaratkaisut ja niiden osuudet | Kuvaa, mitä muita kun diesel- tai sähkökäyttöisiä ajoneuveoja huomioidaan mukaan. Osuudet ilmoitetaan suhteessa ei-täyssähköisiin, eli täyssähköisen osuuden kasvaessa myös tämä osuus pienenee. 2025_start kuvaa mikä on osuus (ei-täyssähköisistä) vuonna 2025 ja annual_change kuvaa, mikä on muutos prosenttiyksikköinä tuleville vuosille (0.0 = pysyy samassa tasossa). Loppuosuus arvioidaan dieselinä, ja mikäli ajoneuvoluokalle on määritetty tyhjä sisältö, arvioidaan kaikki ei-täyssähköinen dieselinä. Vastaavasti mikäli ajoneuvoluokkaa ei ole erikseen määritelty edes tyhjänä, käytetään "Other" -ryhmän arvoja. |
| LAM | numeroarvo | Muiden ajoneuvojen poistumanopeutta kuvaavan Weibull-funktion parametri. LAM-arvo määrittää keskikohdan sijaintia |
| K | numeroarvo | Muiden ajoneuvojen poistumanopeutta kuvaavan Weibull-funktion parametri. K-arvo määrittää keskikohdan jyrkkyyttä |

### av_proxy.json
Tiedosto kuvaa, miten eri kokoluokan ajoneuvojen saatavuusrajoitteet käsitellään. Ennusteessa arvioitu kohdalleen. Varsinainen täydellinen rajoite (esim. 2035 polttomoottoriautojen kielto) toteutetaan kuitenkin eri menetelmällä. JSON-rakakenteessa av_proxy -arvo kuvaa saatavuutta. Maksimiarvo on 1.0 joka tarkoittaa, että rajoituksia ei ole, ja 0.0 tarkoittaa että rajoitus lasketaan maksimivaikutuksen mukaisesti. Mallimerkinnän jälkimmäinen osa (S, M, L) kuvaa ajoneuvon kokoluokkaa.

### car_prices.json
Tiedosto kuvaa laskennassa käytössä olevien ajoneuvojen kokonaishintoja vuosittain. Hinta on ilmoitettu autoverollisena ja se on muokattavissa laskentaan. Avain (kaksi numeroa) kuvaa, mitä ajoneuvovarianttia hintatieto kuvaa. Ensimmäinen numero kertoo käyttövoiman (1 = Bensiini, 2 = Diesel, 3 = PHEV, 4 = Täyssähkö) ja toinen numero kuvaa kokoluokkaa (1 = pieni, 2 = keskikokoinen, 3 = iso). Eli esimerkiksi 41 on pieni täyssähköauto ja 23 on iso dieselauto. *Arvo 99 on mukana kuvaamassa puuttuvia tietoja, mutta sillä ei toistaiseksi olle mallin näkökulmasta merkitystä*.

### EURO_key.json
Tietosto kuvaa, miten eri ajoneuvoluokissa lasketaan EURO-päästöluokkien osuudet eri vuosien ensirekisteröinnistä. truck-arovoja käytetään kuorma-autojen ja linja-autojen osalta ja van-arvoja N1-luokan pakettiautoille. Henkilöautojen osalta rakenne on kuvattu uusien autojen teknisten tietojen kanssa, ja L-luokan osalta *export_vehicle_logic.json* -tiedostossa.
Vuosi kuvaa uuden auton ensirekisteröintivuotta. Mikäli arvona on vain yksi EURO-päästöuokkavaihtoehto, annetaan sille osuudeksi 1.0 ja se annetaan jokaiselle vuoden ajoneuvolle. Mikäli vuonna tapahtuu siirtymä ensirekisteröinneissä luokasta toiseen, voidaan syöttää useampi arvo, ja kuvata niiden keskinäinen osuus. Esim. 0.67 ja 0.33 kuvaa tilannetta jossa edellinen EURO-päästöuokka on voimassa n. 2/3 vuodesta, ja uusi tulee voimaan viimeiselle kolmannekselle. Malli jakaa autot EURO-päästöluokkiin tässä suhteessa.

### export_vehicle_logic.json
Tiedosto kuvaa pääosin export-vaiheessa tarvittavat lähtöoletukset. Jotka voidaan jakaa 7 eri osa-alueeseen.  
  
**VEHICLE_CLASS_CONFIG** kuvaa pitkälti, miten kyseinen ajoneuvoluokka jaetaan COPERT-ajonevuoluokkia vastaavaksi.
- standard_vehicle_type: mitä ajoneuvokantamallin ajonevuoluokkaa jako vastaa
- comnsumption_vehicle_type: minkä ajoneuvoluokan kulutustietoja käytetääm
- copert_category: millä nimellä luokka tulee COPERT-tulosteeseen
- copert_segment_shares: mill osuuksilla ajonevuoluokka jaetaan eri COPERT-segmentteihin
- mileage_lookup: minkä nimistä saraketta suoritelähtötiedoista käytetään ajoneuvoluokalle
- euro_system: minkä EURO-luokan arvoja käytetään  
  
**MOTIVE_POWER_CONFIG** kuvaa päästötietojen ja henkilöliikenteen skaalauksen lähtöarvoja
- variant: mihin kolmesta luokasta (icev, bev, phev) käyttövoima lasketaan henkilöliikenteen suoritteissa
- mileage_lookup: mitä saraketta käytetään suoritelähtötiedoista kyseisen luokan henkilöautoille
- copert: millä nimellä käyttövoimaa kutsutaan COPERT-aineistossa
- consumption_group: Mille polttoaineelle kulutus lasketaan jos tuotetaan kulutusarvioaineisto
- is_electric: true/false -muuttuja kuvaamaan onko kyseessä täyssähkö
- is_phev: true/false -muuttuja kuvaamaan onko kyseessä ladattava hybridi  
  
**EURO_CLASS_ALIASES** kuvaa EURO-luokkien erilaiset kirjoitusasut aineistojen välillä. Korjaa, mikäli spesifille luokalle esiintyy useaita eri kirjoitusmuotoja aineistossa.  
  
**EURO_CLASS_CONFIG** kuvaa miten eri EURO-luokat ryhmitellään COPERT-aineistossa ja millaista kulutuskerrointa niissä käytetään polttoaineenkulutusarvion tuottamisessa.
- copert_light: ryhmä, johon päästöuokka kuuluu kevyiden ajoneuvojen osalta COPERT-aineistossa
- copert_heavy: ryhmä, johon päästöuokka kuuluu raskaiden ajoneuvojen osalta COPERT-aineistossa
- consumption_factor: päästökerroin, joka kertoo, miten ryhmän päästöt lasketaan suhteessa Euro 7 / VII -luokan päästöihin.  
  
**CONSUMPTION_BASE** kuvaa miten eri ajoneuvojen varianttien kulutus lasketaan polttoaineenkulutusarvioissa.
- fuel: kuvaa eri polttoaineiden kulutuksen
- electricity: kuvaa sähkövariantin kulutuksen  
  
**COPERT_TEMPLATE_RULES** kuvaa mikäli COPERT-aineistossa puuttuu sopiva polttoaineluokitus, ja ajoenuvot jostain polttoaineryhmästä halutaan yhdistää olemassaoleviin. Esim. etanoli-flexfuel -autot osaksi bensiiniautojen määärä.
- fuel_aliases: avain kuvaa ajoneuvokannassa esiintyvää käyttövoimaa, ja sen arvo kuvaa, mihin ryhmään se COPERT-tulosteessa sijoitetaan  
  
**L_CATEGORY_EURO_RULES** kuvaa miten L-luokan ajoneuvojen EURO-luokat käsitellään vuosien suhteen koonnissa.
- start_year: ensimmäinen käyttöönottovuosi, jolta päästöluokkaa käytetään laskentaan (null-arvo kuvaa, että alarajaa ei ole, vaan sääntö kattaa kaikki vuodet ennen ylärajaa)
- end_year: viimeinen käyttöönottovuosi, jolta päästöluokkaa käyteteen laskentaan (null-arvo kuvaa, että ylärajaa ei ole, vaan sääntö kattaa kaikki vuodet alarajan jälkeen)
- copert_euro_standard: päästöluokan nimi COPERTin käyttämässä muodossa

### freight_parameters.json
Tiedostosta luetaan ajoneuvotyypin valinnan parametrit. Arvot on estimoitu osana mallin kehitystä, ja niihin ei kohdistu muokkaustarvetta.

### freight_type_data.json
Kuvaa tavararyhmien nimet ja koodit tavaraliikenteen mallia vastaavaksi. Lisäksi määrittää jokaisen tavaralajin laskennassa käytettävän empty_share -osuuden, jonka tulee olla tavaralajeilla vastaava kun tavaraliikennemallissa.

### fuel_prices.json
Kuvaa polttoaineiden verolliset kokonaishinnat mallin laskentavuosina. Tulee olla täytettynä vähintää kaikille mallin ajovuosille, ylimääräiset vuodet jätetään huomioimatta. Polttoaineen nimen tulee pysyä samassa muodossa.

### truck_uc.json
Kuvaa tavaraliikennemallissa käytettien eri ajoneuvotyyppien perustiedot laskentaan (N2, KAIP, 40t, 64t, 76t). Ajoneuvoluokille esitetään seuraavat tiedot:

| Parametri | Sisältömuoto | Lisätiedot
| --- | --- | --- |
| diesel_cons | numero (float) | Uuden ajoneuvojen oletettu keskimääräinen dieselinkulutus (l/100km) |
| elec_cons | numero (float) | Uuden sähköajoneuvon oletettu keskimääräinen sähkönkulutus (kWh/km) |
| hour_cost | numero (float) | ajoneuvon tuntikustannus |
| day_cost | numero (float) | ajoneuvon päiväkustannus (dieselvaihtoehto) |
| day_cost_multiplier | numero (float) | kerroin, jolla ajoneuvon päiväkustannus huomioidaan ajoneuvotyypin valinnassa, oletus 0.5 |
| ev_day_multiplier | dictionary-rakenne, avain vuosiluku, arvo kerroin | kuvaa, millä kertoimella täyssähkön päiväkustannus (kuvaa hankintaa ja omistusta yms. kuluja) arvioidaan suhteessa dieseliin tarkasteluvuonna. Tarkasteluvuosien väliset arvot lasketaan lineaarisesti tiedossa olevan edellisen ja seuraavan pisteen perusteella. |
| EV_RANGE | dictionary-rakenne, avain vuosiluku, arvo matkapituusmaksimi | kuvaa, mille matkoille täyssähkövaihtoehto nähdää realistisena annettuna tarkasteluvuonna. Tarkasteluvuosien väliset arvot lasketaan lineaarisesti tiedossa olevan edellisen ja seuraavan pisteen perusteella. |
| EV_capacity_ratio | numero (float) | kerroin, jonka avulla huomioidaan täyssähköajoneuvon vähäisempi kantavuus kustannuseroa arvioidessa. Kuvaa paljonko sähkökuorma-auton maksimikapasiteetti on suhteessa dieselvaihtoehtoon. Oletus 1.0 tulkitaan, mikäli parametriä ei ole asetettu. |
| S_curve_delay | numero (float) | Mahdollinen vuosipoikkema, jonka verran kyseisen kuorma-autotyypin sähköistymisen S-käyrän keskikohta poikkeaa yleisesti kuorma-autoille käytetystä S-käyrästä. Oletus 0.0 tulkitaan, mikäli parametriä ei ole asetettu. |
| repair_part_maintenance | numero (float) | Laskennassa ajoneuvoluokalle käytetty huolto- ja ylläpitökustannus (€/km) |
| load_time | numero (float) | Auton lastaukseen ja purkuun käytetty aika tunteina. Käytetään terminaalikustannuksen arviointiin. |
| cardays | numero (int) | Autopäivien määrä, käytetään kustannusten jyvittämiseen |
| hours_per_year | numero (int) | Käyttötuntien määrä, käytetään kustannusten hyvittämiseen |
| mileage_per_year | numero (int) | Luokan keskimääräinen vuosisuorite, käytetään kustannusten hyvittämiseen. |
| statistical_age_div_not_new | dictionary-rakenne, avain ajoneuvoluokka, arvo ei-uusien ajoneuvojen ikä (int) ja osuus (float) | Kuvaa, minkä ikäisiä käytettyjä ajoneuvoja malli huomioi laskennassa mukaan ajoneuvoluokittain, ikä kuvaa minkä ikäisenä käytetyt ajoneuvot malliin huomioidaan ja sen arvo, mikä osuus tälle iälle annetaan. Loppuosuus arvioidaan olevan uusia autoja. |
| statistical_dp_div_not_diesel | dictionary-rakenne, avain ajoneuvoluokka, arvo eri käyttövoimaratkaisut ja niiden osuudet | Kuvaa, mitä muita kun diesel- tai sähkökäyttöisiä ajoneuveoja huomioidaan mukaan. Osuudet ilmoitetaan suhteessa ei-täyssähköisiin, eli täyssähköisen osuuden kasvaessa myös tämä osuus pienenee. 2025_start kuvaa mikä on osuus (ei-täyssähköisistä) vuonna 2025 ja annual_change kuvaa, mikä on muutos prosenttiyksikköinä tuleville vuosille (0.0 = pysyy samassa tasossa). Loppuosuus arvioidaan dieselinä, ja mikäli ajoneuvoluokalle on määritetty tyhjä sisältö, arvioidaan kaikki ei-täyssähköinen dieselinä. |

### VAT_levels.json
TIedosto kuvaa arvonlisäveroprosentin, jota käytetään kuljetusmallin verottomien kustannusten arviointiin käyttövoiman hinnan osalta. Rakenteessa tulla olla arvo jokaiselle mallinnusvuodelle.

## Taulukkomuotoiset

### car_tax_levels.xlsx
Tiedosto kuvaa käytettävissä olevat verotasot autoveron ja ajoneuvoveron komponenttien osalta henkilöautoille. Tiedot on esitetty eri välilehdillä seuraavasti.  
  
**AUTOVERO**-välilehti sisältää arvion autoveroprosentista, joka henkilöauton hinnan päälle lasketaan. Ensimmäinen sarake kuvaa auton CO2-tasoa ja jokaiselle vuodelle on oma sarakkeensa. Tiedostoa ei toistaiseksi käytetä mallin puolella, mutta se on rakenteessa valmiina mukana.  
  
**KV**-välilehti kuvaa ajoneuvoveron käyttövoimaosaa muodossa senttiä/päivä/alkava 100 kg. Ensimmäinen sarake kuvaa ajoneuvon käyttövoiman ja toinen sarake keskimääräisen arvion käyttövoiman keskimääräisestä massasta, mitä käytetään mikäli tieto on jonkin auton kohdalla lähtötiedoissa puutteellinen. Arvot esitetään sen jälkeen vuosittain omissa sarakkeissaan.  

**WLTP**-välilehti kuvaa ajoneuvoveron perusosaa muodossa euroa/päivä. Ensimmäisen sarake kuvaa ajoneuvon WLTP-muotoista CO2-tasoa ja jokaiselle vuodelle on oma sarakkeensa. **NEDC**-välilehti on rakenteeltaan vastaava, mutta sitä käytetään autoille, joiden kulutus on ilmoitettu NEDC-muodossa.  
  
**MASSA**-välilehti kuvaa ajoneuvoveron perusosaa niille autoille, joissa laskenta tapahtuu massan perusteella. Arvo on ilmoitettu muodossa senttiä per päivä vuosittain. A-C sarakkeet kuvaavat, minkä painoluokan autoille tietoa sovelletaan. 

### Copert_TEMPLATE.xlsx
Kuvaa COPERT-lähtötietojen rakennetta malliksi. Kategoria, käyttövoima, segmentti ja päästöluokkatiedot tulostetaan COPERT-tiedostoon vastaavassa järjestyksessä mallitiedoston kanssa. Mallitiedoston ulkopuolelle jäävät yhdistelmät tulostetaan erilliselle _EXTRA -välilehdelle COPERT-tuloksissa.

### default_mileages.csv
Tiedosto kuvaa, millaisia keskisuoritteita ajoneuvon iän suhteen laskennassa käytetään. A-sarake kuvaa ajoneuvon ikää ja eri ajoneuvoluokat on esitetty omissa sarakkeissaan. Käyttövoimanimellä kirjatut luokat kohdistetaan henkilöautoille. MUissa ajoneuvoluokassa käytetään samaa arviota käyttövoimasta riippumatta. Tiedot on arvioitu lähtötietoihin kohdalleen katsastustilastojen perusteella.

### future_car_specs.xlsx
Tiedosto kuvaa, millainen tekniken kehitys mallissa oletetaan tuleville henkilöautoille (tulevat vuodet) ja millaisin tiedoin käytettynä maahantuodut (menneet vuodet) autot malliin tuodaan. Taulukon rakenne on seuraava:

| Parametri | Sisältömuoto | Lisätiedot
| --- | --- | --- |
| kovuosi | numero (int) | Ajoneuvon käyttöönottovuosi, aineistosta tulee löytyä tiedot aina viimeiseen laskentavuoteen asti. Ensimmäinen tarvittava käyttöönottovuosi on ensimmäisen laskentavuoden vanhemman käytettynä maahantuodun auton käyttöönottovuoden mukainen. Ylimääräiset käyttöönottovuodet ennen/jälkeen eivät vaikuta laskentaan. |
| mallimerkinta | teksti | kuvaa käyttövoiman ja kokoluokan (apuna yhdistämiseen tai tiedoston suodatukseen muokattaessa) |
| dp | teksti | kuvaa käyttövoiman (apuna yhdistämiseen tai tiedoston suodatukseen muokattaessa) |
| sizeClass | S/M/L | kuvaa kokoluokan (apuna yhdistämiseen tai tiedoston suodatukseen muokattaessa) |
| CO2_em | numero (float) | Arvio CO2-päästötasosta ajoneuvolle. Käytetään mm. ensirekisteröintien CO2-tason arviointiin. Päästötason arviointi tehdään polttoaineen kulutuksen perusteella. |
| ConsF | numero (float) | Polttoaineen kulutus. Ladattavalla hybridillä tulee kuvata polttoaineen kokonaiskulutusta, ei osuudelle painotettua kulutusta! 0, mikäli kulutustieto ei ole vaihtoehdon kannalta käytössä. |
| ConsE | numero (float) | Sähköenergian kulutus. Ladattavalla hybdridillä tulee kuvata sähkön kokonaiskulutusta, ei osuudelle painotettua kulutusta! 0, mikäli kulutustieto ei ole vaihtoehdon kannalta käytössä. |
| ConsT | WLTP/NEDC | Kulutustiedon mittaustapa, määrää mm. laskennassa käytetyn korjauskertoimen ja verotaulukon |
| Availability | 1/0 | Auton saatavuuden rajoittaminen. Tiukka rajoitus auton saatavuudelle (siinä missä AV_proxy on pehmeämpi rajoitin, joka ei suoraan estä saatavuutta). 1 = auto on saatavissa ja mukana valintamallissa, 0 = auton todennäköisyys valintomallissa asetetetaan aina nollaksi. **On syytä huomioida, että rajoitin voidaan asettaa tässä vaiheessa. Perusskenaarion 2035-polttomoottorirajoitus on kuitenkin määritetty suoraan valma_carfleet.py -skriptissä osana tiedoston latausta (n. rivillä 160), jotta sitä on ollut helpompi varioida. Kumpikin menetelmä toimii, mutta katso, että tiedot eivät ole ristiriidassa ennen ajoa!** |
| Weight | numero (int) | Arvio ajoneuvon painosta, käytetään perusveron käyttövoimaosan arviointiin |
| euro_class | teksti | Ajoneuvon Euro-päästöluokka. |

