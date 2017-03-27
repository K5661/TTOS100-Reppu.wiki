## Käyttötapaus 3: Dokumentin lataaminen JALOon

![](https://www.lucidchart.com/publicSegments/view/7e79adaf-7fb1-4adb-912f-0b0946dec676/image.png)

Laatija Arto Ylikoski
* 26.3.2017 / V1.01
* Dokumentin tallentamis prosessi


### JALOon dokumentin tallennuksen käyttäjäroolit
* rooli 1 Ohjaaja - Luku- ja kirjoitusoikeudet 
* rooli 2 JALO (järjestelmä) - Luku- ja kirjoitusoikeudet 
* rooli 3 Pääkäyttäjä - Kaikki oikeudet 

### Esitiedot/ehdot
* JALOlla on yhteys JAMKin perus käyttäjäkantaan ja tuntee siten kaikki JAMKin ohjaajiksi nimetyt henkilöt
* Ohjaajalla on JAMKin ohjaajatunnus jota käytetään myös JALOon kirjauduttaessa
* JALO tietää mistä dokumentti versiosta Ohjaaja on tulostanut lopputyöversion

### Käyttötapauksen kuvaus
| Ohjaajan JALOon tallentaminen| Actor, joka tekee toiminteen          |
| :-------------|:-------------|
| **Ohjaaja**|
| 1. JALOn www-osoitteeseen meneminen selaimella (www.jamk-jalo.fi) |Ohajaaja|
| 2. Ohjaaja antaa käyttäjätunnuksen|Ohjaaja|
| 3. Ohjaaja antaa salasanansa |Ohjaaja|
| 4. JALO avaa ohjaajan näkymän |JALO|
| 7. Ohjaaja valitsee näkymästä dokumentin palautuksen (check in) |Ohjaaja|
| 8. JALO tarjoaa versiot joista se tietää dokumentin tulostetun (check-out) |Ohjaaja|
| 9. Ohjaaja valitsee dokumentti version annetusta listasta| Ohjaaja|
| 10. JALO tarjoaa kentän jolla joko hakea dokumentti tai sitten tehdä drag-and-drop toiminne|JALO|
| 11. Ohjaaja valitsee hakemalla dokumentin ja painaa "talleta" näppäintä|Ohjaaja|
| 12. JALO tekee dokumentin tallentamisen|JALO|
| 13. JALO ilmoittaa onnistuneesta latauksesta Ohjaajalle |JALO|
| 14. JALO lähettää automaattisesti spostin oppilaalle |JALO|
|  |  | 
|  |  | 
|Poikkeukset |
| P1.1. Osoitteen uudelleen syöttö jos se menee väärin| Ohjaaja|
| P2.1. Käyttäjätunnuksen uudelleen syöttö jos se menee väärin| Ohjaaja|
| P3.1. Salasanan uudelleen syöttö jos se menee väärin| Ohjaaja|
| P7.1. Valinnan uusiminen Ohjaajan toimesta mikäli se menee väärin| Ohjaaja|
| P8.1. Paluu "takaisin" option kautta mikäli tuli valittua väärä dokumentti| Ohjaaja|
| P10.1. Toiminnon peruutus ohjaajan toimesta mikäli tulee valittua väärä dokumentti|Ohjaaja|


### Lopputulos
Ohjaaja saa onnistuneesti tallennettua järjestelmään kommentoimansa dokumentin
ja Jalo lähettä siitä tiedon oppilalle.

### Käyttötiheys
Uusia JALOon tehtäviä dokumentin tallennuksia Ohjaajalta voidaan olettaa enintään yksi viikossa. 

### Muuta 

### Lähde

Tämä wiki-dokumentin runko pohjautuu Julkisenhallinnon suosituksiin

Kiitokset alkuperäisen tekijöille!

http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173
