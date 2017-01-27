`<language: java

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
  - bash <(curl -s https://codecov.io/bash) -t 43e0f509-90c7-4c33-a573-a0c76f197b50>`


![](https://s30.postimg.org/ibnj1ql29/Capture.png)









Beskriv kontinuerlig integrasjon-oppsettet prosjektet benytter.
Beskriv også generelt testene som er laget; hvilke type tester som er med, hva som er eller ikke er
testet, og testdekning.
Legg ved instruksjoner på hvordan en kjører testene. 