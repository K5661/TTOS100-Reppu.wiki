Testi tapaus 4

## Testitapaus ID : Testitapaus4

    Testitapauksen suunnittelija: Jarkko Paaranen
    Testitapauksen hyväksyjä: Matti Marttinen
    Luontipvm : 25.03.2017

## Päivityshistoria

    versio 1.0 - 25.03.2017 - Paaranen - testitapaus luotu

## Testitapauksen kuvaus

* Oppilas pystyy hyväksyttämään v1.0 dokumenttinsa JALOn avulla. 
* Tehdään JALOn toiminteiden pohjalta dokumentin hyväksyttämis prosessi Oppilaana ja katsotaan mihin osoitteisiin JALO lähettää spostia.

## Mitä pyritään tarkistamaan/testaamaan?
* Tarkistetaan että JALO antaa Oppilaan tallentaa v1.0 dokumentti kandidaatin.
* JALO lähettää vain oikeille henkilöille spostia (Oppilas -> Ohjaaja 1, Ohjaaja 2, kielen valvoja, toimeksi antaja)

Minkä pohjalta testi on suunniteltu?

    Ominaisuus C - JALO mahdollistaa Oppilaan tekevän V1.0 dokumentin hyväksyttämisprosessin

Alkutilanne (Pre-state):

 JALOon on luotu oppilas ja häneen on kytketty ohjaaja 1, ohjaaja 2, Koulutus vastaava,
 vertaisarvioija, kielen tarkastaja ja heidän sposti osoitteensa on talletettu henkilöiden
 kytkemisen yhteydessä.
JALOon on kirjattu lopputyöaihe oppilaan toimesta jota on kommentoitu version v0.99 asti
Oppilas tallentaa JALOon v1.0 ehdotuksensa ja järjestelmä lähettää automaattisesti asianomaisille
viestin hyväksyttävästä dokumentista.
JALO laittaa mukaan myös määräajan jossa ajassa oletetaan arvioijien antavan arvosanansa

Testiaskeleet (Test Steps)
1. Kirjaudutaan JALOon Oppilaana. 
2. Tallennetaan JALOon dokumentin v1.0 ehdotus versio sille varattuun paikkaan.
3. JALO lähettää spostin ilmoittamalla siitä asianomaisille arvioijille
4. Tarkistetaan vastaaotto sposteista mihin kaikkiin sposteihin viesti JALOsta lähti ja miä viestin sisältö oli

Askel ja odotettu tulos

1. Kirjaudutaan JALOon Oppilaana - onnistunut kirjautuminen
2. JALOon voidaan tallentaa v1.0 dokumentti - dokumentti menee automaattisesti v1.0 dokumentille varattuun paikkaain
3. JALO ilmoittaa lähettävänsä spostia ja Oppilas kuittaa ilmoituksen - sposti valmiina lähtöön
4. JALO lähettää spostin ilmoittamalla siitä oppilaalle - spostit lähtevät Ohjaajille ja kielentarkastajalle
5. Tarkistetaan vastaanotto sposteista mihin kaikkiin sposteihin viesti JALOsta lähti - vain nimettyjen henkilöiden pitäisi saada spostia
6. Tarkistetaan että JALO lähetti oppilaan v1.0 versioksi tarkoitetun linkin


Huomioitava testin aikana

    Huomio 1 - Tarkista että V1.0 menee sinne minne tarkoitettukin JALOssa
    Huomio 2- Tarkista ettei muihin sposteihin ole tullut lähetystä
    Huomio 3 - Tarkista että v1.0 version edeltävät dokumentti versiot ovat nuýt lukittuja

Testin lopputilanne (End-State)
* v1.0 dokumentti tallennettu ja siitä lähetetty viesti ohjaajile ja kielentarkastajalle
* Sposti on saapunut vain niile henkilöille joille se kuuluu

Testin "tuomio"/tulos (Pass/Fail Criteria):

    PASS: V1.0 tallennus onnistui ja sposti lähti oikeille henkilöille
    FAIL: V1.0 tallennus ei onnistu, 
          Myös joku muu kuin tarkoitetut henkilöt ovat  saaneet spostin
          Tallennus päätynyt johonkin muuhun versioon kuin 1.0
          Kommentoinnin jälkeen muut versiot ovat edelleen auki
