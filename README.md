# Tafel-Canvas — Offline Digitaltafel

Minimalistische, vollständig offline-fähige Browser-App als digitaler Tafelersatz im Stil eines vereinfachten OneNote-Endlos-Canvas mit Unterstützung für mehrere Notebooks.

**[Live-Version auf GitHub Pages öffnen](https://thiklpet-art.github.io/tafel-canvas/)**

## Eigenschaften

- **Eine einzige Datei (`index.html`):** Inline HTML5, CSS3 und Vanilla JavaScript ohne externe Bibliotheken, CDNs, Webfonts oder Server-Abhängigkeiten.
- **Notebooks & Seiten:**
  - Beliebig benennbare Notebook-Tabs (anlegen, umbenennen, per Drag & Drop umsortieren, mit Sicherheitsabfrage löschen).
  - Eigene Tafelseiten pro Notebook in einer vertikalen Seitenleiste (blendet sich bei 1 Seite automatisch aus und erscheint ab 2 Seiten zum schnellen Wechseln automatisch; jederzeit manuell umschaltbar).
  - Saubere Datenstruktur: `notebooks: [{ id, name, updatedAt, pages: [{ id, title, updatedAt, blocks }] }]`.
- **Endlos-Canvas & OneNote-Textblöcke:**
  - Doppelklick an beliebiger Stelle (oder `+ Textblock`) erstellt eine neue Textbox.
  - Verschieben am oberen Rahmen (`Shift` rastet am 25-px-Raster ein), Breitenanpassung am rechten Rand, Zoom von **50 % bis 200 %** mit exakter Koordinaten-Umrechnung, optionales Hintergrund-Raster und Verschieben per Hand-Werkzeug, `Leertaste + Ziehen` oder mittlerer Maustaste.
- **Beamer- & Tafel-Formatierung:**
  - Schwebende Werkzeugleiste mit großen Schriftgrößen (**18 px, 24 px, 32 px, 48 px**), **Fett (`Strg+B`)**, **Kursiv (`Strg+I`)**, **Unterstrichen (`Strg+U`)**, 4 semantischen Tafelfarben (**Schwarz/Kreideweiß, Rot, Blau, Grün**) sowie **Datum / Uhrzeit einfügen** (`Alt+Shift+D`, `Alt+Shift+T`, `Alt+Shift+F`).
  - **Kreidetafel-Modus (Dark Mode):** Hoher Kontrast auf dunkler Tafeloberfläche, kompatibel mit hellem Whiteboard-Modus und Druckansicht.
- **Offline-Speicherung, Export/Import & Ordner-Sync:**
  - Automatisches Speichern im `localStorage` inkl. Migrationslogik für ältere Einzel-Tafel-Daten.
  - JSON-Export (gesamte Sammlung oder einzelnes Notebook) und JSON-Import mit Auswahl (*Ersetzen* oder *Als neues Notebook anfügen*).
  - Optionaler direkter Ordner-Sync (z. B. eigener Unterordner im lokalen Google-Drive-Sync-Ordner über **Sync-Ordner wählen** mit gespeicherter Ordnerauswahl per File System Access API in Chromium/Edge; sauberer Fallback auf Download/Upload).
  - Saubere Druck- und PDF-Ansicht (`Strg+P` / `@media print`) ohne Werkzeugleisten.

## Lokale Offline-Nutzung

1. `index.html` herunterladen.
2. Per Doppelklick direkt im Browser öffnen – kein Login, kein Server, kein Internet nötig.

## Lizenz

[MIT](LICENSE)
