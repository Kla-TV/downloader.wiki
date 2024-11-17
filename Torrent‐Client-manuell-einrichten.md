# Torrent-Client manuell einrichten

## Wer braucht diese Anleitung?

* Mac
* Linux
* Ältere Windows-Versionen z.B. 7

Bei diesen funktioniert der automatische MSI-Installer oder der mitgelieferte Torrent-Client nicht.
Er kann aber in den meisten Fällen manuell installiert und konfiguriert werden, sodass es trotzdem funktioniert.

## Wer braucht diese Anleitung nicht?

Bei neueren Windows-Versionen kann die App mit dem MSI Installer installiert werden.
Da ist alles dabei und man braucht sich um nichts manuell zu kümmern.

## Installation

Der Torrent-Client kann hier heruntergeladen werden: https://www.qbittorrent.org/download

Es wird empfohlen, die neuste für dein System unterstützte Version zu verwenden.

## Konfiguration

Mit folgenden Schritten kann der Torrent-Cient konfiguriert werden, sodass sich der Kla.TV Downloader sich mit dem Torrent-Client verbinden kann:

1. Starte den Torrent-Client
1. Öffne die Einstellungen (z.B. auf das `Zahnrad` klicken, oder im Menü `Werkzeug → Optionen`)
1. Klicke auf der linken Seite auf `Webinterface`
1. Dort stelle ein:
    * IP-Adresse: `*`
    * Port: `4242`
    * `Authentifizierung für Clients auf dem Localhost umgehen` aktivieren (Häckchen rein setzen)
1. Klicke auf der linken Seite auf `BitTorrent`
1. Dort stelle ein:
    * `Warteschlange für Torrents` aktivieren
    * Die nachfolgenden Werte sind Empfehlungen. Wenn du weißt was du tust, kannst du sie auch anders einstellen.
    * `Maximal aktive Downloads:` auf `5`
    * `Maximal aktive Uploads:` auf `10000` Das ist die Anzahl der Dateien, die du seedest/anbietest.
    * `Maximal aktive Torrents:` auf `10000`
1. Klicke auf der linken Seite auf `Verbindung`
1. Dort stelle ein:
    * Die nachfolgenden Werte sind Empfehlungen. Wenn du weißt was du tust, kannst du sie auch anders einstellen.
    * `Maximale globale Anzahl der Verbindungen` auf `500`
    * `Maximal Anzahl der Verbindungen pro Torrent:` auf `20`
    * `Maximal globale Anzahl von Upload-Slots:` auf `20` Das ist die Anzahl der aktiven Uploads.
    * `Maximal Anzahl Upload-Slots pro Torrent:` auf `4`
1. Dann unten auf `OK`

Damit sollte der Torrent-Client fertig eingerichtet sein.

Nun kannst du den Kla.TV Downloader starten (falls er noch nicht lief) und loslegen!

Sobald du mindestens eine Download-Regel erstellt hast, sollten im Torrent-Client Downloads erscheinen.

Falls du das schon vorher gemacht hattest, kannst du einmal im Menü `Daten` → `Torrents synchronisieren` anklicken. Dies startet den Synchronisierungsvorgang erneut.

Rechts unten im Kla.TV Downloader kannst du den Fortschritt der Synchronisierung sehen.