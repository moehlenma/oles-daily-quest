OLE'S DAILY QUEST 0.2

UPDATE:
1. ZIP entpacken.
2. Alle fünf Dateien in das GitHub-Pages-Repository hochladen und alte Dateien überschreiben.
3. Warten, bis GitHub Pages veröffentlicht hat.
4. iPhone mit dem Internet verbinden, Safari-Webseite öffnen und neu laden. App vollständig schließen und erneut öffnen.
5. Falls die alte Version bleibt: Safari-Seite nochmals direkt neu laden und App erneut starten.

DATEN: Die Migration übernimmt beim ersten Start v1-Daten aus localStorage-Schlüssel oles-daily-quest-v1 nach oles-daily-quest-v2, sofern v2 noch nicht existiert. Keine Safari-Websitedaten löschen und localStorage nicht leeren. Der neue Service-Worker-Cache heißt oles-daily-quest-v02; der alte App-Cache wird beim Aktivieren entfernt. Die lokalen Fortschrittsdaten bleiben davon getrennt erhalten.

PIN: Beim ersten Öffnen des Elternbereichs PIN mit 4-12 Ziffern festlegen. PIN wird als SHA-256-Hash lokal gespeichert. Das ist ein Schutz vor versehentlichen Änderungen, keine hochsichere Zugriffssicherung gegen technisch versierte Personen mit Gerätezugriff.

FUNKTIONEN: Pflichtaufgaben und freiwillige Bonus-Quests; Bonus nach Tagesziel weiter abhaken; Tagesziel zählt nur Pflichtaufgaben; individuelle XP (1-500); 100 XP je Level; Eltern-Editor, Wochentage, Aufgaben hinzufügen/löschen/ändern und Pläne kopieren; Tageshistorie mit Aufgaben-Snapshot; Offline-PWA. Daten liegen lokal auf diesem Gerät, keine Gerätesynchronisierung.
