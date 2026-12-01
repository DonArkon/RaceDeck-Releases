# RaceDeck testen

Anleitung für Tester der Betas von RaceDeck.

## Installieren

1. Die Seite [Releases](https://github.com/DonArkon/RaceDeck-Releases/releases) öffnen. Oben steht die neueste Beta.
2. Unter „Assets“ die Datei `RaceDeck-Setup-<version>.exe` herunterladen. Die anderen Dateien (`latest.yml`, `.blockmap`) braucht RaceDeck selbst für die Updates, nicht der Tester.
3. Die Datei starten. Windows zeigt „Der Computer wurde durch Windows geschützt“ (SmartScreen), weil der Installer noch nicht signiert ist. Auf **„Weitere Informationen“** klicken, dann auf **„Trotzdem ausführen“**.
4. Den Schritten des Installers folgen. RaceDeck legt eine Verknüpfung auf dem Desktop und im Startmenü an.

RaceDeck läuft unter Windows 10 und 11 (64 Bit). Für macOS und Linux gibt es noch keine Betas zum Testen.

## Updates

RaceDeck sucht kurz nach dem Start und danach alle vier Stunden selbst nach einer neuen Beta und lädt sie im Hintergrund, nie während ein Versuch läuft. Liegt ein Update bereit, steht unten rechts in der Statusleiste „Update bereit“. Ein Klick darauf öffnet „Über RaceDeck“ mit zwei Möglichkeiten:

- **Jetzt neu starten und installieren:** RaceDeck schließt sich, installiert das Update und startet neu.
- **Beim nächsten Beenden:** Das Update wird installiert, wenn RaceDeck das nächste Mal geschlossen wird.

Wer nichts wählt, bekommt das Update ebenfalls beim nächsten Beenden.

In „Über RaceDeck“ (Klick auf die Version unten rechts) gibt es außerdem **„Nach Updates suchen“** und das Häkchen **„Automatisch nach Updates suchen“**. Ohne Häkchen sucht RaceDeck nur noch auf Knopfdruck.

Findet RaceDeck kein Netz oder ist GitHub nicht erreichbar, passiert nichts weiter; es versucht es später noch einmal. Die Meldungen dazu stehen in `update.log` im Datenordner von RaceDeck (`%APPDATA%\RaceDeck`).

## Fehler melden

Fehler und Wünsche bitte direkt an den Ansprechpartner, der die Beta verteilt hat, mit der Version (unten rechts in der Statusleiste) und möglichst einem Bildschirmfoto.
