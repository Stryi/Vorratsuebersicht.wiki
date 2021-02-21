Befinden sich im Datenbankverzeichnis mehrere db3-Dateien,
so kommt beim Starten der App eine Auswahl der Datenbanken.

![](Pictures/Mehrere-Datenbanken-01.png)

**Anmerkung:** Wenn bei dieser Auswahl oben die "Zurück" Taste drückt,
so wird ggf. in einer älteren App eine Datei Vorraete.db3 erstellt, wenn sie noch nicht vorhanden ist.

Welche Datenbank Datei gerade aktiv ist, kann man unterhalb der Titelleiste sehen.
Wenn die Datei 'Vorraete.db3' aktiv ist, so erscheint dort kein Name (ist Default).
Alle Funktionen (Daten erfassen, Backup, Restore,...) beziehen sich dann auf diese Datenbank.

![](Pictures/Mehrere-Datenbanken-02.png)

Wo sich die Datenbank gerade befindet, kann man unter Einstellungen sehen:

![](Pictures/Mehrere-Datenbanken-03.png)

Neue Datenbank Dateien kann man anlegen, indem man eine vorhandene Datei kopiert
und sie dann umbenennt. Hier ein Beispiel:

![](Pictures/Mehrere-Datenbanken-04.png)

**Weiterer zusätzlicher Pfad für die Datenbank-Dateien**

Unter Einstellungen kann noch ein zusätzlicher Pfad definiert werden,
indem auch nach db3 Dateien gesucht wird. Dies kann z.B. benutzt werden,
um die Datenbank Dateien für die Synchronisierung bereitzustellen.
Diese Art der Synchronisation ist jedoch zurzeit als **Experimentell und
auf eigene Verantwortung** zu betrachten, denn dafür gibt es noch zu wenig Erkenntnis.

![](Pictures/Mehrere-Datenbanken-05.png)

**Anmerkung für ältere Installationen**

Befindet sich eine Datenbank Datei im Applikationsverzeichnis der App
(z.B. /data/user/0/de.Stryi.Vorratsuebersicht/files),
so ist der Zugriff auf dieses Verzeichnis fast unmöglich.
So ein Fall tritt nur dann auf, wenn die App keinen Zugriff auf den internen Speicher bekommen hat.
Das kann nur bei Installationen auftreten, die zuerst die Version bis 4.32 installiert haben.
