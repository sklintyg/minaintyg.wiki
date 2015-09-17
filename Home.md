### Welcome till Mina intygs wiki!

Mina Intyg kan köras från Maven i en Jetty-container genom att gå till underkatalogen _/web_ och köra följande kommando:

    mvn jetty:run

Om inget annat anges så körs Mina Intyg med profilen `dev`. För att köra Mina Intyg med någon annan profil än dev så måste en override göras för spring.profiles.active på följande sätt:

    mvn jetty:run -Dspring.profiles.active=<profile>
