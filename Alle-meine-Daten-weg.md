### Habe die App gerade installiert, jetzt sind alle meine Daten weg

Gelegentlich melden sich Benutzer, die nach der Installation und dem (stundenlangen) Eingeben
der Daten feststelle, dass alle ihre Daten weg sind. 

Den Grund für den Fehler konnte ich bis jetzt nicht finden und auch nicht nachvollziehen,
aber ich habe gewisse Vorkehrung gemacht, so einen Fall zu entdecken und die Daten zu wiederherstellen.

#### (Vermuteter) Verlauf des "Datengaus"

Die App speichert ihre Daten zuerst im Anwendungsverzeichnis.
Erst wenn sie Zugriff auf die SD Karte hat (z.B. nach dem ersten Foto),
kopiert die App die Datenbank auf die SD Karte.
Vermutlich passiert dabei ein Fehler. Die Daten bleiben im Anwendungsverzeichnis,
die App öffnet aber die (leere) Datenbank auf der SD Karte.

### Sind meine Daten noch zu retten?

Nach dem Start der App in die Einstellungen wechseln ("Zahnrad" rechts oben)

![](Pictures/Alle-meine-Daten-weg-01.png)

Danach muss die Option "Benutze Applikationsverzeichnis statt SD-Karte" aktiviert werden.

![](Pictures/Alle-meine-Daten-weg-02.png)

Wenn jetzt zurück zur Hauptmaske gewechselt wird, muss geprüft werden,
ob die Daten jetzt wieder da sind. Ist das der Fall, so hat man gute Chancen.

Beenden Sie die App richtig (d.h. mit einem Wisch) und starten sie die neu.
Damit wird standardmäßig die Datenbank auf der SD Karte geöffnet.
Ist die Datenbank nich leer, so kommt die Meldung...

![](Pictures/Alle-meine-Daten-weg-03.png)

Mit "Ja" wird jetzt die Datenbank vom Applikationsverzeichnis
auf die SD Karte kopiert.

Falls die Meldung nicht kommt, so sind bereits zusätzliche Daten auf der SD Karte erfasst.
Diese müssen dann alle gelöscht werden. Nur wenn die Datenbank auf der SD Karte
keine Daten mehr enthält, so kommt die obere Meldung zum Übernehmen der Date.
Beenden Sie dann wieder die App richtig und starten Sie diese erneut.
Die Meldung bestätigen Sie mit "Ja".




