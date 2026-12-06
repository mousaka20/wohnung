# Wohnung – Möbelplanung

Interaktive Planungs-App für die Einrichtung (Sofa/Sessel, Esstisch, Schrank, Lampen):
Anforderungen definieren, Angebote erfassen, automatische Bewertung gegen die Anforderungen.

Daten liegen im Browser (localStorage); für gemeinsame Nutzung über mehrere Geräte/Benutzer
wird ein kostenloser JSONBin.io-Store verwendet (Sync-Dialog „⚙︎ Sync“ in der App).

## Ursprung

Übertragen von `http://steinackerstrasse.ziegi.ch/` (Stand: Dezember 2026).

## Deployment

GitHub Pages, Branch `main`, Root. Nach jedem Push ist die Seite automatisch unter
`https://mousaka20.github.io/wohnung/` erreichbar.

## Bearbeiten

`index.html` bearbeiten, committen, pushen – fertig. Einzeldatei-App ohne Build-Schritt
(kein Node/npm nötig).

## Hinweis zu den Daten

Im alten Speicher (localStorage) liegende Daten werden **nicht** automatisch übertragen.
Wer bisher ohne JSONBin-Sync gearbeitet hat, sollte vor der Umstellung einmal
„Zum Server hochladen“ (auf der alten Seite) bzw. die Daten im Sync-Dialog sichern.
