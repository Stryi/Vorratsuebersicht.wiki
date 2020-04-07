### Habe die App gerade installiert, jetzt sind alle meine Daten weg

Gelegentlich melden sich Benutzer, die nach der Installation und dem (stundenlangen) Eingeben
der Daten feststellen, dass alle ihre Daten (z.B. am nächsten Tag) weg sind.

Den Grund für den Fehler konnte ich bis jetzt nicht finden.
Dafür habe ich aber gewisse Vorkehrung getroffen,
um so einen Fall zu entdecken und die Daten wiederherzustellen.

### Bitte zuerst prüfen! ###

Vielleicht wurde beim Starten versehentlich auf "Test starten" angeklicht
und die Daten dort eingegeben.

![](Pictures/Alle-meine-Daten-weg-04.png)

Damit sind die Daten nicht weg, aber halt in der Testdatenbank erfasst.
Diese Testdatenbank kann aber nicht dauerhaft aktiviert werden.
Sie muss jedes Mal nach dem Start der App in den Einstellungen
(siehe Bild unten) aktiviert werden. 
Die Übernahme der Daten in die produktive Datenbank ist noch nicht vorgesehen.

![](Pictures/Alle-meine-Daten-weg-05.png)


### (Vermuteter) Verlauf des "Datengaus"

**Beschreibung gilt für App bis zur Version 4.32 (CodeVersion 71)**

Die App speichert ihre Daten zuerst im Anwendungsverzeichnis.
Erst wenn sie Zugriff auf die SD Karte hat (z.B. nach dem ersten Foto),
kopiert die App die Datenbank auf die SD Karte.
Vermutlich passiert dabei ein Fehler. Die Daten bleiben im Anwendungsverzeichnis,
die App öffnet aber die (leere) Datenbank auf der SD Karte.

### Sind meine Daten noch zu retten?

Nach dem Start der App in die Einstellungen wechseln ("Zahnrad" rechts oben)

![](Pictures/Alle-meine-Daten-weg-01.png)

Danach die Option "Benutze Applikationsverzeichnis statt SD-Karte" aktivieren.

![](Pictures/Alle-meine-Daten-weg-02.png)

Wenn jetzt zurück zur Hauptmaske gewechselt wird
und die Daten jetzt wieder da sind, so hat man gute Chancen.

Die App jetzt richtig beenden (d.h. mit einem Wisch) und neu starten.
Damit wird standardmäßig die Datenbank auf der SD Karte geöffnet.
Ist die Datenbank auf der SD Karte leer, so kommt die Meldung...

![](Pictures/Alle-meine-Daten-weg-03.png)

Mit "Ja" wird jetzt die Datenbank vom Applikationsverzeichnis
auf die SD Karte kopiert.

Falls die Meldung nicht kommt, so sind bereits zusätzliche Daten
auf der SD Karte erfasst. Diese müssen dann alle gelöscht werden.
Nur wenn die Datenbank auf der SD Karte keine Daten mehr enthält,
so kommt die obere Meldung zum Übernehmen der Daten.
Dazu muss die App wieder richtig beendet und wieder neu gestartet werden.
Die Meldung muss dann mit "Ja" beantwortet werden.




