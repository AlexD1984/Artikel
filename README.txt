Artikelliste Barcode – Progressive Web App (PWA)
=================================================

Enthaltene Dateien:
- index.html               Hauptanwendung (inkl. eingebetteter Artikelliste & Code-128-Generator)
- manifest.webmanifest     Web-App-Manifest (Name, Farben, Icons, Vollbildmodus)
- sw.js                    Service Worker für vollständigen Offline-Betrieb
- icons/                   App-Icons für Android, iOS und Desktop

Bereitstellung (Hosting):
Eine PWA benötigt HTTPS (oder localhost zum lokalen Testen).
Am einfachsten kannst du den gesamten entpackten Ordner z. B. hier hochladen:
1. Netlify Drop (https://app.netlify.com/drop) – Ordner einfach per Drag & Drop hineinziehen.
2. GitHub Pages – Dateien in ein Repository laden und unter Settings -> Pages aktivieren.
3. Eigener Webserver mit HTTPS – alle Dateien inkl. Ordner "icons" in ein Verzeichnis kopieren.

Installation auf dem Smartphone:
- Android (Chrome / Edge): URL öffnen und oben rechts auf „Installieren“ tippen
  (oder Browser-Menü -> „App installieren“).
- iPhone / iPad (Safari): URL in Safari öffnen -> Teilen-Symbol antippen ->
  „Zum Home-Bildschirm“ wählen.

Nach dem ersten Öffnen funktioniert die App komplett offline.
