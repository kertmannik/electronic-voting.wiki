## Automaattestimine Seleniumiga

Automaattestide teostamiseks kasutasime Seleniumit ChromeDriver'iga.  
Testid katavad minimaalselt nõutud funktsionaalsust:
* isiku tuvastamine
* tuvastatud isiku võimalus lisada end kandidaadina konkreetsesse piirkonda
* konkreetse kandidaadi poolt hääletamine
* oma hääle tühistamine konkreetsele kandidaadile
* kandidaatide otsimine nime, partei ja piirkonna järgi
* hääletustulemuste jälgimine reaalajas
* statistika tegemine häälte jagunemise kohta kogu riigis, piirkondade lõikes ja parteide lõikes

## Lisaks

Et Smart-ID'ga autentimisel on meie rakenduses oluline koht, sai kirjutatud ka Smart-ID testimiseks Unit-test ning integratsioonitest.  

Samuti kirjutasime integratsioonitestid, millega kontrollisime, et avalehel kuvatakse kindlasti kandidaatide tabelit ning et statistika lehel on näha häälte jagunemist kandidaatide lõikes.