### Testitapaus ID : TCID1243

* Testitapauksen suunnittelija: ArttuHeinonen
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