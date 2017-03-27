Testi tapaus 1

## Testitapaus ID : Testitapaus1

    Testitapauksen suunnittelija: Jarkko Paaranen
    Testitapauksen hyväksyjä: Matti Marttinen
    Luontipvm : 26.03.2017

## Päivityshistoria

    versio 1.0 - 26.03.2017 - Paaranen - testitapaus luotu

## Testitapauksen kuvaus

* Spostin lähettäminen kaikille Oppilaana-testaus. Tehdään JALOn toiminteiden pohjalta testi lähetys ja
 katsotaan mihin osoitteisiin JALO lähettää spostia.

## Mitä pyritään tarkistamaan/testaamaan?
* Tarkistetaan että JALO pystyy kytkemään annetut sposti osoitteet oikein.
* JALO lähettää vain oikeille henkilöille spostia

## Minkä pohjalta testi on suunniteltu?

    Ominaisuus A - JALO lähettää spostia automaattisesti

## Alkutilanne (Pre-state):

    JALOon on luotu oppilas ja häneen on kytketty ohjaaja 1, ohjaaja 2, Koulutus vastaava,
 vertaisarvioija, kielen tarkastaja ja heidän sposti osoitteensa on talletettu henkilöiden
 kytkemisen yhteydessä.

## Testiaskeleet (Test Steps)
1. Kirjaudutaan JALOon oppilaana. 
2. Talletetaan JALOon dokumentti v0.5.
3. JALO lähettää spostin ilmoittamalla siitä oppilaalle
4. Tarkistetaan vastaaotto sposteista mihin kaikkiin sposteihin viesti JALOsta lähti

## Askel ja odotettu tulos

1. Kirjaudutaan JALOon oppilaana - onnistunut kirjautuminen
2. Talletetaan JALOon dokumentti  dokumentti löytyy JALOsta
3. JALO lähettää spostin ilmoittamalla siitä oppilaalle - spostit lähtevät
4. Tarkistetaan vastaaotto sposteista mihin kaikkiin sposteihin viesti JALOsta lähti - vain ohjaaja 1 pitäisi saada spostia


## Huomioitava testin aikana

    Huomio 1 - Tarkista ettei muihin sposteihin ole tullut lähetystä

## Testin lopputilanne (End-State)
Sposti on saapunut vain ohjaajalle

## Testin "tuomio"/tulos (Pass/Fail Criteria):

    PASS: Vain ohjaaja 1 on saanut spostin
    FAIL: Myös joku muu kuin ohjaaja 1 on saanut spostin / ohjaaja 1 ei ole saanut spostia
