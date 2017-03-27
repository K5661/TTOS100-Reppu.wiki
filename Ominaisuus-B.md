# Ominaisuus B 

Ohjaaja 1 palauttaa kommentointinsa oppilaalle lataamalla JALOon oman version dokumentista 

 * Ominaisuuden vastuuhenkilö: Koodaaja 4
 * Status (Ehdotus/Hyväksytty/Hylätty)

## Kuvaus

JALOn tulee tukea toiminnetta jossa ohjaaja pystyy myös lähettämään oman dokumenttinsa JALOon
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

[Use Case 3 - Dokumentin lataaminen JALOon](https://github.com/K5661/TTOS100-Reppu/wiki/K%C3%A4ytt%C3%B6tapaus-3)
   

## Mahdolliset käyttäjätarinat (User Storys)

*    Ohjaajan on helpompi ottaa oppilaan viimeisin ehdotus JALOsta ja kommentoida sitä offline.
*    Kommentointi saatta tapahtua manuaalisesti kirjoittamalla dokumenttiin kommentit jolloin kommentoitu 
*    dokumentti pitää pystyä skannaamaan ja lataamaan takaisin JALOon.

## Ominaisuuteen liittyvät käyttöliittymä näkymät tai mockup

## Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Ohjaajan ladatessa dokumenttia järjestelmään hänen pitää olla kirjautuneena JALO järjestelmään|
* JALOn tule tietää mistä oppilaan versiota ohjaaja on ottanut kopion jotta palaute voidaan liittää siihen

## Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

*  JALO mahdollistaa myös muiden kuin Word dokumenttien tallentamisen järjestelmään.
*  Käyttäjä tallentaa vain Word tai PDF formaattisia tiedostoja


## Ominaisuuteen liittyvät rajaukset
*  Käyttäjän tiedostojen koko on maksimissaan 20MB kokoisia

## Ominaisuuteen liittyvät testitapaukset
|Testi|	Testin lähde |	Kuka vastaa|
|:-:|:-:|:-:|
|Testitapaus 1 |Testitapaus 2 [Kommentoidun dokumentin lataaminen](https://github.com/K5661/TTOS100-Reppu/wiki/Testi-tapaus-3)|[Use Case 3 - Dokumentin lataaminen JALOon](https://github.com/K5661/TTOS100-Reppu/wiki/K%C3%A4ytt%C3%B6tapaus-3)|Testaaja 2|
|Testitapaus 2| |
|Testitapaus 3| Use Case 2|
|Testitapaus 4 |Vaatimus REQ001 |
|Testitapaus 5 | |
|Testitapaus 6 | |



Aikataulu
Status 	
Hyväksytty/ Hylätty 	-





Ominaisuus B: Ohjaaja 1 palauttaa kommentointinsa oppilaalle lataamalla JALOon oman version dokumentista 

