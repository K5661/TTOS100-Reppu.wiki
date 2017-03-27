Testi tapaus 3

## Testitapaus ID : Testitapaus2

    Testitapauksen suunnittelija: Jarkko Paaranen
    Testitapauksen hyväksyjä: Matti Marttinen
    Luontipvm : 26.03.2017

## Päivityshistoria

    versio 1.0 - 26.03.2017 - Paaranen - testitapaus luotu

## Testitapauksen kuvaus

* Ohjaaja pystyy tallentamaan kommentoimansa dokumentin kantaan. 
* Tehdään JALOn toiminteiden pohjalta tallennus Ohjaajana ja katsotaan mihin osoitteisiin JALO lähettää spostia.

## Mitä pyritään tarkistamaan/testaamaan?
* Tarkistetaan että JALO antaa Ohjaajan tallentaa kommentoidun ja skannatun PDF dokumentin.
* JALO lähettää vain oikeille henkilöille spostia (Ohjaaja -> Oppilas)

Minkä pohjalta testi on suunniteltu?

    Ominaisuus B - JALO sallii myös Ohjaajan tallentavan dokumentteja kantaan

Alkutilanne (Pre-state):

 JALOon on luotu oppilas ja häneen on kytketty ohjaaja 1, ohjaaja 2, Koulutus vastaava,
 vertaisarvioija, kielen tarkastaja ja heidän sposti osoitteensa on talletettu henkilöiden
 kytkemisen yhteydessä.
JALOon on kirjattu lopputyöehdotuksen aihe oppilaan toimesta.
Ohjaaja on ladannut järjestelmästä oppilaan dokumentin v0.5 ja kommentoinut sitä manuaalisesti.
Ohjaaja on skannanut dokumentin PDF muotoon tiedostoksi.

Testiaskeleet (Test Steps)
1. Kirjaudutaan JALOon Ohjaajana. 
2. Tallennetaan JALOon dokumentin v0.5 kommentoitu versio.
3. JALO lähettää spostin ilmoittamalla siitä oppilaalle
4. Tarkistetaan vastaaotto sposteista mihin kaikkiin sposteihin viesti JALOsta lähti

Askel ja odotettu tulos

1. Kirjaudutaan JALOon Ohjaajana - onnistunut kirjautuminen
2. JALOon voidaan tallentaa dokumentti - dokumentti menee automaattisesti v0.5 dokumentin komentteihin
3. JALO ilmoittaa lähettävänsä spostia ja Ohjaaja kuittaa ilmoituksen - Ohjaaja saa kuitattavakseen sposti lähetyksen
3. JALO lähettää spostin ilmoittamalla siitä oppilaalle - spostit lähtevät
4. Tarkistetaan vastaanotto sposteista mihin kaikkiin sposteihin viesti JALOsta lähti - vain oppilaan pitäisi saada spostia
5. Tarkistetaan että JALO lähetti oppilalle v0.5 versioon tarkoitetun kommentti viestin


Huomioitava testin aikana

    Huomio 1 - Tarkista ettei muihin sposteihin ole tullut lähetystä
    Huomio 2 - Tarkista että v0.5 versioon kytkeytynyt kommentoitu dokumentti ja että aiemmat versiot ovat lukittuja


Testin lopputilanne (End-State)
* v0.5 kommentit saapuneet oppilaalle v0.5:ttä vastaan
* Sposti on saapunut vain oppilaalle

Testin "tuomio"/tulos (Pass/Fail Criteria):

    PASS: Kommentoinnin tallennus onnistui v0.5:een ja sposti lähti vain oppilaalle
    FAIL: Kommentoinnin tallennus ei onnistu, myös joku muu kuin oppilas on saanut spostin / oppilas ei ole saanut spostia
          Kommentointi päätynyt johonkin muuhun versioon kuin 0.5
          Kommentoinnin jälkeen muut versiot ovat edelleen auki
