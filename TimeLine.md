## TimeLine
TimeLines entstehen nach einer detaillierten Analyse eines Dokuments und bestehen aus dem Tupel:
* Dokument ID - ID des Dokumentes, in dem das Ereignis vorgekommen ist;
* Satz Nummer - Nummer des Satzes, in dem das Ereignis vorkommt;
* Datum - der Zeitpunkt, zu dem ein Ereignis eintritt;
* Entität - Entität zu der die TimeLine zugeordnet wird.\
\
Der Zweck eine TimeLine für eine Dokumenten Sammlung zu erstellen besteht darin, alle wichtige Ereignisse zu einer bestimmten Entität chronologisch einzuordnen. So kann der Nutzer sich einen Überblick über ein bestimmtes Thema (oder auch Entität) zu verschaffen. Die Struktur der TimeLine besteht aus dem oben beschriebenen Tupel und sollte nachfolgendem Muster gestaltet werden:\
\
Boeing 777\
1	2005-10-02	4567-2-unveiled\
\
wobei „2005-10-02“ der Zeitpunkt, zu dem das Ereignis „unveiled“ eingetreten ist. Das Ganze stammt aus Dokument Nummer 4567, Satz Nummer 2 und wird zur Entität „Boeing 777“ angeordnet. Ein Beispiel-Satz könnte folgendermaßen aussehen:\
\
„Boeing unveiled long-range 777 on Monday.“\
\
Die Aufgabe des vorgestellten Modells ist zu erkennen, dass es in diesem Beispiel um das Flugzeug „Boeing 777“ geht, und wann das geschehen ist. Als Ausgangspunkt der Datums-Erkennung dient beispielweise das Erfassungsdatum des Dokuments.

  
Zurück zum [[Anfang|Home]]
