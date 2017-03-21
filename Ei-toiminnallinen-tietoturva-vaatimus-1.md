Ei-toiminnallinen tietoturva vaatimus 1

| Selain yhteydellä on käytettävä TLS v1.2 suojausta|
| :-------------|
| **Actor: Järjestelmän toteuttaja**|
| 1. Suojatakseen yhteyden käyttäjän sekä JALOn välillä on sallittava vain TLSv1.2 (Transport Layer Security) tason yhteys|
| 2. JALOon on luotava trusted PKI (Public Key Infrastructure) tunnetun CA:n (Certificate Authority) myöntämänä sertifikaattina joka voidaan jäljittää trusted root certificate toimittajaan asti|
| 3. Käytettävä X.509 v3 sertifikaattiin pohjautuvaa PKI:tä|
|  |
|  |
|  |
| Testausta: Varmistettava että salaus toimii ja selaimen (Firefox) yläkulmassa näkyy vihreä avain koodi turvallisen yhteyden merkkinä|
