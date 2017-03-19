# Wie benutzt man es/Wie wird das Projekt gestartet

1. Prüfen ob sie letzte Version von Java installiert haben (Java 8)
2. Laden Sie das Projekt von github herunter
3. Importiren Sie es als Maven-Projekt `mvn clean-install`
4. Run `Run.java` von der Package `de.unidue.langtech.teaching.pp.project.pipeline`


## Mit Projekt Starten 

Für die Ausführung des Programms sind Testdaten erforderlich, auf dem unser Model angewandt wird. Für unsere Task arbeiten wir mit Daten, die von SemEval 2015 zur Verfügung gestellt worden sind. Das sind drei Sammlungen (je mit 30 Dokumenten) im Projekt unter `de.unidue.langtech.teaching.pp.project/data` noch zu finden sind.

Nach dem fehlerfreien Ablauf des Programms (jeweiliges Modul) sind die Overall-Ergebnisse auf dem Konsole zu sehen aber auch im `de.unidue.langtech.teaching.pp.project.pipeline/src/test/resources/storage` Folder als `.ser` Dateien gespeichert.

Zurück zum [[Anfang|Home]]