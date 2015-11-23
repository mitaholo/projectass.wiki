.. default-role:: code

============
Tapaus Mikko
============

Selain: Firefox
Käyttöjärjestelmä: Ubuntu

Mikko Holopainen
Ammatti: Turhautunut opiskelija
Ikä: Vanha

Haluaa vain saada tehtävän pois alta ja jatkaa harjoitustöiden tekemistä.


Päätoimija: Mikko Holopainen

Rooli: Admin


=====================
Tapaus Mikko - Testit
=====================

Mikko haluaa päästä korjaamaan tiettyä HT1:n testiään, mutta ensin se pitäisi löytää.

.. code:: robotframework

   *** Settings ***
   Library  Selenium2Library  5


Mikko avaa tietokoneensa selaimen

.. code:: robotframework

   *** Test Cases ***

   Avataan selain
      Open Browser  http://localhost/testlink/login.php  Firefox
      Maximize Browser Window
      Set Selenium Speed  0.5


Mikko kirjautuu sisään omilla tunnuksillaan

.. code:: robotframework

   *** Test Cases ***

   Login
      Input Text  tl_login  mitaholo
      Input Password  tl_password  salasana
      Click Button  login_submit
      Location Should Be  http://localhost/testlink/index.php?caller=login


Mikko ei muista testinsä ID:tä, mutta sen nimi oli "Trainerin arvosteleminen".
Mikko yrittää syöttää sen hakukenttään

.. code:: robotframework

   *** Test Cases ***

   Search
      Select Frame  titlebar
      Input Text  targetTestCase  trainerin arvosteleminen
      Press Key  targetTestCase  \\13
      Page Should Contain  Search Test Cases


Haku ymmärsi vain ID-numeroita, mutta tyhjällä tulossivulla on tarkempi haku,
johon Mikko syöttää testin nimen

.. code:: robotframework

   *** Test Cases ***

   Advanced Search
      Unselect Frame
      Select Frame  mainframe
      Input Text  name  trainerin arvosteleminen
      Press Key  name  \\13
      Page Should Contain  Voiko käyttäjä kirjoittaa arvostelun trainerille


Testi löytyi ja Mikko pääsee viimein töihin!

.. code:: robotframework

   *** Test Cases ***

   Close Browser
      Close Browser


Loppu hyvin kaikki hyvin