Ei toiminnallinen suorituskyky vaatimus 2

| Henkilön luominen JALOon ja siitä ilmoitus käyttäjälle spostilla enintään vie enintään 15 sekuntia|
| :-------------|
| **Actor: Järjestelmä suunnittelija**|
| 1. Henkilön luominen JALOon kestää enintään 10 sekuntia|
| 2. Mitataan kaksivaiheisen tunnistumisen toisen vaiheen onnistuneesta kirjautumisesta spostiin joka vastaanotetaan Office 365:een|
| 3. Mitattavaan järjestelmään kuuluu kirjautumisen toisen vaiheen vastineen lähettäminen, vastaanotto JALOssa, tietojen kerääminen titokannoista, tallentaminen sekä spostin lähetys ja vastaanotto|
|  |
|  |
|  |
| Testausta: Mitattava eri käyttöjärjestelmillä aika 15 sekuntia (Windows 10, Android Nougat, iOS 10, Ubuntu 16.04.2)|
| Mittaus menetelmä: sekunti kello ja arviointi käyttäjän toisen vaiheen varmistuskoodin lähettämisestä JALOn lähettämään spostiin onnistuneesta käyttäjän luomisesta. Mobiili järjestelmässä sallitaan 5000ms lisä latenssi|
