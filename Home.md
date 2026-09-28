### Funktionsweise

* [Artikel und Lagerbestand erfassen](Funktionsweise-Artikel-und-Lagerbestand-erfassen)
* [Logik der Bestellmengen](Funktionsweise-Bestellmenge)

### Vorgehensweisen

* [Daten auf ein neues Smartphone übernehmen](Daten-auf-ein-neues-Smartphone-übernehmen)
* [Mehrere Datenbanken betreiben - bis Version 6.11](Mehrere-Datenbanken-betreiben)
* [Mindestmenge und bevorzugte Menge](Mindestmenge)
* [Datenbanken](Datenbanken)

### Problembehebung

* [Nach dem Update startet die App nicht mehr](App-startet-nicht)
* [Nach der Installation sind alle meine Daten weg](Alle-meine-Daten-weg)
* [Fehler beim Zugriff auf die Datenbank](Fehler-beim-Zugriff-auf-die-Datenbank)

### Freigegebenes Verzeichnis & Datenbank verschieben

*Gilt für die Version ab 9.10 (166) und ist noch experimentell*

Standardmäßig wird die Datenbank im internen Speicher der App abgelegt.
Wird die App deinstalliert, wird diese interne Datenbank vom Android-System gelöscht.

Um Datenverlust bei einer Deinstallation zu vermeiden, kann ein „Freigegebenes Verzeichnis“
(z.B. ein eigener Ordner im internen Speicher oder auf der SD-Karte) festgelegt werden.

1. **Freigegebenes Verzeichnis festlegen:**

   * Öffnen Sie in der App die „Einstellungen“ (Zahnrad-Symbol oben rechts).
   * Tippen Sie im Bereich „Datenbanken verwalten“ auf „Freigegebenes Verzeichnis auswählen...“.
   * Wählen Sie im System-Dateiauswähler einen Ordner aus (oder erstellen Sie einen neuen) und bestätigen Sie die Freigabe des Verzeichnisses.
   * Bestätigen Sie gegebenenfalls die Berechtigung „Zugriff auf alle Dateien“, damit die App direkt auf die Datenbank zugreifen kann.

2. **Datenbank in das freigegebene Verzeichnis verschieben:**

   * Öffnen Sie erneut die „Einstellungen“ (Zahnrad-Symbol).
   * Tippen Sie im Bereich „Datenbanken verwalten“ auf „Datenbank verschieben“.
   * Wählen Sie die zu verschiebende Datenbank aus der Liste aus.
   * Wählen Sie als Ziel das „Freigegebene Verzeichnis“ aus und bestätigen Sie mit „OK“.

**WICHTIG!**

Bitte beachten sie, dass auch andere Programm auf das Verzeichnis und somit die Datenbank zugriff haben können.

Das manuelle oder maschinelle Ändern der Datenbank und ihres Inhalts (z. B. Tabellen)
kann die App zum Absturz bringen oder den Start der App verhindern.
Änderungen an der Datenbank sollten daher nur auf **EIGENE VERANTWORTUNG** vorgenommen werden.

Bitte sorgen Sie in diesem Fall selbst für ein aktuelles **Backup**.

### Aktuelle Versionen downloaden

* Neue Version für Android 9 (API 28) bis 15+ als zusätzliche App<br>
  [Version 9.13 (169)](Versions/de.stryi.Vorratsuebersicht.09.13.169.apk)<br>


### Ältere Versionen downloaden

Für ältere Smartphones, für die es kein Update mehr im 
[Google Play](https://play.google.com/store/apps/details?id=de.stryi.Vorratsuebersicht&hl=de&gl=DE)
gibt, oder falls nach dem Update Probleme mit der App aufgetreten sind.

Ältere Versionen können aber noch Fehler haben, die in der weiteren Version behoben wurden.
Hier eine Liste der [Features nach Versionsnummer](https://raw.githubusercontent.com/Stryi/Vorratsuebersicht/master/ReadMe%20-%20Release%20Notes.txt)

* Aktuelle Version für Android 4.4 (API 19) bis 14 (API 34)<br>
  [Version 8.21 (148)](Versions/de.stryi.Vorratsuebersicht.08.21.148.apk)<br>

* für ab Android 4.4<br>
  [Version 8.02](Versions/de.stryi.Vorratsuebersicht.08.02.140.apk)<br>
  [Version 8.00](Versions/de.stryi.Vorratsuebersicht.08.00.138.apk)<br>
  [Version 7.30](Versions/de.stryi.Vorratsuebersicht.07.30.135.apk)<br>
  [Version 7.15](Versions/de.stryi.Vorratsuebersicht.07.15.132.apk)<br>
  [Version 6.29](Versions/de.stryi.Vorratsuebersicht.06.29.112.abAndroid4.4.apk)<br>
  [Version 6.29](Versions/de.stryi.Vorratsuebersicht.06.29.112.abAndroid4.4.arm.apk) (arm)<br>
  [Version 6.29](Versions/de.stryi.Vorratsuebersicht.06.29.112.abAndroid4.4.x86.apk) (x86)<br>

* für ab Android 4.1<br>
  [Version 5.03](Versions/de.stryi.Vorratsuebersicht.05.03.93.apk)<br>


* für ab Android 2.3<br>
  [Version 4.75](Versions/de.stryi.Vorratsuebersicht.04.75.91.apk)<br>

  
* für ab Android 9<br>
  [Version 7.01](Versions/de.stryi.Vorratsuebersicht.07.01.121.apk)<br>
  [Version 6.29](Versions/de.stryi.Vorratsuebersicht.06.29.112.apk)<br>
  [Version 6.26](Versions/de.stryi.Vorratsuebersicht.06.26.109.apk)<br>
  [Version 6.23](Versions/de.stryi.Vorratsuebersicht.06.23.106.apk)<br>
  
* für ab Android 8<br>
  [Version 6.24](Versions/de.stryi.Vorratsuebersicht.06.24.107.apk)<br>

* für ab Android 5.1<br>
  [Version 6.22](Versions/de.stryi.Vorratsuebersicht.06.22.105.apk)<br>
  [Version 6.13](Versions/de.stryi.Vorratsuebersicht.06.13.101.apk)<br>

* für ab Android 5<br>
  [Version 6.24](Versions/de.stryi.Vorratsuebersicht.06.24.107-Test.apk)<br>

### Tipps und Tricks

**Erweitere Suchoptionen**

Es gibt vorläufig fest definierte Texte in der Artikelsuche, die die Liste entsprechend filtern.

P-  Zeigt alle Artikel ohne Preis.

K- Zeigt Artikel ohne Kalorieangaben (ab Version 4.24).

B+ Zeigt alle Artikel ohne Bestand und die noch nicht auf der Einkaufsliste stehen (ab Version 7.02).


**Mehrere EAN Codes pro Artikel**

Es gibt Artikel, für die es mehrere EAN Codes (z.B. 22120649) gibt.
Diese können dann mit einem Komma separiert im Artikelstamm gespeichert werden.
Wird eine der EAN Codes gescannt, so wird der Artikel dann gefunden.

(Verfügbar erst ab der Version 4.53)

**Mehrere Einkaufsmärkte im Artikel**

(Verfügbar erst ab der Version 7.02)

Werden im Artikel mehrere Einkaufsmärkte getrennt durch Semikolon eingegeben,
so werden diese auf dem Einkaufszettel auch in dem entsprechendem Filter
auf Einkaufsmarkt angezeigt.
