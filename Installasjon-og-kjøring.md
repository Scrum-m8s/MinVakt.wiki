## Installasjonsguide for MinVakt

1.  Klone github
2.  Åpne MinVakt i IDE og lag maven project av pom.xml-fil
3.  Lag Tomcat-server og sett "-Djava.security.auth.login.config=={Din sti til prosjekt}\jaas.config" i VM options.
4.  Bygg MinVakt-artifakt og legg det til i serveren.
5.  Pass på at alle bibliotekfilene ligger i artifakten.
6.  Kjør server og logg inn med ditt brukernavn og passord.
