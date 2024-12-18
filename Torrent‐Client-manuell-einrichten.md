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

Der qBittorrent (Torrent-Client) kann hier heruntergeladen werden:
* Windows: https://www.fosshub.com/qBittorrent-old.html?dwl=qbittorrent_4.6.7_x64_setup.exe
* Mac: https://www.fosshub.com/qBittorrent-old.html?dwl=qbittorrent-4.6.7.dmg
* Linux: https://www.fosshub.com/qBittorrent-old.html?dwl=qbittorrent-4.6.7_x86_64.AppImage

> [!WARNING]  
> Es wird die Version `4.6.7` des Programms qBittorrent empfohlen. Die Version 5.x.x ist instabil und funktioniert nicht richtig mit dem _Kla.TV Downloader_.

## Konfiguration

Mit folgenden Schritten kann der Torrent-Cient konfiguriert werden, sodass sich der Kla.TV Downloader mit dem Torrent-Client verbinden kann:

1. Starte den Torrent-Client
1. Öffne die Einstellungen (z.B. auf das `Zahnrad` klicken, oder im Menü `Werkzeug → Optionen`)
1. Klicke auf der linken Seite auf `Webinterface` und stelle dort ein:
    * IP-Adresse: `127.0.0.1`
    * Port: `4242`
    * `Authentifizierung für Clients auf dem Localhost umgehen` aktivieren (Häckchen rein setzen)
1. Klicke auf der linken Seite auf `BitTorrent` und stelle dort ein:
    * `Warteschlange für Torrents` aktivieren
    * Die nachfolgenden Werte sind Empfehlungen. Wenn du weißt was du tust, kannst du sie auch anders einstellen.
    * `Maximal aktive Downloads:` auf `5`
    * `Maximal aktive Uploads:` auf `100` Das ist die Anzahl der Dateien, die du seedest/anbietest.
    * `Maximal aktive Torrents:` auf `100`
1. Klicke auf der linken Seite auf `Verbindung` und stelle dort ein:
    * Die nachfolgenden Werte sind Empfehlungen. Wenn du weißt was du tust, kannst du sie auch anders einstellen.
    * `Maximale globale Anzahl der Verbindungen` auf `500`
    * `Maximal Anzahl der Verbindungen pro Torrent` auf `20`
    * `Maximal globale Anzahl von Upload-Slots` auf `20` Das ist die Anzahl der aktiven Uploads.
    * `Maximal Anzahl Upload-Slots pro Torrent` auf `4`
1. Dann unten auf `OK`

Damit sollte der Torrent-Client fertig eingerichtet sein.

Nun kannst du den Kla.TV Downloader starten (falls er noch nicht lief) und loslegen!

Sobald du mindestens eine Download-Regel erstellt hast, sollten im Torrent-Client Downloads erscheinen.

Falls du das schon vorher Regeln angelegt hattest, kannst du einmal im Menü `Daten` → `Torrents synchronisieren` anklicken umd die Synchronisierungsvorgang erneut zu starten.

Rechts unten im Kla.TV Downloader kannst du den Fortschritt der Synchronisierung sehen.