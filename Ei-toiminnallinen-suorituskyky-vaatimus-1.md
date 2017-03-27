Ei toiminnallinen suorituskyky vaatimus 1

| JALOon kirjautumisen kestoaika maksimissaan 5 sekuntia|
| :-------------|
| **Actor: Järjestelmän suunnittelija**|
| 1. JALOon kirjautuminen käyttäen Firefox v52 (tai uudempi versio) kestää enintään 5 sekuntia|
| 2. Kirjautumiseen kuuluu Windows laitteilla sekä Android että iOS laitteilla tehtävä kirjautuminen|
| 3. Kirjautuminen mitataan käyttäjän onnistuneesti syötetystä salasanasta JALOn UI:n käyttöliittymän tervehdyksen saamiseen (aktiivisessa tilassa, käyttäjä voi tehdä valintoja JALOn UI:lta sen jälkeen|
| 4. Mobiili järjestelmän kautta hyödynnettäessä tullaan hyväksymään piempiäkin aikoja langattoman järjestelmän lisätessä latenssia 5000ms asti. |
|  |
|  |
| Testausta: Mitattava eri käyttöjärjestelmillä että kirjautumisaikaa 5 sekuntia (Windows 10, Android Nougat, iOS 10, Ubuntu 16.04.2)|
| Mittaus menetelmä: sekunti kello ja arviointi järjestelmän akiiviseksi tulemisesta|
