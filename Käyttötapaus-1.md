## Käyttötapaus 1: Oppilaan JALOon rekisteröityminen

![](https://www.lucidchart.com/publicSegments/view/93bd8a0e-0358-4ed4-bcb0-96c02e704d86/image.png)

Laatija Arto Ylikoski
* 20.3.2017 / V1.01
* Kirjautumis prosessi


### JALOon kirjautumisen käyttäjäroolit
* rooli 1 Oppilas - Luku- ja kirjoitusoikeudet 
* rooli 2 JALO (järjestelmä) - Luku- ja kirjoitusoikeudet 
* rooli 3 Pääkäyttäjä - Kaikki oikeudet 

### Esitiedot/ehdot
* JALOlla on yhteys JAMKin perus käyttäjäkantaan ja tuntee siten kaikki JAMKin oppilaiksi rekisteröidyt
* Oppilaalla oletetaan olevan JAMK tunnukset ennen JALOon kirjautumista
* Oppilas on kirjautunut JAMKin järjestelmään ennenkuin aloittaa uuden käyttäjän kirjautumisen JALOon
* Oppilaalla on JAMKin oppilastunnus jota käytetään myös JALOon kirjauduttaessa

### Käyttötapauksen kuvaus
| Oppilaan JALOon rekisteröityminen| Actor, joka tekee toiminteen          |
| :-------------|:-------------|
| **Oppilas**|
| 1. JALOn www-osoitteeseen meneminen selaimella (www.jamk-jalo.fi) |Oppilas|
| 2. JALOn tunnistaa käyttäjällä olevan JAMK:n järjestelmän tunnus mutta tunnus puuttuu JALOsta|JALO|
| 3. JALO tarjoaa automaattisesti uuden käyttäjän kirjautumista JALOon|JALO|
| 4. Käyttäjätunnuksen valinta (JALO ehdottaa järjestelmän puolelta jo käytössä olevaa JAMK tunnusta) |JALO| 
| 5. Oppilas antaa käyttäjätunnuksen|Oppilas|
| 6. JALO kysyy käyttäjältä osoitteet ja puhelinnumeron|JALO|
| 7. Oppilas syöttää osoitteet ja puhelinnumeron|Oppilas|
| 8. JALO kysyy salasanan määrittämistä|JALO|
| 9. Oppilas syöttää kahteen kenttään uuden salasanansa| Oppilas|
| 10. JALO hyväksyy salasanan|JALO|
| 11. JALO pyytää syöttämään annettuun puhelinnumeroon lähetettävän varmistus koodin|JALO|
| 12. Oppilas syöttää kännykkäänsä tulleen viestin koodin|Oppilas|
| 12. JALO ilmoittaa onnistuneesta rekisteröinnistä käyttäjälle |JALO|
|  |  | 
|  |  | 
|Poikkeukset |
| P1.1. Osoitteen uudelleen syöttö jos sen menee väärin| Oppilas|
| P2.1. Mikäli JALOssa on jo oppilaan tunnus tarjotaan kirjautumis kentät oppilaalle (tunus, salasana)| Oppilas|
| P5.1. Mikäli oppilas valitsee tunnuksen joka on jo olemassa pyydetään antamaan uusi|Oppilas|
| P7.1. Tyhjät kentät tai ei-sallitut merkit puhelinnumero kentässä antavat ilmoiuksen virheestä ja vaatimuksen tarkistaa kentät|Oppilas|
| P9.1. Kahden kentän sisällön ollessa erilaiset antaa JALO virhe imoituksen ja pyytää tarkistamaan alemman kentän |Oppilas|
| P12.1.Jos koodi ei vastaa JALOn omaa koodia, annetaan virhe ilmoitus ja pyydetään syöttämään koodi uudelleen |Oppilas|
| P12.2.Jos koodi menee kolmesti väärin tarjoaa JALO uuden koodin lähettämistä |Oppilas|
| P12.3.Oppilas saa uuden koodin puhelimeensa ja syöttää se JALOon|Oppilas|

### Lopputulos
Oppilas jolla on JAMK tunnus on onnistuneesti luonut itselleen tunnuksen JALOon. Oppilaan tunnistaminen suoritettu kaksivaiheisen vahvistuksen kautta.

### Käyttötiheys
Uusia JALOon tehtäviä käyttäjä kirjautumisia oletetaan olevan keskimäärin n.10 kappaletta kuukaudessa vuoden mittaan. Virta ei ole tasaista vaan sesonki aikana kirjautumisia voi olla 10 päivässä ja hiljaisina aikoina voi kulua viikkoja että kukaan kirjautuu järjestelmään.

### Muuta 

### Lähde

Tämä wiki-dokumentin runko pohjautuu Julkisenhallinnon suosituksiin

Kiitokset alkuperäisen tekijöille!

http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173

![](https://www.lucidchart.com/publicSegments/view/403732b1-d8dd-468a-9ab3-c3ff46940f72/image.png)
