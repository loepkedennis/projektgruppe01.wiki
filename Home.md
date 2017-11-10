Projektgruppe01 "Erste Schritte"

Ihr müsst das folgende Projekt mit git auschecken. Bitte auf dem "Develop Branch" arbeiten 
Dafür im Terminal unter Mac oder Linux folgenden Befehl eingeben "git clone https://github.com/loepkedennis/projektgruppe01.git"

Ein Eclipse mit Maven wird vorausgesetzt! 
Das könnt ihr euch unter folgender URL besorgern:
https://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/oxygen1a

Nachdem ihr Eclipse geöffnet habt sind folgende Schritte nötig:

1. File > Import > Maven > Existing Maven Projects auswählen.
2. Das Verzeuchnis angeben, wo ihr den Code bei euch auf den PC ausgecheckt habt. 
(Im Bereich "Projects" sollte folgendes zu sehen sein: /pom.xml org.projektmanagement:bautraegeranwendung:1.0 SNAPSHOT:jar Mit einem Haken!)
 
Wenn ihr alles richtig gemacht habt, hat Eclipse das Projekt für euch importiert.

Jetzt könnt ihr mit einem Rechtsklick auf das Projekt "bautraegeranwendung" "Run As" > "Maven Build" das Projekt bauen.

Mit "Run As" > "Maven Build..." könnt ihr Goals angeben:
Folgende Goals sind möglich:
jfx:run  "Startet das Programm"
package  "erstellt ein Paket mit einer exe oder app je nach System Mac oder Windows"
install  "zip die Anwendung für den Kunden"


Ich habe für euch ein Kleines Beispiel begefügt...
Ihr könnt über die Service Klassen mit der Datenbank sprechen. Im Moment verwenden wir nur eine H2 InMemory Database. Diese kann aber mit sehr sehr wenig aufwand durch eine MySql Datenbank ersetzt werden. Zwei Zeilen im Code ändern.

Wenn noch Fragen offen sind, könnt ihr mir gerne schreiben...


