### Habe die App gerade installiert, jetzt sind alle meine Daten weg

Gelegentlich melden sich Benutzer, die nach der Installation und dem (stundenlangen) Eingeben
der Daten feststellen, dass alle ihre Daten (z.B. am nächsten Tag) weg sind.

Ich konnte den Fehler zwar nicht nachvollziehen, dafür aber Mithilfe von "betroffenen"
den Vorgang analysiert und eine Lösung ausgearbeitet.

In der Version 4.44 (Code Version 77) habe ich unter "Einstellungen"...

![](Pictures/Alle_meine_Daten_weg/Alle-meine-Daten-weg-L01.png)

die Schaltfläche "App-DB auf den Internen Speicher kopieren" integriert.

![](Pictures/Alle_meine_Daten_weg/Alle-meine-Daten-weg-L02.png)

Wird die Schaltfläche betätigt, so kopiert die App die Datenbank aus dem App Verzeichnis
auf den internen Speicher, was im Erfolgsfall mit einer Meldung bestätigt wird.

![](Pictures/Alle_meine_Daten_weg/Alle-meine-Daten-weg-L03.png)

Nach dem "kalten" Neustart kann man dann die kopierte Datenbank als Vorraete_App öffnen
und prüfen, ob die Daten tatsächlich wieder da sind (Falls nicht, bitte weiter unten lesen).

![](Pictures/Alle_meine_Daten_weg/Alle-meine-Daten-weg-L04.png)

Damit die Datenbankauswahl nicht bei jedem Start angezeigt wird,
kann man dann mit eine Datei-Manager auf dem Smartphone die alte Datenbank 
"Vorraete.db3" löschen und die neu "Vorraete_App.db3" als "Vorraete.db3" umbenennen. 
**Bitte aber vorsichtig mit dem Löschen und Umbenennen umgehen**.

![](Pictures/Alle_meine_Daten_weg/Alle-meine-Daten-weg-L05.png)

### Daten in der Testdatenbank? ###

Falls die Daten nach der Datenrettung weiterhin nicht sichtbar sind,
so kann es vielleicht sein, dass die Daten in der Testdatenbank erfasst wurden.

Diese Testdatenbank kann aber nicht dauerhaft aktiviert werden.
Sie muss jedes Mal nach dem Start der App in den Einstellungen
(siehe Bild unten) aktiviert werden. 
Die Übernahme der Daten in die produktive Datenbank ist noch nicht vorgesehen,
da ich bis jetzt eine Bestätigung für so einen Fall nicht bekommen habe.
Bitte melden Sie sich dann persönlich bei mir.

![](Pictures/Alle_meine_Daten_weg/Alle-meine-Daten-weg-T01.png)
![](Pictures/Alle_meine_Daten_weg/Alle-meine-Daten-weg-T05.png)

