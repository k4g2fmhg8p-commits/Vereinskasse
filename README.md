# Vereinskasse Feuerwehr

Web-App für die Buchhaltung eines gemeinnützigen Feuerwehrvereins:
Belege (Foto/PDF), Bank-CSV-Import, Kassenbuch, Feste mit Ständen, USt-Voranmeldung,
Kassenbericht für die JHV, Kassenprüfung und Jahresexport (CSV + Belege-PDF).

## Wo liegen die Daten?
**Nur auf dem Gerät**, in der Datenbank des Browsers (IndexedDB).
Dieses Repository enthält ausschließlich das Programm – keine Vereinsdaten.
Gesichert wird über die Datei `Vereinskasse_Daten.zip` (iCloud Drive oder FRITZ!NAS),
siehe in der App unter *Einstellungen › Datenabgleich*.

## Nutzung auf dem iPad
1. Die Seite in **Safari** öffnen.
2. Teilen › **Zum Home-Bildschirm**.
3. Die App startet dann im Vollbild und funktioniert auch offline.

## Aufbau
- `index.html` – die komplette App (inkl. pdf-lib und JSZip, MIT-Lizenz)
- `sw.js` – Offline-Start
- `manifest.webmanifest`, `icons/` – Web-App-Einstellungen
