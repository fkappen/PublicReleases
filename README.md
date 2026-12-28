# PublicReleases

Installationspakete und Update-Verzeichnisse für Specula, Columba, Notula und Offbeat (Windows).
Der Quelltext der Programme liegt nicht in diesem Repository.

## Programme

### Specula

Schneller Betrachter für Bilder und Dokumente: Scans, Belege, mehrseitige TIFF und PDF, dazu Word-, Excel- und
Textdateien zum Ansehen. Dokumente lassen sich stempeln, mit Notizen und Markierungen versehen, schwärzen und
seitenweise ordnen oder zusammenführen. Specula erkennt Text in Scans (OCR), füllt PDF-Formulare aus und zeigt
E-Rechnungen (ZUGFeRD, XRechnung) lesbar an. Gebaut für Arbeitsplätze und Terminalserver.

Aktuelle Fassung: [Release „specula“](https://github.com/fkappen/PublicReleases/releases/tag/specula)

### Columba

Schlanke Mail-App mit Post, Kalender und Kontakten. Regeln ordnen eingehende Post, Nachrichten lassen sich
zeitversetzt senden. Der Tresor hält auf Wunsch eine verschlüsselte Kopie aller Nachrichten auf dem Gerät vor,
durchsuchbar samt Anhängen und unabhängig vom Anbieter.

Aktuelle Fassung: [Release „columba“](https://github.com/fkappen/PublicReleases/releases/tag/columba)

### Notula

Ticketsystem für kleine App-Projekte. Ideen und Fehler werden mit Screenshots und Markierungen erfasst und gesammelt
an Claude Code übergeben, über die Zwischenablage oder einen MCP-Server. Die Tickets gleichen sich mit iPhone und iPad ab.

Aktuelle Fassung: [Release „notula“](https://github.com/fkappen/PublicReleases/releases/tag/notula)

### Offbeat

Musiksammlung verwalten, automatisch taggen, abspielen und mit iPod classic, Rockbox und MP3-Playern abgleichen,
ohne iTunes. Musik und Hörbücher dürfen auf dem PC, in OneDrive oder nur auf dem Gerät liegen.

Aktuelle Fassung: [Release „offbeat“](https://github.com/fkappen/PublicReleases/releases/tag/offbeat)

## Installieren

- **Specula, Columba:** `…-x64.msi` ausführen (Installation für alle Benutzer, braucht Administratorrechte) oder
  `…-portable-x64.zip` entpacken und die EXE starten.
- **Notula:** `Notula-Setup-….exe` ausführen.
- **Offbeat:** `Offbeat-Setup-….exe` ausführen (ohne Administratorrechte).

Die Pakete sind nicht signiert. Windows SmartScreen warnt deshalb beim ersten Start: „Weitere Informationen“ ›
„Trotzdem ausführen“.

Je Programm gibt es genau ein Release. Es enthält die aktuelle Fassung und die davor; ältere werden entfernt.

## Automatische Updates

Die installierten Programme fragen dieses Verzeichnis selbst nach neuen Fassungen. Eine Anmeldung ist nicht nötig.
Übertragen wird dabei nur die Abfrage selbst.

- Specula und Columba lesen `latest.json` aus ihrem Release (Version, Dateinamen, Größe, SHA-256), laden das Paket
  und prüfen Größe und Prüfsumme, bevor sie es installieren. Die tägliche Prüfung lässt sich unter
  Einstellungen › Updates abschalten.
- Notula liest `latest.yml` (electron-updater).
- Offbeat liest `latest.json`, prüft Größe und Prüfsumme und installiert beim Beenden. Abschalten unter
  Einstellungen › Updates.

## Für die Verteilung

Die Adressen sind fest und ändern sich mit neuen Fassungen nicht:

```
https://github.com/fkappen/PublicReleases/releases/download/specula/latest.json
https://github.com/fkappen/PublicReleases/releases/download/columba/latest.json
https://github.com/fkappen/PublicReleases/releases/download/notula/latest.yml
https://github.com/fkappen/PublicReleases/releases/download/offbeat/latest.json
```

Die Pakete liegen unter derselben Adresse mit dem Dateinamen aus `latest.json` bzw. `latest.yml`.
Stille Installation der MSI-Pakete: `msiexec /i <Paket>.msi /qn /norestart`.
