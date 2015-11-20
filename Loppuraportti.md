**Projekti Siri**

Projektiryhmä:
Kari Kinnunen
Jouni Hämäläinen
Mika Manninan
Seija Karttunen

Projektin tarkoitus oli tuottaa pieni osa toiminnallisuutta asiakkaanhallintajärjestelmään.
Järjestelmä nimeksi sovittiin Siri. 

Projektissa käytetyt teknologiat olivat -Git(Hub) -CSS -Spring -Maven -MySql -Java 7 -JPA
-Jenkins. Projekti perustui kurssilla tehtyyn harjoituksen esimerkkiin Spring_tietokone_jpa_webmvn.
Siinä haasteena oli Java-pohjainen konfigurointi, jolloin XML:iin perustuvista esimerkeistä ei ollut apua.
Suunnitelmana oli myös integroida Spring security esimerkki Siri:iin, jolloin käyttäjän tunnistus ja security olisi tullut pienellä työllä. Ponnisteluista huolimatta sitä ei saatu toimimaan. Login sivulle saakka päästiin mutta siitä eteenpäin ei toiminut. Käyttäjien hallinta ja tunnistus tehtiin itse hyvin simppelinä toteutuksena.

Projektiryhmän tavoitteena ei ollut niinkään tuottaa mahdollisimman montaa toiminnallisuutta
vaan pikemminkin opiskella kurssilla vielä vähän hämärän peittoon jääneitä asioita ja 
saada rutiinia uusien työkalujen käyttöön. Tarkoituksena oli että kaikki kehitystyöhön liittyvät asiat olisi
ainakin jollakin tasolla huomioitu esim. JUnit testit ( DAO ja kontrolleri testit), validointi ja logitus, lokalosointi jne.  Kommentointi ja virhetilanteiden käsittely jäi ajanpuutteen vuoksi vähälle.

Projektiryhmä taktiikka oli tekemisen kautta oppiminen. Alkupään suunnittelu jätettiin minimiin ja jotta itse tekemiseen jäi enemmän aikaa. Aikaa tosin paloi enemmän kuin normaali 7 tuntia päivässä. Joskus saattoi mennä puolille öin :).

Projektiryhmän yhteistyö sujui hyvin etätyöstä huolimatta. Skypechat oli kokoajan päällä ja puheyhteys tarvittaessa. Pari kertaa kokoonnuttiin muissa tiloissa kun Tikanmaja ei ollut käytettävissä.

Suurimpia haasteita projektissa oli Java-konffauksella toimivan Springin sekä gitin käyttö.
(useimmat olivat käyttäneet aikaisemmin SVN:ää)
Niiden opiskeluun meni paljon aikaa ja välillä ratkaisut olivat aika tuskan takana.
Kurssin koneet ovat myös aika tehottomia ja STS saattoi kaatua monta kertaa päivässä.
Pakkoresetti koneelle aiheutti myös koodin korruptoitumista, jolloin päivän työ saattoim mennä hukkaan.


Projektiin valittiin 10 user storya asiakkaan listalta.
Kahdessa viikossa niistä saatiin valmiiksi 4 tärkeintä
- Käyttäjien hallinta
- Käyttäjien roolien hallinta
- Asiakkaan hallinta
- Yritysten hallinta

Suurimman päävaivaa aiheuttaneet ongelmat:
- JPA konffausten ymmärtäminen niin että pystyi lisäämään tarvittavat konffaukset ( mm. kuvahakemisto ) 
- Spring security
- DAO testaus
- Controller testaus ( Mockito ) 



Havaitut puutteet toteutuksessa:
- loggautunut user ei näy joka sivulla ( user on kyllä sessiossa )
- Validoinnit tehty vain perustasolla, esim. puh. numeron tarkistus puuttuu
- lokitus vain joissakin luokissa
- vain admin sivulla tarkistus käyttäjän roolista






