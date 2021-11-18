Falls die Datenbank im internen Speicher gespeichert wird,
so befindet sich die Datenbank bis zu Android 5.1 im Verzeichnis

    /storage/sdcard/Vorratsuebersicht

Für Android ab der Version 6.0 dagegen im Verzeichnis

    /storage/emulated/0/Vorratsuebersicht

Mit Android 10 hat Google verschärfte Vorschriften für den Zugriff auf
den internen Speicher für die App erlassen. Daraufhin dürfen die Apps,
die ab November 2021 in den Play Store aktualisiert werden, 
nicht mehr auf den gesamten internen Speicher zugreifen, sondern nur
in das Verzeichnis, in dem die App installiert ist.

    /storage/emulated/0/Android/data/de.stryi.Vorratsuebersicht/files

Das betrifft auch (glücklicherweise) die SD Karten.
Beispiel:

    /storage/0FE9-280F/Android/data/de.stryi.Vorratsuebersicht/files

Hier die entsprechenden Informationen dazu.

* [Neue Anforderungen an Android App Bundle und Ziel-API-Level in 2021 ](https://android-developers.googleblog.com/2020/11/new-android-app-bundle-and-target-api.html)

* [Scoped storage enforcement](https://developer.android.com/about/versions/11/privacy/storage#scoped-storage)

Damit nach dem Update der App ab November 2021 die App immer noch zugriff auf
die Datenbank hat, wird die SQLite Datenbank jetzt schon vom Verzeichnis

    /storage/emulated/0/Vorratsuebersicht

in das Anwendungsverzeichnis 

    /storage/emulated/0/Android/data/de.stryi.Vorratsuebersicht/files

verschoben.