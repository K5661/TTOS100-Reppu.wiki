# Ominaisuus B 

Ohjaaja 1 palauttaa kommentointinsa oppilaalle lataamalla JALOon oman version dokumentista 

 * Ominaisuuden vastuuhenkilö: Koodaaja 4
 * Status (Ehdotus/Hyväksytty/Hylätty)

## Kuvaus

JALON tulee tukea toiminnetta jossa ohjaaja pystyy myös lähettämään oman dokumenttinsa JALOon
ja toimittaa kommenttinsa sen avulla oppilaalle. 

| Kommentoidun dokumentin lataaminen järjestelmään|
| :-------------|
| **Actor: Ohjaaja 1**|
| 1. Ohjaaja valitsee JALOn Ohjaaja-näkymästä talleta dokumentti toiminteen painamalla kuvaketta "Talleta"|
| 2. JALO avaa näkymän jossa ohjaajalle tarjotaan mahdollisuus joko hakea dokumentti tiedostoselaimella tai sitten tehdä drag-and-drop dokumentin pudotus samaan alueeseen|
| 3. Vaihtoehto 1: Ohjaajan valitsee tallentamisen tiedostoselaimella|
| 4. Vaihtoehto 2: Ohjaajan valitsee drag-and-drop toiminteen tallentamiseen|
| 5. JALO tarkistaa tallennettavan dokumentin formaatin|
| 6. JALO tarkistaa tallennettavan dokumentin koon|
| 7. JALO muuttaa "Tallenna" painikkeen harmaasta normaaliksi|
| 8. Ohjaaja painaa "Tallenna painiketta|
|  |
|  |
|3.1 Ohjaajan valitessa tallentamisen tiedostoselaimella aukeaa Windowsin tiedosto haku|
|3.2 Ohjaaja hakee oman dokumenttinsa tiedosto selaimella ja painaa sitten "talleta" painiketta |
|4.1 Ohjaajan valitessa drag-and-drop toiminteen Ohjaaja avaa itse Windowsin tiedosto selaimen, etsii oman dokumenttinsa hakemisto puusta|
|4.2 Ohjaaja tarttuu tiedostoon kiinni hiiren vasemman näppäimen pohjaan painamalla tiedoston kohdalla|
|4.3 Ohjaaja raahaa valitun tiedoston JALOon kentän kohdalle johon tiedoston tallennus laatikko on ilmestynyt |
|5.1 JALO ilmoittaa käyttäjälle jos tiedosto formaatti poikkeaa Word tai PDF formaatista ja "Tallenna" painike pysyy harmaana||
|6.1 JALO ilmoittaa käyttäjälle jos tiedoston koko on yli 20MB ja pyytää pienentämään kokoa, "Tallenna" painike pysyy harmaana|



## Tärkeimmät ominaisuuteen liittyvät käyttötapaukset (Use Cases)

Näitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

[Use Case 1 - JALOon rekisteröityminen](https://github.com/K5661/TTOS100-Reppu/wiki/K%C3%A4ytt%C3%B6tapaus-1)

[Use Case 2 - Lopputyöaiheen hyväksyttäminen](https://github.com/K5661/TTOS100-Reppu/wiki/K%C3%A4ytt%C3%B6tapaus-1)
   

## Mahdolliset käyttäjätarinat (User Storys)

   Ohjaajan on helpompi ottaa oppilaan viimeisin ehdotus JALOsta ja kommentoida sitä offline.
   Kommentointi saatta tapahtua manuaalisesti kirjoittamalla dokumenttiin kommentit jolloin kommentoitu 
   dokumentti pitää pystyä skannaamaan ja lataamaan takaisin JALOon.

## Ominaisuuteen liittyvät käyttöliittymä näkymät tai mockup

## Ominaisuuteen liittyvät toiminnalliset vaatimukset

|Vaatimus: Käyttäjän rekisteröidessä itsensä järjestelmään JALO kerää sposti tiedot niiden henkilöiden osalta jotka järjestelmä automaattisesti allokoi oppilaan työhön |
|Vaatimus: Käyttäjän tulee syöttää JALOon kuhunkin asiaan liittyvien aktoreiden sposti osoitteet kun henkilöitä pitää liittää annettuihin kenttiin (mm vertais arvioija)|
|Vaatimus: Mikäli käyttäjällä ei ole mahdollista syöttää sposti osoitetta liitettävälle henkilölle, lähettää JALO viimeistään kolmen päivän kuluttua sposti ilmoituksen puuttuvasta sposti osoitteesta Oppilaalle|


## Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

    JALO mahdollistaa myös muiden kuin Word dokumenttien tallentamisen järjestelmään.

## Ominaisuuteen liittyvät rajaukset

    Dokumentin koon on oltava alle 15MB

## Ominaisuuteen liittyvät testitapaukset
|Testi|	Testin lähde |	Kuka vastaa|
|:-:|:-:|:-:|
|Testitapaus 1|	Use Case 1 |
|Testitapaus 2| |
|Testitapaus 3| Use Case 2|
|Testitapaus 4 |Vaatimus REQ001 |
|Testitapaus 5 | |
|Testitapaus 6 | |



Aikataulu
Status 	
Hyväksytty/ Hylätty 	-





Ominaisuus B: Ohjaaja 1 palauttaa kommentointinsa oppilaalle lataamalla JALOon oman version dokumentista 


|  |
|  |
|  |
| Vaatimus: Käyttäjä tallentaa vain Word tai PDF formaattisia tiedostoja |
| Vaatimus: Käyttäjän tiedostojen koko on maksimissaan 20MB kokoisia |
