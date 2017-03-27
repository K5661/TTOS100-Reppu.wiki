# Vaatimusmäärittely


## Sisällysluettelo
* [Johdanto]()
* [Vaatimusmäärittelytyön tilaaja]()
* [Vaatimusmäärittelyn toimittaja]()
* [Palvelu kuvaus]()
* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Tuotteen yleisiä vaatimuksia ja rajoituksia]()
* [Yleiset käyttötapaukset]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Suorituskyky]()
* [Luotettavuus]()
* [Tietoturva]()
* [Palvelu MockUp]()
* [Käytettävyys]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()



## Johdanto

Tässä dokumentissa kuvaillaan vaatimusmäärittely JAMK:in uudelle päättötyönarviointityökalulle.

Jyväskylän Ammattikorkeakoulu JAMK tarvitsee oppilaiden opinnäytetöiden arviointi prosessiin työkalun,
joka tukee niin oppilasta kuin hänen työnsä arvioijia. Tähän mennessä lopputöiden, kuten opinnäytetöitä myös kutsutaan 
arviointi prosessi on perustunut manuaalisesti käytettyyn taulukko lomakkeeseen.
Lopputyön tekemistä varten on JAMK luonut ohjeistus sivun opiskelijoille jossa on esitetty kaikki oleellinen 
lopputyön tekemisen kannalta. Materiaaleihin kuuluu toimiva JAMKin toteuttama dokumentti pohja jolle lopputyö tulee tuottaa ja palauttaa. JAMKin ohjaus materiaaliin kuuluu myös kuvaukset miten dokumentti luodaan ja sen käsitteleminen.
Arvioinnin kannalta JAMK tarjoaa opiskelijalle kuin myös ohjaajille ja muille arvioijille ohjeistuksen 
suositellusta ja myös vaaditusta menettelystä. Tämä löytyy JAMKin verkkosivuilta:

