# Kla.TV Downloader Funktionen

## Download-Regeln

Die Grundidee des Kla.TV Downloader dreht sich rund um die Download-Regeln.
Kla.TV hat viel ... sehr viele ... Inhalte erschaffen über die Jahre und macht auch fleißig weiter damit.
Da verliert man schon mal schnell den Überblick.

Der Kla.TV Downloader strukturiert die Inhalte daher nach bestimmten Kriterien und bietet die Möglichkeit Regeln zu definieren, welche festlegen, welche Inhalte heruntergeladen werden sollen.

Die Kriterien sind:
* Sprache
* Jahr
* Hashtags (z.B. `#Trump`)
* Format und Qualität (z.B. `mp4_1080p`)

Bei Sprache kann pro Regel immer nur eine ausgewählt werden.

Von allen anderen Kriterien können mehrere gewählt werden. z.B. `Jahr=(2024,2023)` oder `Format=(mp4_1080p,doc_pdf)`.

Bei Jahr und den Hashtags kann auch `<alle>` gewählt werden.

Bei Qualität/Format gibt es keine `<alle>` Option, da es wenig Sinn macht mehrere Formate vom selben Typ zu laden z.B. `mp4_1080p` und `mp4_720p` herunterzuladen. Dennoch ist es durch manuelle Auswahl mehrere Formate möglich beliebige oder auch alle Formate herunterzuladen.

## Menü: Daten → Daten aktualisieren

Dies lädt die neusten Metadaten vom ausgewählten Kla.TV-Server herunter.
Mit Metadaten ist die Liste der vorhandenen Videos und Dateien, die zum Download verfügbar sind.

**Verwendung:**

Normalerweise muss dies nicht manuell ausgeführt werden.

Das Programm sucht standardmäßig alle 24 Stunden automatisch nach neuen Metadaten.

## Menü: Daten → Torrents synchronisieren

Diese Funktion synchronisiert die ausgewählten Downloads erneut mit dem [Torrent-Client](https://github.com/Kla-TV/downloader/wiki#grundlegende-funktionsweise).
Das bedeutet, der Kla.TV Downloader sagt dem Torrent-Client, welche Inhalte er herunterladen und anbieten soll und welche nicht.

Falls bereits Kla.TV-Inhalte im Torrent-Client vorhanden sind, die nun aber nicht mehr ausgewählt sind (z.B. weil eine [Download-Regel](#Download-Regeln) gelöscht wurde), so werden diese Inhalte im Torrent-Client automatisch pausiert.

Wird wieder eine Download-Regel hinzugefügt, welche diese Inhalte erneut einschließt, so werden sie im Torrent-Client automatisch wieder aktiviert und der Download und/oder Upload (Seeding) wird fortgesetzt.

Die Synchronisierung wird automatisch durchgeführt, immer wenn eine Download-Regel geändert wurde oder wenn neue Daten vom Server kommen.

**Verwendung:**

Normalerweise muss dies nicht manuell ausgeführt werden. Die Benutzung macht Sinn, wenn man im Torrent-Client manuelle Änderungen an Kla.TV Downloads vorgenommen hat: z.B. einige/alle Downloads pausiert oder gelöscht.

