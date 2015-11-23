.. default-role:: code

============
Artun testit
============

Selain: Firefox
Käyttöjärjestelmä: GNU/Linux Ubuntu

Arttu Heinonen
Ammatti: Opiskelija
Ikä: 24

Tavoitteena on testata Testlinkin kirjautumissivua. Kirjautuvana käyttäjänä käytetään admin käyttäjää.

Päätoimittaja: Arttu Heinonen

Rooli: admin

.. code:: robotframework

   *** Settings ***
   Library       Selenium2Library  5

   *** Variables ***
   ${MESSAGE}    Hello, world!
   ${TESTLINK_LOGIN}   http://localhost/testlink/login.php
   ${USERNAME_FIELD}   tl_login
   ${PASSWORD_FIELD}   tl_password
   ${VALID_USERNAME}   admin
   ${VALID_PASSWORD}   admin
   ${INVALID_PASSWORD}   taikamiekka
   ${FATAL_PASSWORD}   ;<script>alert("VAARA");</script>

   *** Keywords ***
   Open Testlink login page
       Open Browser   ${TESTLINK_LOGIN}   Firefox
       Maximize Browser Window
       Set Selenium Speed   0
   
   Fill username
       Input Text    ${USERNAME_FIELD}   ${VALID_USERNAME} 

   *** Test Cases ***
   Admin tries to login to Testlink with valid login parameters
       Open Testlink login page
       Fill username
       Input Password   ${PASSWORD_FIELD}   ${VALID_PASSWORD}
       Click Button     login_submit
       Location Should Be  http://localhost/testlink/index.php?caller=login
       [Teardown]   Close Browser

   Admin tries to login to Testlink with invalid login parameters
       Open Testlink login page
       Fill username
       Input Password   ${PASSWORD_FIELD}  ${INVALID_PASSWORD}
       Click Button     login_submit
       Location Should Be    ${TESTLINK_LOGIN}
       [Teardown]   Close Browser

   Admin tries to inject javascript alert function to login page as password parameter
       Open Testlink login page
       Fill username
       Input Password   ${PASSWORD_FIELD}   ${FATAL_PASSWORD}
       Click Button     login_submit
       Location Should Be  ${TESTLINK_LOGIN}
       [Teardown]   Close Browser 



.. code:: robotframework

   | *** Keyword ***  |                        |         |
   | My Keyword       | [Arguments]            | ${path} |
   |                  | Directory Should Exist | ${path} |