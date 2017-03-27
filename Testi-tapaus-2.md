Testi tapaus 2

## Testitapaus ID : Testitapaus2

    Testitapauksen suunnittelija: Jarkko Paaranen
    Testitapauksen hyväksyjä: Matti Marttinen
    Luontipvm : 26.03.2017

## Päivityshistoria

    versio 1.0 - 26.03.2017 - Paaranen - testitapaus luotu

## Testitapauksen kuvaus

* Spostin lähettäminen kaikille (Koulutus Vastaavana) testaus. Tehdään JALOn toiminteiden pohjalta testi lähetys Koulutus Vastaavana ja
 katsotaan mihin osoitteisiin JALO lähettää spostia.

## Mitä pyritään tarkistamaan/testaamaan?
* Tarkistetaan että JALO pystyy kytkemään annetut sposti osoitteet oikein.
* JALO lähettää vain oikeille henkilöille spostia (Koulutus vastaava -> Oppilas)

Minkä pohjalta testi on suunniteltu?

    Ominaisuus A - JALO lähettää spostia automaattisesti

Alkutilanne (Pre-state):

 JALOon on luotu oppilas ja häneen on kytketty ohjaaja 1, ohjaaja 2, Koulutus vastaava,
 vertaisarvioija, kielen tarkastaja ja heidän sposti osoitteensa on talletettu henkilöiden
 kytkemisen yhteydessä.
JALOon on kirjattu lopputyöehdotuksen aihe oppilaan toimesta.

Testiaskeleet (Test Steps)
1. Kirjaudutaan JALOon Koulutus Vastaavana. 
2. Hyväksytään JALOssa oleva lopputyöaihe ehdotus v0.5.
3. JALO lähettää spostin ilmoittamalla siitä oppilaalle
4. Tarkistetaan vastaaotto sposteista mihin kaikkiin sposteihin viesti JALOsta lähti

Askel ja odotettu tulos

1. Kirjaudutaan JALOon Koulutus Vastaavana - onnistunut kirjautuminen
2. JALOsta löytyy lopputyö aihe ehdotus oppilaalta - aihe löytyy ok
3. Koulutus vastaava hyväksyy JALOssa lopputyöaiheen painamalla "hyväksytty" nappia - nappi löytyy, hyväksyntä onnistuu
3. JALO lähettää spostin ilmoittamalla siitä oppilaalle - spostit lähtevät
4. Tarkistetaan vastaaotto sposteista mihin kaikkiin sposteihin viesti JALOsta lähti - vain oppilaan 1 pitäisi saada spostia


Huomioitava testin aikana

    Huomio 1 - Tarkista ettei muihin sposteihin ole tullut lähetystä

Testin lopputilanne (End-State)
* Aihe hyväksytty
* Sposti on saapunut vain oppilaalle

Testin "tuomio"/tulos (Pass/Fail Criteria):

    PASS: Hyväksyntä onnistu ja sposti lähti vain oppilaalle
    FAIL: Hyväksyntä ei onnistu, Myös joku muu kuin oppilas on saanut spostin / oppilas ei ole saanut spostia
