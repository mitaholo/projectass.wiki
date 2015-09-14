### Testitapaus ID : TCID1234
Testitapauksen suunnittelija: NarsuMan
Date : 26.06.2015

### Testin kuvaus(Topic): Tarkista kirjautumiseen kuluva aika palvelun ollessa kuormitettu 50 %
Vaatimus/Syy: (VaatimusREQID10202)- Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (5) sekuntia
Alkutilanne (Pre-state): Palvelu saavutettavissa, Kuormitusgeneraattori asetettu 50 %iin. Testaajalla käytössä kello ajanottoa varten.

### Testiaskeleet (Test Steps)
Avaa palvelun verkkosivu
Nollaa ajanotto (kello)
Kirjaudu sisään ja paina enter (käynnistä samalla ajanotto)
Odota kunnes palvelun etusivu aukeaa ja näet "Willkommeniah"-viestin
Pysäytä kello
Kirjaa kulunut aika
Kirjaudu ulos palvelusta

### Huomioitava testin aikana
Huomioi: Kirjautumisen aikana näyttö ei välky
Huomioi: Lokalisaatio ja kellon aika ovat samat kuin käyttäjän aiemin valitsemat.
Huomioi: Tervetuloviesti ilmestyy välittömästi

### Testin lopputilanne (End-State)
Kirjatumissivu näkyvissä ja uusi käyttäjä voi kirjautua palveluun.

### Testin "tuomio"/tulos (Pass/Fail Criteria):
PASS Aikaa kului < 5 sekuntia FAIL Aika > 5 sekuntia