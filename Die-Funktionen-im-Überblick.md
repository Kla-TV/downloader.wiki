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
  * mp4 = Video
  * mp3 = Audio
  * doc = Dokumente z.B. Quellenangaben, oft auch mit einem Transskript
  * orig = Video in der Original-Qualität (bei neueren Inhalten meistens sehr groß)

Bei Sprache kann pro Regel immer nur eine ausgewählt werden.

Von allen anderen Kriterien können mehrere gewählt werden. z.B. `Jahr=(2024,2023)` oder `Format=(mp4_1080p,doc_pdf)`.

Bei Jahr und den Hashtags kann auch `<alle>` gewählt werden.

Bei Qualität/Format gibt es keine `<alle>` Option, da es wenig Sinn macht mehrere Formate vom selben Typ zu laden z.B. `mp4_1080p` und `mp4_720p` herunterzuladen. Dennoch ist es durch manuelle Auswahl mehrere Formate möglich beliebige oder auch alle Formate herunterzuladen.



### Download-Regeln erstellen

Im Hauptprogramm (dem Kla.TV Downloader) sind im oberen Bereich 4 Listen zu finden. Hier kannst du auswählen welche Inhalte und Formate dich interessieren.

Auf der rechten Seite wird angezeigt, wie viele Dateien ausgewählt sind und wie groß diese sind.

Darunter ist ein Knopf `Regel hinzufügen`, welche die getroffene Auswahl in Form einer Download-Regel speichert und daraufhin im unteren Bereich in der Liste anzeigt.



### Download-Regeln löschen

Im unteren Bereich des Hauptprogramms (dem Kla.TV Downloader) wird im unteren Bereich die Liste der Download-Regeln angezeigt.

Klicke eine Regel an und du kannst rechts daneben mit einem Klick auf `Regel entfernen` die gewählte Regel wieder löschen.



## Synchronisierung

Sieh dir zunächst [das hier](https://github.com/Kla-TV/downloader/wiki#grundlegende-funktionsweise) um die Grundlagen zu verstehen.

Die Synchronisierung ist der Vorgang, bei dem der Kla.TV Downloader dem Torrent-Client sagt, welche Inhalte heruntergeladen werden sollen und welche nicht.

Fehlende Inhalte werden hinzugefügt und überflüssige Inhalte werden automatisch pausiert.

Die Synchronisierung wird immer automatisch durchgeführt, wenn eine Download-Regel geändert wurde oder wenn neue Daten vom Server kommen.


## Menü

### Daten → Daten aktualisieren

Dies lädt die neusten Metadaten vom ausgewählten Kla.TV-Server herunter.
Mit Metadaten ist die Liste der vorhandenen Videos und Dateien, die zum Download verfügbar sind.

**Verwendung:**

Normalerweise muss dies nicht manuell ausgeführt werden.

Das Programm sucht standardmäßig alle 24 Stunden automatisch nach neuen Metadaten.



### Daten → Torrents synchronisieren

Diese Funktion synchronisiert die ausgewählten Downloads erneut mit dem [Torrent-Client](https://github.com/Kla-TV/downloader/wiki#grundlegende-funktionsweise).
Das bedeutet, der Kla.TV Downloader sagt dem Torrent-Client, welche Inhalte er herunterladen und anbieten soll und welche nicht.

Falls bereits Kla.TV-Inhalte im Torrent-Client vorhanden sind, die nun aber nicht mehr ausgewählt sind (z.B. weil eine [Download-Regel](#Download-Regeln) gelöscht wurde), so werden diese Inhalte im Torrent-Client automatisch pausiert.

Wird wieder eine Download-Regel hinzugefügt, welche diese Inhalte erneut einschließt, so werden sie im Torrent-Client automatisch wieder aktiviert und der Download und/oder Upload (Seeding) wird fortgesetzt.

**Verwendung:**

Normalerweise muss dies nicht manuell ausgeführt werden. Die Benutzung macht Sinn, wenn man im Torrent-Client manuelle Änderungen an Kla.TV Downloads vorgenommen hat: z.B. einige/alle Downloads pausiert oder gelöscht.



### Server

Kla.TV stellt mehrere sogenannte Mirror-Server zur Verfügung. Dies sind Server, welche die Inhalte zum Download anbieten.

Damit das Programm seine Arbeit tun kann, muss es sich mit einem dieser Server verbinden und von dort Daten abfragen.

Normalerweise ist es egal, welchen der Server man verwendet. Sie sollten alle die selben Daten haben und anbieten. Es sind bloß so viele, damit sie nicht überlastet werden, wenn viele Leute darauf zugreifen. So kann sich die Last verteilen.

**Verwendung:**

Manchmal kann es aber vorkommen, dass ein Server ausfällt. Das kann verschiedenste Gründe haben. z.B. Überlastung, Hacker-Angriff, technischer Fehler, Wartungsarbeiten, etc.

Wenn dies passiert, bekommt der Kla.TV Downloader seine benötigten Daten nicht und kann damit seine Arbeit nicht erledigen.

In diesem Fall kann man den Server wechseln um einen anderen zu probieren. Sofern nicht alle gleichzeitig ausfallen hat man so die Möglichkeit, dass die Anwendung weiter funktioniert.



## Knöpfe

### Dateien anzeigen

Rechts unten in der Hauptanwendung ist ein Knopf `Dateien anzeigen`. Dieser öffnet den Ordner in dem die ausgewählten Dateien herunter geladen werden. Ganz einfach.


### Torrent-Client öffnen

Rechts unten in der Hauptanwendung ist ein Knopf `Torrent-Client öffnen`. Dieser öffnet den mitgelieferten Torrent-Client.

Im Torrent-Client kann der aktuelle Download- und Seeding-Fortschritt gesehen werden.


### Das Kla.TV Logo

Ein Klick auf das `Kla.TV` Logo oben rechts öffnet die [kla.tv](https://kla.tv) Webseite.