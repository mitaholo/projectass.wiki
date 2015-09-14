# Testi 1

### Testitapaus ID : TCID0001
Testitapauksen suunnittelija: Project Ass
Date : 14.09.2015

#### Testin kuvaus(Topic): Miten järjestelmä reagoi, jos useampi käyttäjä editoi samaa lappua yhtä aikaa?
Vaatimus/Syy: (VaatimusREQID0001)- Järjestelmä ei saa hajota tai kadottaa dataa usean käyttäjän editoidessa samaa lappua samanaikaisesti
Alkutilanne (Pre-state): Kaksi käyttäjää samalla lankulla yhtä aikaa

#### Testiaskeleet (Test Steps)
1. Käyttäjä A kirjautuu sisään
2. A luo lankun
3. A luo lankulle lapun
4. A jakaa lankun käyttäjälle B
5. Molemmat käyttäjät alkavat editoida lappua ja kirjoittavat sille erilaiset tekstit.
6. A tallentaa tekemänsä muutokset B:n ollessa vielä editoimassa lappua.
7. B tallentaa omat muutoksensa.

#### Testin lopputilanne (End-State)
Molemmat käyttäjät ovat tallentaneet tekemänsä muutokset. Mitä lapulla näkyy?

#### Testin "tuomio"/tulos (Pass/Fail Criteria):
PASS Järjestelmä ilmoittaa käyttäjälle B editoitavan lapun muuttuneen tai säilyttää muulla keinolla A:n tekemät muutokset B:n tallentaessa omansa.
FAIL A:n tekemät muutokset katoavat bittiavaruuteen tai koko järjestelmä kaatuu ja internet tuhoutuu.

# Testi 2

### Testitapaus ID : TCID1243

* Testitapauksen suunnittelija: Project Ass
* Date : 14.09.2015

### Testin kuvaus(Topic): Tarkista voiko lähetettävään taustakuvaan piilottaa mukaan haitallista koodia ja siirtyykö koodi tietokantaan.

* Vaatimus/Syy: (VaatimusREQID10694)- Tietokantaan ei saisi tulla ylimääräistä dataa.
* Alkutilanne (Pre-state): Käyttäjä ei ole vielä ladannut taustakuvaa.

### Testiaskeleet (Test Steps)

* Avaa palvelun verkkosivu
* Hanki "saastutettu" taustakuva tai luo sellainen.
* Kirjaudu sisään ja paina enter
* Odota kunnes palvelun etusivu aukeaa
* Lataa palveluun haitallinen taustakuva
* Lataa ladattu tastakuva ja katso, onko haitallinen koodi suodatettu pois kuvasta. Vaihtoehtoisesti katso kuva palvelimelta

### Testin lopputilanne (End-State)

Testaajalla on hallussaan palvelun kautta suodatettu kuva ja on tarkistettu onko kuva haitallinen vai ei.
Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kuvassa ei ole haitallista koodia FAIL Kuvassa on haitallista koodia

# Testi 3

### Testitapaus ID : TCID1273

* Testitapauksen suunnittelija: Project Ass
* Date : 14.09.2015

### Testin kuvaus(Topic): Tarkista onko lähetettävässä taustakuvassa koko rajoituksia.

* Vaatimus/Syy: (VaatimusREQID10674)- Tietokantaan ei saisi tulla yltiö raskasta dataa.
* Alkutilanne (Pre-state): Käyttäjä ei ole vielä ladannut taustakuvaa.

### Testiaskeleet (Test Steps)

* Avaa palvelun verkkosivu
* Hanki suuri kokoinen (yli 5000x5000) taustakuva tai luo sellainen.
* Kirjaudu sisään ja paina enter
* Odota kunnes palvelun etusivu aukeaa
* Lataa palveluun suurikokoinen taustakuva
* Lataa ladattu tastakuva ja katso hyväksytäänkö yli suuri taustakuva palvelimelle

### Testin lopputilanne (End-State)

Testaaja on ladannut kuvan selaimelle ja on tietoinen saiko kuvan lähetettyä palvelimelle vai ei.
Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kuvaa ei ladata palvelimelle FAIL Kuva ladataan palvelimelle