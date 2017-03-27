Testi tapaus 5

## Testitapaus ID : Testitapaus5

    Testitapauksen suunnittelija: Jarkko Paaranen
    Testitapauksen hyväksyjä: Matti Marttinen
    Luontipvm : 26.03.2017

## Päivityshistoria

    versio 1.0 - 26.03.2017 - Paaranen - testitapaus luotu

## Testitapauksen kuvaus

* Oppilas kirjautuu JALOon kaksi vaiheisen prosessin kautta. 
* Kokeillaan kirjautumis prosessia varmistautuaksemme että kakis vaiheisuus tulee vastaan joka paikassa

## Mitä pyritään tarkistamaan/testaamaan?
* Tarkistetaan että JALO vaatii kaksivaiheisen kirjautumisen.
* JALO soittaa vain oikealle henkilölle vahvistaakseen henkilöllisyyden koodin avulla

## Minkä pohjalta testi on suunniteltu?

    Ominaisuus C - JALO mahdollistaa Oppilaan tekevän V1.0 dokumentin hyväksyttämisprosessin

## Alkutilanne (Pre-state):

 JALOon on luotu oppilas ja häneen on kytketty ohjaaja 1, ohjaaja 2, Koulutus vastaava,
 vertaisarvioija, kielen tarkastaja ja heidän sposti osoitteensa on talletettu henkilöiden
 kytkemisen yhteydessä.
Oppilaan puhelinnumero on tallennettu ensimmäisellä kirjautumis kerralla
Oppilaalta on kysytty lupa kaksi vaiheisen kirjautumisen aktivoimiseen
JALOsta ollaan kirjauduttu ulos


## Testiaskeleet (Test Steps)
1. Kirjaudutaan JALOon Oppilaana. 
2. JALO ilmoittaa että se vaatii kaksi vaiheisen tunnistuksen
3. JALO ilmoittaa soittavansa oppilaan puhelimeen
4. JALO lähettää spostin ilmoittamalla siitä asianomaisille arvioijille
5. Oppilan puhelin soi
6. Oppilas vastaa ja naputtaa tunnistuskoodinsa puhelimeen painaen ruutu-näppäintä
7. Puhelin ilmoittaa onnistuneesta kytketymisestä ja toivottaa hyvää päivän jatkoa
5. JALO avaa pääsyn järjestelmään


## Huomioitava testin aikana

    Huomio 1 - Tarkista että JALO aktivoi kaksi vaiheisen kirjautumisen
    Huomio 2 - Tarkista että puheli on verkossa

## Testin lopputilanne (End-State)
* JALOon on kirjauduttu kaksi vaiheisen prosessin kautta onnistuneesti

## Testin "tuomio"/tulos (Pass/Fail Criteria):

    PASS: JALO aktivoi kaksi vaiheisen tunnistuksen ja siihen oikein vastaamalla JALO päästää sisään
    FAIL: Kaksi vaihe tunnistus ei aktivoidu, 
          Prosessi ei tunnista oikeaa salasanaa
          Prosessi päästää sisään millä tahansa salasanalla
          Tunnistuksen jälkeen prosessi ei päädy onnistuneeseen sisään kirjautumiseen
