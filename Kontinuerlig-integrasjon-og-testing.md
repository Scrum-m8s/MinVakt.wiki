Vi brukte [Travis CI](https://travis-ci.org/Scrum-m8s/MinVakt) for kontinuerlig integrasjon og [CodeCov](https://codecov.io/gh/Scrum-m8s/MinVakt) for kodedekning.

###Travis CI
For at Travis CI skulle klare å kjøre prosjektet måtte vi sette opp en .travis.yml fil. Denne filen sier hvordan språk vi bruker og hvilken ekstra tjenester vi bruker. Som filen under viser har vi valgt java 
`language: java`
så dette sier til Travis at han skal kompilere java. Neste er 
`sudo: required`
, denne sier til Travis hvilken miljø den skal bruke. Vi skulle egentlig ha brukt 
`sudo: false`
, det har gjort slik at Travis har laget miljøet kjappere, men begge deler er gyldig.
 
#
    before_install:
     - mysql -e 'CREATE DATABASE test;'
     - mysql -u root test < sql/dummy.sql

    services:
     - mysql

Denne sier at vi vil lage en ny database med tjenesten mySQL, og deretter skal kjøre dummy.sql som inneholder selve databasen med alt av test dataen.

#
    script:
     - mvn test

Script sier at vi har et Maven prosjekt og deretter laster ned alle avhengighetene i 
[pom.xml](https://github.com/Scrum-m8s/MinVakt/blob/master/pom.xml)
filen.
#
    notification:
     email: false

Sier bare at vi ikke vil ha melding på epost hver gang den kjører, og det blir bare sendt melding når vi lager en "pull request" på GitHub.
#

    jdk:
     - oraclejdk8
Er hvilken versjon av java vi bruker
#

    after_success:
     - bash <(curl -s https://codecov.io/bash) -t 43e0f509-90c7-4c33-a573-a0c76f197b50    
After success er når travis har kjørt ferdig og hva han skal gjøre før han slutter. 
`- bash <(curl -s https://codecov.io/bash)`
er at vi sender en dekning-rapport til CodeCov, `-t 43e0f509-90c7-4c33-a573-a0c76f197b50` skal ikke være nødvendig når man bruker Travis CI er en lignende tjeneste, men for grunn måtte vi inkludere denne nøkkelen for at CodeCov skulle få dekning-rapporten vår.

#
.travis.yml

    language: java  

    sudo: required
    
    before_install:
     - mysql -e 'CREATE DATABASE test;'
     - mysql -u root test < sql/dummy.sql

    script:
     - mvn test

    notification:
     email: false

    services:
     - mysql

    jdk:
     - oraclejdk8

    after_success:
     - bash <(curl -s https://codecov.io/bash) -t 43e0f509-90c7-4c33-a573-a0c76f197b50    


### CodeCov
CodeCov får våre dekning-rapporter fra Travis CI som kjører alle testene. På slutten av prosjektet hadde vi en dekning på [62.54%](https://codecov.io/gh/Scrum-m8s/MinVakt/commit/c306d465d3e0c2f83b893f876e6ec9d3bafdc9cf)
så denne deknings grafen er veldig villedende.

[![](https://s23.postimg.org/ry9arcdej/coverage_chart.png)](https://codecov.io/gh/Scrum-m8s/MinVakt)

[![](https://s30.postimg.org/ibnj1ql29/Capture.png)](https://codecov.io/gh/Scrum-m8s/MinVakt)


### Testing
Beskriv kontinuerlig integrasjon-oppsettet prosjektet benytter.
Beskriv også generelt testene som er laget; hvilke type tester som er med, hva som er eller ikke er
testet, og testdekning.
Legg ved instruksjoner på hvordan en kjører testene. 