.. default-role:: code

============
Urhon Testit
============

Selain: Firefox
KÃ¤yttÃ¶jÃ¤rjestelmÃ¤: Ubuntu 14.04

Urho Laukkarinen
Ammatti: Opiskelija
IkÃ¤: 21

Testataan Testlink-sivustoa admin-kÃ¤yttÃ¤jÃ¤llÃ¤.

PÃ¤Ã¤toimija: Urho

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

   Kirjaudutaan sisÃ¤Ã¤n
      Input Text  tl_login  admin
      Input Password  tl_password  admin
      Click Button  login_submit
      Location Should Be  http://localhost/testlink/index.php?caller=login

   SiirrytÃ¤Ã¤n kÃ¤yttÃ¤jienhallintasivulle
      Select Frame  titlebar
      Click Link  lib/usermanagement/usersView.php
      Unselect Frame
      Select Frame  mainframe
      Page Should Contain  Assign Test Project roles

   Tarkistetaan lÃ¶ytyykÃ¶ Urhon kÃ¤yttÃ¤jÃ¤tunnus
      Page Should Contain  uuppi

   Kirjaudutaan ulos
      Select Frame  titlebar
      Click Link  logout.php
      Location Should Be  http://localhost/testlink/login.php?note=logout

   Suljetaan selain
	Close Browser