[JAMK Opinnäytetyön arviointi ohje](https://oppimateriaalit.jamk.fi/yamk-kasikirja/opinnaytetyon-arviointi)


Arviointi prosessi itsessään on täysin manuaalinen tänä päivänä jota tosin tukee taulukko johon merkinnät voi tehdä. Sen nopeuttamiseksi ja yhdenmukaistamiseksi tarvitaan työkalu, joka mahdollistaa oppilaan kannalta työn tekemiseen tarvittavien henkilöiden ja varauten liittämisen työhön sekä automatisoimaan kommentointi prosessi molempiin suuntiin niin oppilaalle kuin ohjaajillekin.

### Vaatimusmäärittelytyön tilaaja

JAMK-IT, Karo Saharinen

### Vaatimusmäärittelyn toimittaja

K5661

### Palvelukuvaus

Palvelun tulee toteuttaa sekä lopputyöhön liittyvä prosessi että toteuttaa JAMKissa jo käytössä olevat arviointi kriteerit ohjattuna prosessina siten että sekä oppilaalla ja ohjaajalla on järjestelmän kautta olemassa polku jota kulkea lopputyöhön liittyvä prosessi alusta loppuun asti. Alla nykyinen opinnäytetyön arviointi kriteeristö:

[JAMK Opinnäytetyön arviointi taulukko](http://student.labranet.jamk.fi/%7Esahka/ont/feedback_generator_amk.php)


Toteutuksessa on otettava huomioon asiaan liittyvät tahot joiden välillä lopputyön luomis- ja hyväksyntä prosessi käydään läpi. Kyseessä on vuorovaikutus prosessi, jossa kaikkien osapuolten välinen kommunikointi tulee tapahtua työkalun kautta jotta se saadaan rekisteröityä ja voidaan helpottaa monia asiaan liittyviä prosesseja kuten varauksia ja hyväksyntöjen saamista versioille. Työkalun tulisi myös koota oppilaan kannalta kaikki tarvittavat prosessin osat periaatteella että työkalusta löytyy kaikki asian suhteen vaadittavat asiat ja vaiheet jotta työ saadaan suoritettua hyväksytysti.
Lopputuloksena tulee siten syntyä työkalu, joka tukee ja ohjaa oppilasta koko lopputyön tekemisen läpi ja pitää automaattisesti huolen ohjaajille, tarkastajille ja toimeksiantajille suunnatusta kommunikaatiosta spostin (sähköpostin) kautta sekä myös toiseen suuntaan oppilaalle.

Työkalun toteutuksessa huomioon otettavat aktorit eli eri osapuolet joilla kullakin on oma näkymänsä:
- Oppilas
- Koulutus Vastaava
- Ohjaaja 1
- Ohjaaja 2
- Kielen tarkastaja
- Valtion hallinnon tarkastaja
- Opintokoordinaattori
- Ylläpito

Työkalun määrittelyssä tulee ottaa huomioon mahdollisimman laajasti myös työkalun käyttäjä osapuolet jotta heidän näkemyksensä saadaan työkalun määrittely ja toteuttamis vaiheessa esiin. Myös ne asiaan liittyvät henkilöt jotka eivät tyypillisesti käytä tietotekniikan työkaluja pääsääntöisesti tai tiedetään suosivan muita menetelmiä tulee saada mukaan määrittely ja kommentointi vaiheisiin mukaan. Myös työkalun testaamisvaiheessa ja hyväksynnässä tulee pitää huolta että mahdollisimman laajalti saadaan asiaa käsiteltyä sitä käyttämään tulevien henkilöiden osalta jotta pilotointi vaihe ja sitä seuraava implementointi vaihe saadaan vietyä läpi mahdollisimman joustavasti.


## Asiakastarina

Asiakastarina esitetään kunkin palvelua käyttävän aktorin kannalta. Jokainen kuvaus on siten erilainen ja pitää 
tehdä erikseen jotta asioihin vaikuttavat osapuolet sekä toiminteet tulevat esille.

Tässä kohtaa keskitytään kuvaamaan asiakastarina oppilaan osalta. Sitä varten on koottu asiakas tarina kahdelle sivulle jossa kuvataan: Oppilaan asiakastarina palveluun kirjautumisesta lopputyön aloittamiseen sekä sen työstämisen kautta loppuarvosteluun asti.

[Asiakas tarina](https://github.com/K5661/TTOS100-Reppu/wiki/Asiakastarina-1)

## Sidosryhmät ja profiilikuvaukset

Sidosryhmiä opinnäyte työkaluun kuuluu useita ja kaikkien ryhmien kannalta palvelu koetaan erilaisena. Kaikki asiaan liittyvät sidosryhmät on pyritty kartoittamaan:

| Sidosryhmä | Asiakas ryhmä| Muuta|
| --- | --- | --- |
|[Asiakas 1](Asiakasprofiili-1) | Opiskelija |Värisokea, suomen kieli|
|[Asiakas 2](Asiakasprofiili-2) | Opiskelija |Suomen kieli, painottuu todennäköisesti etäkäyttöön|
|[Asiakas 3](Asiakasprofiili-10) | Opiskelija| Ruotsin kieli|
|[Asiakas 4](Asiakasprofiili-3) | Palvelun tilaaja| Karo Saharinen, JAMK|
|[Asiakas 5](Asiakasprofiili-4) | Valtion valvova viranomainen| Normaali asiakas, Valmistujien tilastotieto valtionosuuksien määrittämistä varten|
|[Asiakas 6](Asiakasprofiili-5) | Koulutus Vastaava | Normaali asiakas, aiheen hyväksyntä ja ohjaajien kuorman ohjaus|
|[Asiakas 7](Asiakasprofiili-6) | Opinto koordinaattori | Normaali asiakas, Oppilaan tietojen tallentaminen järjestelmiin sekä käytäjäoikeuksien avustaminen |
|[Asiakas 8](Asiakasprofiili-7) | Vertaisarvioija| Painottuu todennäköisesti etäkäyttöön|
|[Asiakas 9](Asiakasprofiili-8) | Ohjaaja 1 | Normaali asiakas|
|[Asiakas 10](Asiakasprofiili-9) | Ohjaaja 2 | Normaali asiakas|
|[Asiakas 11](Asiakasprofiili-11) | Uhka | Mahdollisesti useita profiileita, henkilöryhmä jotka eivät näe IT-järjestelmien etenemisen hyötynä vaan ylimääräisenä työnä |
|[Asiakas 12](Asiakasprofiili-12) | Ylläpito, tekninen | Normaali asiakas, palvelun paikallinen ylläpitäjä, 1st tier support joka tarjoaa nopean avun perus käyttötilanteiden ongelmissa  |

Yksityiskohtaiset tiedot löytyvät oheisesta linkistä:

![Asiakasprofiili kuvaukset](https://github.com/K5661/TTOS100-Reppu/wiki/Asiakasprofiili-kuvaukset)


## Sidosryhmäkuva

Sidosryhmä kuvassa esitetään lopputyön työkaluun liittyvät eri toimijat (actors) ja heidän suhteensa palveluun. Myös henkilöprofiili joka muodostaa saattaa muodostaa uhan palvelulle on otettu mukaan jotta se osataan huomioida ajoissa.

[Sidosryhmäkuva](https://github.com/K5661/TTOS100-Reppu/wiki/Sidosryhm%C3%A4-kuva)



## Asiakaspolku

Kullakin käyttäjäryhmällä on oma asiakaspolkunsa sillä kukin käyttää palvelua ja sen tarjoamia työkaluja eri tavalla. Ne kaikki tulisi käydä läpi erikseen jotta saadaan hahmotettua eri vaiheet ja interaktiot. Tässä tapauksessa tarttumapinta kuvausta käytetään hahmottamaan Opiskelija -asiakasryhmän asiakaspolun läpi kulkemiseen.

Asiakaspolku kuvaus löytyy oheisesta linkistä:

[Asiakaspolku](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


## Tuotteen yleisiä vaatimuksia ja rajoituksia

Jalon toteutuksessa tulee ottaa huomioon seuraavat yleiset vaatimukset sekä rajoitukset:

JALOn tulee toteuttaa Oppilaan ja hänen työtään arvioivien henkilöiden kommunikaatio ympäristö. 

Järjestelmällä tulee olla rajoitetut erilaiset toiminta alueet ja oikeudet Oppilaalle, Koulutus Vastaavalle, Ohjaaja 1:lle, 
Ohjaaja 2:lle, Vertaisarvioijalle, Opinto koordinaattoreille, Kielen tarkastajalle, Ylläpitäjälle, Toimeksi antajalle ja Ulkopuolisille tarkastajille.

Järjestelmän tulee pitää kirjaa kaikista järjestelmään tehtävistä kirjautumisista, talletuksista,
kommenteista, arvioinneista ja hyväksynnöistä. Tarvittassa pitää pystyä esittämään myös historia aikajanalla muutoksista.

JALOn tulee tukea myös nykyisin hyvin nykyisiä tyypillisiä käyttötapoja eli 
- Mobiili käyttö lopputyön vaiheiden ja kommunikaation seurantaan
- Etäkäyttö kaikille palvelun ominaisuuksille

Kommunikaatio väylänä eri toimijoiden välillä toimii Office 365 applikaatiot eli tässä tapauksessa Outlook 365 sposti järjestelmä. Sitä kautta informoidaan kutakin osapuolta prosessin eri vaiheissa vaaditulla tavalla tehtävistä toimenpiteistä. Office 365 kalenteri toiminteen avulla hoidetaan tapaamisten ja seminaarien järjestelyt ja tilojen varaukset kun opplias tai ohjaaja syöttää päiväykset JALOn aikataulu kenttiin.

JALOssa tulee olla näkyvissä aikataulu lopputyön suhteen graafisena johon opiskelija syöttää jo alkuvaiheessa tavoitteensa sekä eri vaiheiden arvioidut 

Palvelun tulee pitää sisällään riittävä tietoturvallisuus jotta voidaan varmistua ympäristön koskemattomuudesta niin paikallisessa kuin myös etäkäytössä, myös mobiileihin järjestelmiin.


## Yleiset käyttötapaukset (2)

JALO palveluun tulee toteuttaa yleisiä käyttötapauksia sen eri vaiheisiin jotta kaikille käyttäjille on olemassa heidän tarvitsemansa toiminteet. Oheinen UML -kuvaus esittää pääpiirteittäin JALO palvelun tyypilliset prosessi vaiheet lopputyön seminaariin asti jotka ovat oppilaan kannalta oleelliset käyttötapaus alueet.
 
![](https://www.lucidchart.com/publicSegments/view/9b488415-d228-4e6d-a47b-26d0fca322b7/image.png)


Tässä tutkielmassa on otettu lähempään tarkasteluun seuraavat käyttötapaukset yksityiskohtaisesti:

[Lopputyöaiheen hyväksyttäminen JALOn kautta](https://github.com/K5661/TTOS100-Reppu/wiki/K%C3%A4ytt%C3%B6tapaus-2)

[Oppilaan JALOon rekisteröityminen](https://github.com/K5661/TTOS100-Reppu/wiki/K%C3%A4ytt%C3%B6tapaus-1)



## Palveluun liittyvät toiminnalliset vaatimukset (10)

JALO palveluun määritetään toiminnallisia vaatimuksia, joiden toteuttamisen kautta voidaan myös seurata ja ohjata palvelun toteuttamista. Toiminnalliset vaatimukset on koottu yhdessä palvelun tilaajan kanssa sekä huomioon ottaen käyttäjä ryhmien haastatteluissa esiintulleita ominaisuus vaatimuksia. 

Alla olevassa taulukossa on esitetty 10 toiminnallista vaatimusta esimerkkinä kymmenistä vastaavista:

| ID | Vaatimuksen kuvaus | Kategoria | Vastuullinen | Tila|
|:-:|:-:|:-:|:-:|:-:|
| VA-1056 | Koulutus Vastaavan täytyy voida muuttaa Ehdotus tilassa olevan dokumentin tilaksi Hyväksytty tai Hylätty| Aiheen hyväksyttäminen | Koodaaja 2 | Toteutettava|
| VA-1057 | Opiskelijan täytyy voida muokata Ehdotustaan | Aiheen hyväksyttäminen | Koodaaja 2 | Toteutettava|
| VA-2059  | Lopputyö dokumentin täytyy versioitua, kun talletetaan uusi versio järjestelmään  | Ohjaaja 1 kommentointi | Koodaaja 2 | Toteutettu |
| VA-2063 | Lopputyön versiointi järjestelmän tekemänä koskee vain oppilaan palauttamia ja tallettamia dokumentteja.  | Ohjaaja 1 kommentointi | Koodaaja 1 | Toteutettu |
| VA-2066 | Kommentointu Lopputyö pitää pystyä tallentamaan myös Ohjaajan toimesta.  | Ohjaaja 1 kommentointi | Koodaaja 1 | Toteutettava |
| VA-2068 | Oppilaan pitää pystyä lukemaan Ohjaajan versio ja palaute.  | Ohjaaja 1 kommentointi | Koodaaja 1 | Toteutettava |
| VA-2069 | Oppilaan lukiessa Ohjaajan kommentoinnit järjestelmä rekisteröi sen.  | Ohjaaja 1 kommentointi | Koodaaja 1 | Toteutettava |
| VA-4064 | Uuden dokumentin tallentuessa järjestelmään, lukittuu vanha editoitu versio.  | Ohjaaja 2 kommentointi | Koodaaja 1 | Toteutettava |
| VA-4067 | Vain uusinta talletettua lopputyö versiota saa kommentoida.  | Ohjaaja 2 kommentointi | Koodaaja 1 | Toteutettava |
| VA-4068 | Lopputyön kommentointeja ei voi muokata oppilaan toimesta .  | Ohjaaja 2 kommentointi | Koodaaja 1 | Toteutettava |


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

Palveluun liittyvät ei toiminnalliset vaatimukset kuvaavat välttämättömiä toteutettavia toiminteita jotka tukevat palvelun toimintaa mutta eivät suoranaisesti näy palvelun käyttäjille. Ylläpitäjä puolestaan tulee käyttämään ainakin osaa näiden vaatimusten kautta toteutettavista ominaisuuksista:

| ID | Ei-toiminnallinen vaatimuksen kuvaus | Kategoria | Vastuullinen | Tila|
|:-:|:-:|:-:|:-:|:-:|
| VA-8036 | Palvelua pitää pystyä käyttämään kaikilla neljän pääkäyttöjärjestelmän selaimella (Windows 10, Android Nougat, iOS 10, Ubuntu 16.04.2) | Yhteensopivuus | Koodaaja 1 | Toteutettava|
| VA-8037 | Palvelun käyttökustannusten tulee olla mahdollisimman alhaiset | Toiminta kustannukset | Järjestelmä suunnittelija 1 | Toteutettava|
| VA-8039  | Palvelulle on oltava olemassa tuki virhetilanteiden hallitsemiseksija korjaamiseksi | Toimintavarmuus | Koodaaja 2 | Toteutettava |
| VA-8033 | Palvelun tulee mahdollistaa etätyöskentely | Järjestelmän saatavuus | Järjestelmä suunnittelija 1 | Toteutettava |
| VA-8036 | Palvelun tulee mahdollistaa mobiili työskentely | Järjestelmän saatavuus | Järjestelmä suunnittelija 1 | Toteutettava |


### Suorituskyky

JALO -järjestelmän suorituskyky on oleellista olla tasolla joka tukee ja auttaa sen käyttäjiä suoritumaan päivittäisistä lopputyöhön liittyvistä asioista. JAMKin ollessa kansainvälisesti tunnustettu oppilaitos sen järjestelmien tulee pystyä tukemaan oppilaitaan niin kotimaassa kuten myös mahdollisia toimeksiantoja myös ulkomailla tehtäviä lopputyö tutkintoja varten.

Järjestelmän tulee pystyä suoriutumaan myös isoista kuormista, käyttäjiä voi olla kerralla 200 kappaletta tekemässä talletuksia, editointeja, kommentointeja sekä järjestelmä lähettämässä samanaikaisesti viestitystä prosessiin liittyvistä vaiheista asianosaisille. Suorituskyky tulee pystyä takaamaan myös etäkäytössä. 

Normaaliolosuhteissa paikallisesti JAMKin rakennusten sisältä järjestelmää käytettäessä latenssien tulee olla alle 70ms tasoa jotta dokumentin editoiminen JALOssa ilman latausta paikalliselle työasemalle voidaan tukea. Tällöin JALO pystyy oman käyttövarmuutensa kannalta varmentamaan sen ettei paikallisen laitteiston toiminta häiriö pyyhkäise pois kesken olevaa työtä vaan se on turvassa JAMKin järjestelmässä editointi tilassa edelleen.
 
Mobiili järjestelmän kautta sallitaan 250ms latenssi vasteissa verkon latenssien vaikuttaessa asiaan. Mikäli järjestelmä käytetään ulkomailta voivat viimeet olla vielä pidempiä, jopa 2000ms asti.

Käyttäjän käyttäessä järjestelmää on oleellista että toiminteet pystytään myös järjestelmän kannalta tekemään riittävnä nopeasti. Määritelmät kestoajoista ovat toiminne kohtaisia.

| ID | Vaatimuksen kuvaus | Suorituskyky | Vastuullinen | Yksityiskohdat|
|:-:|:-:|:-:|:-:|:-:|
| VA-1034 | JALOon kirjautumisen kestoaika | <5s | Järjestelmä suunnittelija | Linkki taulukon alla|
| VA-1035 | Henkilön luominen JALOon ja siitä ilmoitus käyttäjälle spostilla | <15 sekuntia | Järjestelmä suunnittelija| Linkki taulukon alla|

[Yksityiskohdat VA-1034](
https://github.com/K5661/TTOS100-Reppu/wiki/Ei-toiminnallinen-suorituskyky-vaatimus-1)

[Yksityiskohdat VA-1035](
https://github.com/K5661/TTOS100-Reppu/wiki/Ei-toiminnallinen-suorituskyky-vaatimus-2)



### Luotettavuus

JALO järjestelmän tulee olla luotettavuudeltaan 24/7 saatavilla sen käyttäjille. Käyttäjien käyttöajat voivat olla mihin tahansa aikaan vuorokaudesta. Palvelun pitää siten olla kahdennettu siten että pääpalvelimen mahdollisen vikaantumisen aikana on olemassa välittömästi toimintavalmiudessa varmistuspalvelin. Tietokanta järjestelmä on siten Master-Master tyyppinen kahdennettu systeemi jossa molemmilla palvelimilla on 1:1 sama sisältö. Molemmat oat online koko ajan.

| ID | Vaatimuksen kuvaus | kategoria | Vastuullinen |Tila|
|:-:|:-:|:-:|:-:|:-:|
| VA-7026 | Palvelun toimintavarmuuden on oltava 24/7 johtuen oppilaiden ja ohjaajien ajankäytöstä ympäri vuorokauden | Toimintavarmuus | Koodaaja 1 | Toteutettava|
| VA-7028  | Palvelusta on otettava säännöllisin väliajoin varmuuskopiot, vähintään 24h välein | Luotettavuus | Järjestelmä suunnittelija| Toteutettava |
| VA-7029 | Tietokannalle on toteutettava master-master kopio järjestelmä jossa kaksi kantaa pitää sisällään 1:1 saman sisällön| Toimintavarmuus | Järjestelmä suunnittelija | Toteutettava|



### Tietoturva

JALO järjestelmän tulee suojata käyttäjiään ulkopuolisilta vihamielisiltä hyökkäyksiltä kuin myös vahingossa tapahtuvilta virheiltä jotka voisivat johtaa tietojen muuttumiseen tai katoamiseen. Ulkopuolisten hyökkäyksien estämisessä tulee tehdä oma tutkielma ottaen huomioon edellä mainittu 24/7 palvelun saatavuus. 

Tietoturvaan vaikuttaa useat eri järjestelmän kohdat ja niissä käytettävät suojaukset ja salaukset. Alla on esitetty kaksi tietoturva vaatimusta joilla pystytään takaamaan yhteyden suojaus sekä sisään kirjautumisen varmistus.

| ID | Vaatimuksen kuvaus | kategoria | Vastuullinen | Yksityiskohdat|
|:-:|:-:|:-:|:-:|:-:|
| VA-9020 | Selain yhteydellä on käytettävä TLS v1.2 suojausta| Tietoturva | Järjestelmä suunnittelija | Linkki taulukon alla|
| VA-9022 | JALOn käytettävä kaksivaiheista tunnistautumista| Tietoturva | Järjestelmä suunnittelija | Linkki taulukon alla|

[Yksityiskohdat VA-9020](
https://github.com/K5661/TTOS100-Reppu/wiki/Ei-toiminnallinen-tietoturva-vaatimus-1)

[Yksityiskohdat VA-9022](
https://github.com/K5661/TTOS100-Reppu/wiki/Ei-toiminnallinen-tietoturva-vaatimus-2)


### Käytettävyys

Palvelun on oltava käytettävissä kaikille käyttäjäryhmille. Mukaan luetaan myös henkilöt joilla on olemassa jokin rajoite tai muu pääkäyttäjä ryhmistä poikkeava ominaisuus jonka perustella järjestelmään pitää tehdä poikkeuksia jotta nämä käyttäjä luokat saadaan tuettua.

| ID | Vaatimuksen kuvaus | kategoria | Vastuullinen | Tila|
|:-:|:-:|:-:|:-:|:-:|
| VA-0500 | UI:n otettava huomioon värisokeat henkilöt | Käytettävyys | UI suunnittelija | Toteutettava
| VA-0505 | Järjestelmän kieli on oltava mahdollista vaihtaa | Käytettävyys | UI suunnittelija | Toteutettava
| VA-0506 | Tarvittaessa järjestelmän pitää pystyä lukemaan käyttäjälle annettu palaute | Käytettävyys | UI suunnittelija| Pienempi prioriteetti | 
| VA-507 | Järjestelmän fontti koko on oltava muutettavissa | Käytettävyys | UI suunnittelija | Toteutettava


## Palvelu MockUp-prototyyppi

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

![](https://openclipart.org/image/800px/svg_to_png/236916/1452485143.png&disposition=attachment)


## Tärkeimmät tunnistetut ominaisuudet (Features)

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |

Automaattinen spostin lähettäminen
Kommentoidun dokumentin lataaminen järjestelmään
Oppilaan kerättävä hyväksynnät V1.0 dokumentilleen (Ohjaaja 1, Ohjaaja 2, kielen tarkastaja).

## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 


# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve


### Dokumentit, standardit ja lähteet

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 

