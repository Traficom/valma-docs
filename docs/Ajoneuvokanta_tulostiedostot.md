---
title: Tulostiedostojen rakenne
parent: Ajoneuvokannan mallin ohjeistus
---

# Mallin tulostiedostot
Tässä ohjeessa on listattu mallitarkastelussa tulevia tulostiedostoja ja niiden sisältö. Tiedostot on listattu kansiorakenteen mukaisesti aakkosjärjestyksessä.

## /avg_cost/annual_avg_costs.csv
Kuvaa skenaarion mukaista keskimääräistä henkilöautolla ajamisen hintaa eri henkilöautoluokissa mallivuosina:
- cost_avg_EV: täyssähkön keskimääräinen kilometrikustannus
- cost_avg_PHEV: lataushybridin keskimääräinen kilometrikustannus
- cost_avg_Others: muun polttomoottorin keskimääräinen kilometrikustannus
- cost_avg_all: keskimääräinen kilometrikustannus koko henkilöautokannan osalta

Keskimääräinen arvo on painotettu arvioidulla suoritteella. Tiedostoa käytetään myös osana export-vaihetta lähtötietona korjaamaan hintajoustolla liikkumiskysyntää poikkileikkausvuosien välisenä aikana.

## /car/fleet_location.csv
Kuvaa ajoneuvojen jakaumaa eri alueilla aluejakomallin mukaisesti. Jakosarakkeena toimii määritetty aggregointitaso (oletus=county) ja tieto tulostuu jokaiselle alueelle ja ennustevuodelle. Sarakkeet kuvaavat autojen määrää alueella eri ajoneuvoikävarianteissa:
- ensimmäinen numero auton ikä, 1: korkeintaan 4v., 2: 4-10v, 3: yli 10v
- toinen numero käyttövoima, 1: bensiini, 2: diesel, 3: phev, 4: bev
- kolmas numero kokoluokka, 1: pieni, 2: suuri, 3: iso

Eli 121: alle 4v. vanha pieni dieselauto, tai 343: yli 10v. vanha suuri täyssähköauto 

Koska ajoneuvot lasketaan osuuksittain, ei jaettu kokonaisautomäärä yksittäisen sarakkeen osalta ole välttämättä kokonaisluku, mutta arviona alueen kehityksestä voidaan käyttää kokonaislukutarkkuuden pyöristettyä tulosta. Aggregoinnin ohella tuloksiin muodostuu myös erillinen koko Suomen kattava rivi: *Whole Finland*.

## /car/new_car_co2.csv
Kuvaa henkilöauton uusien ensirekisteröintien laskennallisen CO2-kehityksen ajetussa skenaariossa jokaisena ennustevuonna.

## /export/base_reference.csv
Ks. mielummin mileage_decomp.csv

## /export/consumption.csv
Kuvaa eri ajoneuvoluokkien ja käyttövoimien polttoainen kulutuksen eri ennustevuosina. **Huom: Tiedosto ja sen laskenta on vielä kokeellinen ja laskennan lähtöarvot vaativatt tarkastelua.**

| Sarake | Sisältö |
| --- | --- |
| inventory_year | ennustevuosi |
| vehicle_type | ajoneuvotyyppi |
| fuel_type | polttoaine jonka kulutusta rivi kuvaa |
| count | ajoneuvojen määrä |
| total_activity_km | kokonaissuorite rivin ryhmässä kyseisenä vuonna |
| avg_mileage_per_vehicle | ajoneuvokohtainen keskimääräinen suorite |
| avg_fuel_cons_per_km | keskimääräinen polttoaineen kulutus (fuel_type -rivin mukainen) kilometriä kohden, litraa (kiloa kaasu) |
| avg_elec_cons_per_km | keskimääräinen sähkön kulutus kilometriä kohden |
| total_fuel_cons | kokonaiskulutus rivin ryhmässä kyseisenä vuonna |
| total_elec_cons | kokonaiskulutus rivin ryhmässä kyseisenä vuonna |

Ladattavilla hybridiajoneuvoilla on esitetty sekä polttoaineen että sähkönkulutuksen osuus, ja kokonaisenergiankulutuus riville on niiden summa.

## /export/COPERT.xlsx
COPERT-ainetotiedot COPERT-laskentaa varten. Ohjelman lähtötietojen mukaiset.

## /export/mileage.csv 
Vastaava kun consumption, mutta ilman kulutustietoa. Lisänä jako käyttöönottovuoden mukaisesti.

## /export/mileage_decomp.csv
Kuvaa suoritteen jaon eri varianteille henkilöautoille eri ennustevuosina.

| Sarake | Sisältö |
| --- | --- |
| year | tarkasteluvuosi |
| variant | ajoneuvoryhmä (bev, icev, phev) |
| base_annual_km | pohjaskenaarion mukainen kokonaissuorite, joka on kalibroitu kysyntään  |
| scenario_annual_km | skenaarion mukainen kokonaissuorite, joka on kalibroitu kysyntään |
| fleet_effect_km | ajoneuvokannan koon muutoksen vaikutus pohjaskenaariosta skenaariotarkasteluun |
| cost_effect_km | ajoneuvokannan hinnoittelun muutoksen vaikutus pohjaskenaariosta skenaariotarkasteluun |
| total_effect_km | ajoneuvokannan koon ja hinnoittelun yhteisvaikutus |

## /export/summary.xlsx
Koonti tuloksista eri ajoneuvoluokissa, omila välilehdillään:
- Kannan koko *FleetSize*
- Uusien ajoneuvojen kokonaismäärä *EnteringFleet*
- Uusien ensirekisteröintien kokonaismäärä *NewVehicles*
- Käytettynä maahantuotujen kokonaismäärä *Imports*
- Keskimääräinen vuosisuorite autoa kohti *AverageMileage*
- KOkonaissuorite ryhmää kohden *TotalMileage*

## /export/van_mileage_diagnostics.csv
Ks. pakettiautosuorite ennemmin summary-tiedostosta

## /fleets/additional_fleets.csv & freight_fleet.csv & passenger_car
Mallin tulokset, eli kaikki ennustevuosien aikana olleet ajoneuvot. Entry kuvaa vuotta jona ajoneuvo tulee ajoneuvokantaan ja exit minä vuonna ajoneuvo lähtee kannasta. Käytetään Summary-tiedoston pohjana osana export-vaihetta koostamaan määrätiedot.

## /freight_data/km_demand.csv 
Kuvaa sähkösuoritteen jakoa eri ajoneuvoluokissa raskaalla kalustolla eri ennustevuosina.
- allocated_ev_km on ryhmän sähköajosuoritteen määrä
- total_km on kaikkien käyttövoimien ajosuorite
- share on sähkön osuus ajosuoritteesta kyseisellä rivillä

## /freight_data/tkm_demand.csv
Tiedoso kuvaa eri vuosina eri ajoneuvoissa tavaralajien tonnisuoritteen jakoa eri matkapituuksilla.

allocated_ev_tkm kuvaa sähkötonnosuoritteen määrää rivillä (tkm), ja total_tkm kokonaissuoritetta.  
allocated_ev_tkm / total_tkm on sähkötonnikilometrien osuus kyseisessä ryhmässä. 

## /freight_data/vehicle_potential.csv
Kuvaa laskennassa kustannusten perusteella muodostettua sähköpotentiaalia eri ajoneuvoille ja eri ennustevuosina, joka vaikuttaa uusien sähkökuorma-autojen määrään yhdessä yleisen S-käyrän kanssa. 

## /logs/
Sisältää kopion ajonaikaisista lokitiedoista.