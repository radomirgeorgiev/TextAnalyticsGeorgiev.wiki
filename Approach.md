# Beschreibung des Programms

Dies hier ist eine simple Erklärung wie ich vorgegangen bin um die Aufgabe zu lösen. Das Programm wurde in drei Teilen geteilt, die in drei Modulen implementiert wurden.

* XML Parser - bekommt als Eingabe die `.xml` Dateien und extrahiert die reine Text-Nachricht
* Language Detector - bekommt als Eingabe geschriebener Text und erkennt die Sprache, in der der Text erfasst wurde. Funktioniert mit drei Sprachen - deutsch, englisch und französisch
* TimeLine Extractor - bekommt als Eingabe die Text-Nachricht, erkennt die Ereignisse, deren Eintritt-Zeitpunkten und Entität, und fügt sie zu einer TimeLine

## Der Ansatz

Der Ansatz des besteht aus zwei wesentlichen Teile. Das erste Teil versucht zu jedem Dokument die Entitäten zu erkennen, zu denen eine TimeLine zu erstellen ist. Danach wird jeder Dokument sukzessiv analysiert um es die vorgekommenen Events richtig zu einer Entität einordnen zu können. Im Anschluß wird analysiert zu welchem Zeitpunkt das ganze geschehen ist. Dabei benutzt das Programm die NLP-Analyse Module der DKPro - Stanford Segmenter, OpenNLpChunker, Stanford Parser, Stanford POS-Tagger und Snowball Stemmer. 
Bei der Entitätserkennung werden die Verben jenes Satzes untersucht, in dem der Ereignis vorkommt. In den meisten fällen stimmen sie mit dem annotierten Ereignis überein. Falls dies der Fall ist, werden die Subjekten und Objekten näher betrachtet, da sie potentielle Entitätskandidaten darstellen. Um es eine bessere Erkennung zu gewährleisten, sammelt das Programm alle Adjektive, die die Subjekten und Objekten begleiten, und bereits als Entität erkannt wurden, in einer Liste und vergleicht zukünftige Kandidaten mit Hilfe von cosinus-Ähnlichkeiten miteinander. Wenig geeignete Kandidaten werden verworfen und dienten ebenfalls als negativ-Vergleich. 
Das zweite Teil des Ansatzes besteht darin den richtigen Zeitpunkt des Ereignis-Eintritts zu erkennen. Dabei benutzt das Programm ein deterministisches Model, das nach festgelegter Muster jeden Satz, in dem ein Ereignis vorkommt, bearbeitet. Beispielsweise werden Wörterzusammenhänge wie "last Year" oder "on Monday" zum Datum umgewandelt. Eine wichtige Rolle dabei spielen wieder die Zeit der Verben, die auch verraten können, wann es das Ereignis passiert ist. Am Ende werden die gesammelte Erkenntnisse zu einer [[TimeLine|TimeLine]] zusammengefügt.

Zurück zum [[Anfang|Home]]