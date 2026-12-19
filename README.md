# link_library
Browser Library

Einzelne HTML-Datei (`bookmarks.html`) zur Verwaltung von Links, ohne Server und ohne Abhängigkeiten.
Die Daten liegen lokal in einer eigenen `bookmarks.json` (nicht Teil des Repos) bzw. im Browser-Speicher.

Nutzung: `bookmarks.html` im Browser öffnen, über "Datendatei öffnen / anlegen" eine `bookmarks.json` verbinden, optional Edge-Favoriten importieren.

### Cloud-Ordner & Browser

`bookmarks.html` und `bookmarks.json` können in einem synchronisierten Cloud-Ordner (OneDrive, Dropbox, Google Drive …) liegen.

- **Chrome / Edge:** Änderungen werden direkt in die verbundene `bookmarks.json` geschrieben.
- **Firefox:** Firefox kann lokale Dateien nicht direkt beschreiben. Über "Datendatei laden" die `bookmarks.json` einlesen; gearbeitet wird im Browser-Speicher. Bei ungespeicherten Änderungen erscheint ein Hinweis. Mit "💾 bookmarks.json speichern" wird die Datei heruntergeladen und muss die Datei im Cloud-Ordner ersetzen (Tipp: in Firefox "Jedes Mal nachfragen, wo Dateien gespeichert werden sollen" aktivieren).
