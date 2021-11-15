### Methode 1: Backup & Restore

Die einfachste Methode ist es, ein Backup zu erstellen, dieses dann
mit einem PC oder über Google Drive auf das neue Smartphone in das 
Verzeichnis "Download" zu übertragen, und von dort wieder zurückspielen.

Bitte beachten Sie, dass durch das "Backup zurückspielen" die aktuelle
Datenbank überschrieben wird.

Denken Sie auch daran, dass in den Einstellungen der Pfad für das Download Verzeichnis
(also für Backup und Restore) abweichend definiert werden kann. 

**Anmerkung**: 
Die Backup-Datei ist einfach eine 1:1 Kopie der Datenbank Datei (*.db3-Datei), 
nur halt umbenannt in *.VueBak. Diese kann also auch nach dem Umbenennen 
der Erweiterung von VueBak in db3 in der Methode 2 eingesetzt werden.


### Methode 2: Datenbank-Dateien verschieben

Ist die Erstellung eines Backups aus irgendeinem Grund nicht möglich
(z.B. App startet nicht mehr), so kann man die Datenbankdatei direkt 
auf das neue Smartphone kopieren (verschieben).

**Datenbank sichern**

Bis zur App Version 6.13 wird die Datenbank standardmäßig im Root-Verzeichnis 
"Vorratsueberischt" des internen Speichers (Phone) gespeichert.

&nbsp;&nbsp;&nbsp;&nbsp;<img src="Pictures/Neues_Smartphone/Neues_Smartphone_02.png" />

&nbsp;<img src="Pictures/Neues_Smartphone/Neues_Smartphone_02_Phone.png" />

Von dort kann die Datei direkt mit dem Smartphone auf die SD Karte (falls vorhanden),
auf die Festplatte des PCs (über ein USB Kabel) oder in Google Drive kopiert werden.

Ab der App Version 6.13 wird die Datenbak im gesicherten Anwendungsverzeichnis gespeichert.
Der Zugriff auf dieses Verzeichnis kann nur über ein PC erfolgen.
Schließen Sie dazu Ihr Smartphone mit einem USB Kabel an den PC,
erlauben den Zugriff auf dem Smartphone und navigieren Sie im PC in das Verzeichnis:

    Phone -> Android -> data -> de.stryi.Vorratsuebersicht -> files


&nbsp;&nbsp;&nbsp;&nbsp;<img src="Pictures/Neues_Smartphone/Neues_Smartphone_03.png" />

Sichern Sie die Dateien aus dem Verzeichnis auf den Computer.

**Datenbank zurückspielen**

Sollten Sie auf dem neuen Smartphone die App mit der Version 6.13 oder kleiner 
installiert haben, so können Sie die Datenbanken in das Verzeichnis 
"Vorratsueberischt" vom interne Speicher (Phone) speichern (überschreiben).
Nach dem Start der App (und ggf. dem Zulassen des Zugriffs auf den internen Speicher)
sollte diese Datenbanken geladen werden.

Ab der Version 6.20 können Sie die Datenbank einfach importieren.
Kopieren Sie die gesicherten Dateien auf das neue Smartphone 
z.B. in das Verzeichnis "Dokumente" oder "Downloads".
Starten Sie die App und wählen in den Einstellungen den Button "Datenbank importieren".
Sollten Sie eine Fehlermeldung "File already exists" bekommen, so müssen Sie
die zurückgesicherte Datei vor dem Import umbenennen und den Import erneut starten.
Anschließend können Sie die Datenbanken umbenennen oder die leere Datenbank löschen.

 
