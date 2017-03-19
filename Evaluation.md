# Evaluation

Nach gewissen Überlegungen haben wir uns entschieden unsere [[TimeLines|TimeLine]] nach zwei verschiedene Ansätze zu evaluieren:

1. Evaluierung des Resultats ohne Rücksicht auf das erkannte Datum /TimeAnchor/  (SubTrack B)
2. Evaluierung des Resultats mit Berücksichtigung des TimeAnchors. (Track B)

Zur Verfügung standen für jede Entität je eine GoldStandard-Datei mit handgeschriebenen Timelines, sowie die Ergebnisse anderer Teams, die die Aufgabe gelöst haben. Verglichen wurden sukzessiv jeder Eintrag zu jeder Entität  nach oben erwähnten zwei Kriterien. Zur Auswertung dienten die berechneten Precision, Recall und F-Measure, die auch in nachfolgender Tabelle auch zu sehen sind. 

\
![Results](https://github.com/radomirgeorgiev/TextAnalyticsGeorgiev/blob/master/table.png)

\
Das Program liefert Ergebnisse, die im Gesamt-Vergleich des F-Measure etwa 0,6% besser abschneiden als die Resultate des besten Ansatzes der anderen SemEval2015 Teilnehmern. Auffällig dabei ist die Tatsache, dass unser Ansatz bessere Ergebnisse zu den Dokumenten-Sammlungen 1 und 2, jedoch schlechtere solche für die dritte Sammlung produziert. Das hängt meiner Meinung nach mit der Implementierung des Datumserkennung-Moduls, die sich zwar an der GuideLine von SemEval2015 orientierte, jedoch verfeinert werden könnte. 

Zurück zum [[Anfang|Home]]