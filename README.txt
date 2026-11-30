# Ole's Daily Quest – Prototyp 0.1

## Was enthalten ist
- Pixel-inspirierte Tagesansicht
- Montag bis Freitag; Wochenende zunächst ohne Aufgaben
- Standardaufgaben an Werktagen, Mittwoch mit zwei zusätzlichen Aufgaben
- Aufgaben abhaken und je 10 XP sammeln
- Levelanzeige (100 XP je Level)
- Tagesverlauf mit Datum und Ergebnis
- Tagespläne bearbeiten und einen Plan auf einen anderen Wochentag kopieren
- lokale Speicherung im Browser und Offline-Grundfunktion über Service Worker

## Wichtig zur ersten Version
Die Daten liegen lokal im Browser auf dem jeweiligen Gerät. Es gibt noch keine Synchronisierung mit einem Eltern-iPhone und keinen geschützten Elternbereich. Browserdaten sollten nicht gelöscht werden, da sonst lokale Daten verloren gehen können. Die Tagesvorlagen werden bei Änderungen für neue Tageslisten verwendet; bereits gespeicherte Tage behalten ihren damaligen Aufgabenstand.

## Auf Windows testen
1. ZIP entpacken.
2. Im Ordner ein Terminal öffnen.
3. Python installieren, falls noch nicht vorhanden.
4. `python -m http.server 8000` ausführen.
5. Am PC `http://localhost:8000` öffnen.

## Auf dem iPhone installieren
Für eine echte PWA-Installation muss der Ordner über eine HTTPS-Adresse veröffentlicht werden (z. B. GitHub Pages).
1. Dateien in ein GitHub-Repository hochladen und GitHub Pages aktivieren.
2. Die HTTPS-Adresse auf dem iPhone 12 in Safari öffnen.
3. Teilen → „Zum Home-Bildschirm“ → Hinzufügen.
4. Beim ersten Start online öffnen; danach kann die App die Dateien offline zwischenspeichern.

Hinweis: Die mitgelieferten PNG-Icons sind einfache Platzhalter und können später durch ein individuelles Pixel-Art-Appsymbol ersetzt werden.
