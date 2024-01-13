Falls die Datenbank im internen Speicher gespeichert wird,
so befindet sich die Datenbank bis zu Android 5.1 im Verzeichnis

    /storage/sdcard/Vorratsuebersicht

Für Android ab der Version 6.0 dagegen im Verzeichnis

    /storage/emulated/0/Vorratsuebersicht

Mit Android 10 hat Google verschärfte Vorschriften für den Zugriff auf
den internen Speicher für die App erlassen. Daraufhin dürfen die Apps
nicht mehr auf den gesamten internen Speicher zugreifen, sondern nur
in das Verzeichnis, in dem die App installiert ist.

    /storage/emulated/0/Android/data/de.stryi.Vorratsuebersicht/files

Das betrifft auch (glücklicherweise) die SD Karten.
Beispiel:

    /storage/0FE9-280F/Android/data/de.stryi.Vorratsuebersicht/files

Somit können auch große Datenbank platzsparend auf eine SD Karte verschoben werden.
Dies muss aber bis jetzt über Windows Explorer gemacht werden.

