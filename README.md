# Vorratszentrale – erster Prototyp

## Enthalten
- Ein Produkt kann mehrere Bestände haben.
- Jeder Bestand hat eigene Menge, Einheit, Lagerort, MHD und Notiz/Unterort.
- Übersicht, Suche, Kategorie- und Lagerortfilter.
- Aufbrauchübersicht nach frühestem MHD.
- Einkaufsliste.
- JSON-Backup und Import.
- Lokale Speicherung im Browser (localStorage).

## Auf dem Android-Smartphone testen
1. Die Dateien auf einen HTTPS-Webhosting-Dienst hochladen (alle drei Dateien in denselben Ordner).
2. Die HTTPS-Adresse in Chrome auf Android öffnen.
3. Im Chrome-Menü „Zum Startbildschirm hinzufügen“ bzw. „App installieren“ wählen.
4. App starten und einen Testartikel anlegen.
5. Unter „Mehr“ regelmäßig „Backup exportieren“ verwenden.

## Wichtige Grenzen dieser ersten Version
- Die Daten bleiben lokal in diesem Browser auf diesem Gerät. Browserdaten löschen oder App-/Browserdaten zurücksetzen kann die Daten entfernen.
- Ein Backup wird als JSON-Datei exportiert und kann später wieder importiert werden.
- Die MHD-Übersicht wird beim Öffnen/Aufrufen der App aktualisiert.
- Die Benachrichtigungsberechtigung kann angefragt werden; eine zuverlässige tägliche Hintergrund-Erinnerung ist noch nicht implementiert.
- Produktbilder können vorerst über eine Bild-URL hinterlegt werden; integrierte Bildsuche/Kamera-Upload ist noch nicht enthalten.
- Dies ist ein erster Prototyp, noch kein veröffentlichter Play-Store-Ersatz.
