## Installasjonsguide for MinVakt

1. Last ned eller klon prosjektet
2. Åpne det prosjektet i en valgfri IDE
2. Høyreklikk pom.xml -> Add as Maven Project
3. Sett opp lokal Tomcat Server
4. Legg til **"-Djava.security.auth.login.config==*STI_TIL_PROSJEKTET*\jaas.config"** i VM options i konfigurasjonen til serveren
4. Sjekk at MinVakt-artifakten har alle library filene i seg:
  - **IntelliJ**: File -> Project structure -> Artifacts -> minvakt:war exploded -> WEB-INF -> lib -> add library files
  - Legg til alle library filene i lib mappen og apply/ok
5. Kjør serveren og logg inn:
  - Brukernavn: **admin**
  - Passord: **12345678**