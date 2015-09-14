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