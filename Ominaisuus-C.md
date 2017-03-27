# Ominaisuus C

Oppilaan kerättävä hyväksynnät V1.0 dokumentilleen (Ohjaaja 1, Ohjaaja 2, kielen tarkastaja). 

 * Ominaisuuden vastuuhenkilö: Koodaaja 2
 * Status (Ehdotus/Hyväksytty/Hylätty)

## Kuvaus


| Dokumentin v1.0 hyväksyntä prosessi|
| :-------------|
| **Actor: Oppilas**|
| 1. Oppilas on saanut JALOn kautta Ohjaaja 1:ltä viestin että viimeisin dokumentti versio on riittävän hyvä olemaan V1.0|
| 2. Oppilaan saama viesti Ohjaaja 1:ltä sisältää salaus avaimen koodin loppuraportin syöttämiseksi jonka JALO on avannut Ohjaajalle 1|
| 3. Oppilas kirjautuu JALOon käyttäen kaksivaiheista vahvistusta|
| 4. Oppilas klikkaa hiirellä JALOssa näkyvää V1.0 palautus painiketta ja syöttää Ohjaaja 1:n lähettämän koodin|
| 5. JALO ilmoittaa lähettävänsä Oppilaan puhelimeen koodin|
| 6. Oppilas syöttää puhelimeen lähetetyn koodin JALOn kenttään|
| 7. JALO avaa oppilaalle talletus näkymän johon lopputyö tulee tallettaa PDF formaatissa|
| 8. JALO tarkistaa dokumentin tiedosto formaatin|
| 9. JALO tarkistaa dokumentin tiedosto koon|
| 10. Oppilas tallentaa V1.0 dokumenttinsa JALOn avaamaan näkymään|
|11. JALO lähettää automaattisesti sposti viestin jokaiselle merkitylle hyväksyjälle (Ohjaaja 1, Ohjaaja 2, Kielentarkastaja, Vertaisarvioija) omilla koodeillaan hyväksyntä kuittausta varten|
|   |
|   |
|   |
| 3.1. Mikäli oppilas syöttää väärän koodin kaksi vaiheiseen vahvistukseen tarjotaan kolme mahdollisuutta antaa oikea koodi|
|3.2 Mikäli kolmannen kerran ei löydy oikeaa koodia, annetaan ilmoitus oppilaalle virheestä ja kirjautuminen katkaistaan|
|4.1 Mikäli oppilaan koodi ei vastaa JALOssa olevaa varmennetta annetaan kolme mahdollisuutta syöttää koodi jonka jälkeen kirjautuminen keskeytetään virhe ilmoitukseen|
|4.2 Mikäli oppilas ei kolmesti suoritetun koodin syöttö kerran (3 x 3) jälkeen saa koodia oikein, lähetetään tieto Ohjaaja 1:lle|
|4.3 Annetaan oppilaalle virhe ilmoitus ja sen lisäksi ilmoitetaan kirjautumisen lukkiutumisesta sekä jo lähetetystä automaatti viestistä Ohjaaja 1:lle|
|8.1 JALO antaa virhe ilmoituksen mikäli dokumentin formaatti ei ole PDF|
|8.2 JALO poistaa dokumentin palautuskentästä|
|9.1 JALO antaa virhe ilmoituksen mikäli tiedoston koko on yli 25MB|
|9.2 JALO poistaa dokumentin palautuskentästä|
|   |
|   |
|   |
| 3. JALO tarjoaa käyttäjälle kysymyksen "Haluatko lähettää muille spostin muutoksesta?" sekä KYLLÄ / EI painikkeet|
| 4. Painamalla "KYLLÄ" JALO tallentaa dokumentin sekä lähettää spostit asianosaisille|
| 5. Painamalla "EI" JALO tallentaa dokumentin mutta ei lähetä sposteja kenellekään|
| 6. JALO palaa samaan tilaan jossa oltiin ennen toiminteen käynnistämistä |
|  |
|  |
|Vaatimus: JALOssa käytössä kaksivaiheinen vahvistus sisäänkirjautumisessa|
|Vaatimus: JALOn pitää pystyä lähettämään salasana haaste käyttäjän puhelimeen|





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

*    Oppilaan on helpompi lähettää dokumntti JALOn kautta jo valmiiksi valituille vastanottajille.
*    JALO pitää huolen että ilmoitus menee oikeille henkilöille 
*    Oppilaalle jää tässä vaiheessa seurata JALOn status ilmoituksia hyväksyntöjen tulemisesta

## Ominaisuuteen liittyvät käyttöliittymä näkymät tai mockup

## Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Oppilaan ladatessa dokumenttia järjestelmään hänen pitää olla kirjautuneena JALO järjestelmään
* Oppilaan pitää ilmoittaa JALOlle että tallennettaa dokumnetti versio on v1.0
* JALOn tule tietää mitä v1.0:lla tehdän ja kenelle siitä lähetetään viestit

## Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

*  JALO Dokumentin on oltava PDF formaatissa


## Ominaisuuteen liittyvät rajaukset
*  Käyttäjän tiedostojen koko on maksimissaan 20MB kokoisia

## Ominaisuuteen liittyvät testitapaukset
|Testi|	Testin lähde |	Kuka vastaa|
|:-:|:-:|:-:|
|Testitapaus 4 [V1.0 dokumentin lataaminen hyväksyntään](https://github.com/K5661/TTOS100-Reppu/wiki/Testi-tapaus-4)|[Use Case 3 - Dokumentin lataaminen JALOon](https://github.com/K5661/TTOS100-Reppu/wiki/K%C3%A4ytt%C3%B6tapaus-3)|Testaaja 2|
|Testitapaus 5 [Kaksivaihe kirjautuminen](https://github.com/K5661/TTOS100-Reppu/wiki/Testi-tapaus-5)| VA-9022 - JALOn käytettävä kaksivaiheista tunnistautumista| Testaaja 3|
|Testitapaus 3|  |
|Testitapaus 4 | |
|Testitapaus 5 | |
|Testitapaus 6 | |


* Aikataulu 30.03.2018
* Status 	Ei suoritettu
* Hyväksytty/ Hylätty 	-




