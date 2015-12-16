.. default-role:: code

============
Urhon Testit
============

Selain: Firefox
Käyttöjärjestelmä: Ubuntu 14.04

Urho Laukkarinen
Ammatti: Opiskelija
Ikä: 21

Testataan Testlink-sivustoa admin-käyttäjällä.

Päätoimija: Urho

Rooli: admin

================
================

.. code:: robotframework

   *** Settings ***
   Library  Selenium2Library  5


   *** Test Cases ***

   Avataan selain
      Open Browser  http://localhost/testlink/login.php  Firefox
      Maximize Browser Window
      Set Selenium Speed  0

   Kirjaudutaan sisään
      Input Text  tl_login  admin
      Input Password  tl_password  admin
      Click Button  login_submit
      Location Should Be  http://localhost/testlink/index.php?caller=login

   Siirrytään käyttäjienhallintasivulle
      Select Frame  titlebar
      Click Link  lib/usermanagement/usersView.php
      Unselect Frame
      Select Frame  mainframe
      Page Should Contain  Assign Test Project roles

   Tarkistetaan löytyykö Urhon käyttäjätunnus
      Page Should Contain  uuppi

   Kirjaudutaan ulos
      Select Frame  titlebar
      Click Link  logout.php
      Location Should Be  http://localhost/testlink/login.php?note=logout

   Suljetaan selain
	Close Browser
