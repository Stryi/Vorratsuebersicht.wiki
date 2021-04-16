Ab November 2021 wird dieser Appnicht mehr möglich sein,
auf den gesamten internen Speicher vom Smartphone zuzugreifen.


in den Google Play Store upgedatet werden,
dürfen dann nur noch auf diesen App-Speicher zugreifen (API level 30, Android 11).



Die Datenbank bis zu Android 5.1 befand sich im Verzeichnis

    /storage/sdcard/Vorratsuebersicht

Für Android ab der Version 6.0 dagegen im Verzeichnis

    /storage/emulated/0/Vorratsuebersicht

Mit Android 10 hat Google verschärfte Vorschriften für den Zugriff auf
den Internen Speicher für die App erlassen. Daraufhin dürfen die Apps
nicht mehr auf den gesamten internen Speicher zugrifen, sondern nur
in den Verzeichnis, in dem die App installiert ist.

    /storage/emulated/0/Android/data/de.stryi.Vorratsuebersicht/files

Das betrifft auch (glücklicherweise) die SD Karten.
Beispiel:

    /storage/0FE9-280F/Android/data/de.stryi.Vorratsuebersicht/files

Apps, die ab November 2021 in den Google Play Store upgedatet werden,
dürfen dann nur noch auf diesen App-Speicher zugreifen (API level 30, Android 11).

* [Neue Anforderungen an Android App Bundle und Ziel-API-Level in 2021 ](https://android-developers.googleblog.com/2020/11/new-android-app-bundle-and-target-api.html)

* [Scoped storage enforcement](https://developer.android.com/about/versions/11/privacy/storage#scoped-storage)

Damit nach dem Update der App ab November 2021 die App immer noch zugriff auf
die Datenbank hat, wird die SQLite Datenbank jetzt schon vom Verzeichnis

    /storage/emulated/0/Vorratsuebersicht

in das Anwendungsverzeichnis 

    /storage/emulated/0/Android/data/de.stryi.Vorratsuebersicht/files

verschoben.