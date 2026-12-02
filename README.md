---DE---

# RAW entwickeln (Develop RAW)

Eine vollständige, browserbasierte und **nichtdestruktive RAW-Entwicklungs- und Bildbearbeitungs-Suite** in einer einzigen HTML-Datei (`index.html`). Keine Installation, kein Backend, kein Upload – alle Berechnungen laufen lokal und privat direkt im Browser.

---

## ✨ Hauptfunktionen

### 📷 RAW-Engine & Import
* **Unterstützte Formate:** DNG (Bayer-RAW & Linear-DNG), Nikon NEF (komprimiert & unkomprimiert), TIFF (8/16 Bit, unkomprimiert & Deflate), JPEG sowie ein eigener PNG-Decoder (1/2/4/8/16 Bit, Adam7-Interlacing, Paletten & Alpha).
* **Sensordaten-Verarbeitung:** Bilineares Demosaicing, automatische Schwarz-/Weißpegel-Erkennung, Objektivabschattungs-Korrektur (DNG `GainMap` / `OpcodeList2`), Highlight-Recovery und Kameraprofile.
* **Metadaten-Inspektor:** Zeigt alle EXIF-, GPS-, IPTC-, XMP- und Nikon-MakerNote-Tags durchsuchbar an.

### 🎨 Globale Entwicklung & Farbe
* **Basis & Tonwerte:** Belichtung (EV), Kontrast, Lichter, Schatten, **Lichter/Schatten retten**, Weiß, Schwarz, **Struktur** (kantenschonender Mikrokontrast), **Ambiente**, Klarheit, Dunst entfernen, Dynamik und Sättigung.
* **Weißabgleich:** Temperatur & Tönung inkl. **Graupunkt-Pipette**.
* **Tonwertkorrektur (Levels):** Histogramm-Spreizung (Schwarz-, Gamma-, Weißpunkt) und Tonwertumfang für RGB sowie R, G, B einzeln – inkl. **Auto-Tonwert**.
* **Gradationskurve:** Interaktive Spline-Kurve für RGB sowie Rot, Grün und Blau getrennt.
* **HSL-Panel:** Gezielte Anpassung von **Farbton, Sättigung und Luminanz** über 8 Farbbereiche.
* **Automatik:** Ein-Klick-Optimierung für Weißabgleich, Belichtung und Kontrast.

### 🔍 Optik & Geometrie
* **Chromatische Aberration:** Automatische Erkennung und manuelle Korrektur von Farbquerfehlern (Rot/Cyan, Blau/Gelb) sowie **Randfarben entfernen** (Purpur/Grün-Defringing).
* **Vignette:** Stärke, Mittelpunkt, Weichheit und Rundheit (elliptisch bis rechteckig).
* **Tiefenunschärfe (Lens Blur):** Radialer und linearer (Tilt-Shift) Unschärfeverlauf mit Fokusbereich, Übergang, Position und Drehung.
* **Transformieren & Ausrichten:** Perspektivkorrektur (Vertikal/Horizontal), Zoom, Seitenverhältnis, Verschieben X/Y, 90°-Schritte, freie Drehung sowie **Mit Linie ausrichten** (Horizont-Werkzeug).
* **Zuschnitt-Rahmen:** Interaktiver Rahmen mit Seitenverhältnissen (`Frei`, `1:1`, `4:3`, `3:2`, `16:9`), Hoch-/Querformat und Kompositionshilfen (**Drittel-/Goldener-Schnitt-Raster** & **Goldene Spirale**).

### 🖌️ Lokale Retusche, Ebenen & Text
* **Reparieren & Stempel:** Inhaltsbasierter Bereichsreparatur-Pinsel mit automatischer Quellsuche sowie Kopierstempel (Quelle per `Strg + Klick`) – auch in der Zoom-Ansicht nutzbar.
* **Abwedeln / Aufwedeln:** Lokales Aufhellen und Abdunkeln getrennt für Tiefen, Mitteltöne und Lichter.
* **Verlaufsfilter:** Bis zu 6 frei positionierbare Farbverläufe mit HSV-Farbrad, Hex-Eingabe und 5 Füllmethoden (Normal, Multiplizieren, Negativ multiplizieren, Weiches Licht, Farbe).
* **Verflüssigen (Liquify):** Gitterbasiertes Verformungswerkzeug (Verschieben, Aufblähen, Zusammenziehen, Wirbeln rechts/links, Rekonstruieren).
* **Pinsel, Ebenen & Text:** Bis zu 24 Ebenen für Pinselstriche (Rund, Quadratisch, Flach, Radierer) und frei dreh- sowie skalierbare Text-Ebenen.

### 💾 Export & Nichtdestruktiver Workflow
* **RAW (Nichtdestruktiv):** Exportiert DNG-Dateien unter Beibehaltung der unveränderten Original-Bayer-Sensordaten inklusive eingebetteter Entwicklungseinstellungen, Vorschau und Byte-für-Byte-Verifizierung.
* **8 Bit:** JPEG (100 %), PNG, PDF (JPEG 100 % & verlustfrei Flate), TIFF (Deflate & unkomprimiert), Linear-DNG sowie DNG mit eingebetteter Originaldatei.
* **16 Bit:** PNG (verlustfrei), PDF (16 Bit Flate), TIFF (Deflate & unkomprimiert), Linear-DNG sowie DNG mit eingebetteter Originaldatei.
* **Presets:** Alle Einstellungen lassen sich als `.txt`-Datei speichern und wieder laden (oder direkt aus gespeicherten DNG/TIFF-Dateien übernehmen).

---

## ⚡ Performance & Bedienung
* **Multi-Threading:** Nutzt bis zu 6 **Web Worker** für die parallele Berechnung der Vorschau in Echtzeit.
* **Adaptive Vorschau:** Skaliert die Vorschau beim Ziehen von Reglern auf langsameren Geräten dynamisch herunter und rendert beim Loslassen sofort in voller Auflösung.
* **Touch-Optimierung:** Auf Touchscreens werden Regler erst nach kurzem Halten (0,25 s) gegriffen, um versehentliches Verstellen beim Scrollen zu verhindern.
* **Zweisprachig:** Vollständige Benutzeroberfläche auf **Deutsch** und **Englisch**.

---

## ⌨️ Tastenkombinationen & Tipps

| Aktion | Kürzel / Bedienung |
| :--- | :--- |
| **Clipping-Warnung** (Lichter rot / Schatten blau) | `J` |
| **Zoom-Ansicht** umschalten / schließen | `Doppelklick` aufs Bild oder `Esc` |
| **Zoomstufe ändern** (25 % – 200 %) | `Strg + Mausrad` |
| **Bild im Zoom verschieben** (bei aktivem Pinsel) | `Umschalt + Ziehen` |
| **Stempel-Quelle festlegen** | `Strg + Klick` (macOS: `Cmd + Klick`) |
| **Letzten Pinselstrich rückgängig machen** | `Strg + Z` (macOS: `Cmd + Z`) |
| **Regler auf Standardwert zurücksetzen** | `Doppelklick` auf Regler oder Beschriftung |
| **Exakten Wert eingeben** | `Klick` auf die Zahl neben dem Regler |
| **Feineinstellung mit Trackpad** | `Zwei-Finger-Wischen` horizontal über den Regler |

---

## 🚀 Verwendung
1. Lade die Datei `index.html` herunter oder klone das Repository.
2. Öffne die `index.html` in einem modernen Browser (Chrome, Edge, Firefox, Safari) – oder hoste sie statisch über GitHub Pages.
3. Ziehe eine Bilddatei per Drag & Drop in das Fenster oder klicke auf **„Öffnen …“**.

--- EN ---

# Develop RAW (RAW entwickeln)

A complete, browser-based, **non-destructive RAW developer and photo editing suite** packed into a single HTML file (`index.html`). Zero installation, zero backend, zero uploads—all image processing runs locally and privately in your browser.

---

## ✨ Key Features

### 📷 RAW Engine & Import
* **Supported Formats:** DNG (Bayer RAW & Linear DNG), Nikon NEF (compressed & uncompressed), TIFF (8/16-bit, uncompressed & Deflate), JPEG, plus a built-in PNG decoder (1/2/4/8/16-bit, Adam7 interlacing, palettes & alpha).
* **Sensor Processing:** Bilinear demosaicing, automatic black/white level detection, lens shading correction (DNG `GainMap` / `OpcodeList2`), highlight recovery, and camera color profiles.
* **Metadata Inspector:** Searchable viewer for all EXIF, GPS, IPTC, XMP, and Nikon MakerNote tags.

### 🎨 Global Tone & Color
* **Basic & Tone:** Exposure (EV), Contrast, Highlights, Shadows, **Recover Highlights/Shadows**, Whites, Blacks, **Structure** (edge-aware micro-contrast), **Ambiance**, Clarity, Dehaze, Vibrance, and Saturation.
* **White Balance:** Temperature & Tint sliders plus an interactive **Eyedropper**.
* **Levels:** Histogram-based input spread (black point, gamma, white point) and output levels for RGB as well as individual R, G, B channels—including **Auto Levels**.
* **Tone Curve:** Interactive cubic spline curve for RGB and individual Red, Green, and Blue channels.
* **HSL Panel:** Targeted **Hue, Saturation, and Luminance** adjustments across 8 color ranges.
* **Auto Enhance:** One-click optimization for white balance, exposure, and contrast.

### 🔍 Optics & Geometry
* **Chromatic Aberration:** Automatic detection and manual correction for lateral CA (Red/Cyan, Blue/Yellow) plus **Remove Fringing** (Purple/Green defringe).
* **Vignette:** Amount, Midpoint, Feather, and Roundness (elliptical to rectangular).
* **Lens Blur:** Radial and linear (tilt-shift) depth-of-field blur with focus area, transition, position, and rotation controls.
* **Transform & Straighten:** Perspective correction (Vertical/Horizontal), Zoom, Aspect Ratio, Shift X/Y, 90° steps, free angle rotation, and a **Straighten with Line** horizon tool.
* **Crop Frame:** Interactive crop overlay with aspect ratio presets (`Free`, `1:1`, `4:3`, `3:2`, `16:9`), orientation toggle, and composition guides (**Rule-of-Thirds Grid** & **Golden Spiral**).

### 🖌️ Local Retouching, Layers & Text
* **Heal & Clone:** Content-aware spot healing brush with automatic source matching and a clone stamp tool (`Ctrl + Click` to set source)—also usable directly inside the zoom view.
* **Dodge / Burn:** Local lightening and darkening targeted separately at Shadows, Midtones, or Highlights.
* **Graduated Filters:** Up to 6 interactive linear gradients with an HSV color wheel, hex input, and 5 blend modes (Normal, Multiply, Screen, Soft Light, Color).
* **Liquify:** Mesh-based warping tool supporting Push, Bloat, Pinch, Twirl (clockwise/counter-clockwise), and Reconstruct.
* **Brush, Layers & Text:** Up to 24 layers supporting brush strokes (Round, Square, Flat, Eraser) and rotatable, scalable text layers.

### 💾 Export & Non-Destructive Workflow
* **RAW (Non-Destructive):** Saves DNG files while keeping the original Bayer sensor data untouched byte-for-byte, embedding all edit parameters and a full preview with automated verification.
* **8-Bit:** JPEG (100%), PNG, PDF (JPEG 100% & lossless Flate), TIFF (Deflate & uncompressed), Linear DNG, and DNG with embedded original file.
* **16-Bit:** PNG (lossless), PDF (16-bit Flate), TIFF (Deflate & uncompressed), Linear DNG, and DNG with embedded original file.
* **Settings Portability:** Save and load presets as `.txt` files or restore edits directly from previously exported DNG/TIFF files.

---

## ⚡ Performance & UX
* **Multi-Threading:** Utilizes up to 6 **Web Workers** for parallel, real-time preview rendering.
* **Adaptive Preview:** Dynamically downscales the preview while dragging sliders on slower devices and renders full preview resolution immediately upon release.
* **Touch-Friendly:** On touchscreens, sliders require a brief 0.25s hold before grabbing so scrolling through the sidebar never causes accidental edits.
* **Bilingual UI:** Instant switching between **English** and **German**.

---

## ⌨️ Shortcuts & Controls

| Action | Shortcut / Gesture |
| :--- | :--- |
| **Toggle Clipping Warning** (blown highlights red / crushed shadows blue) | `J` |
| **Toggle / Exit Zoom View** | `Double-click` image or `Esc` |
| **Change Zoom Level** (25% – 200%) | `Ctrl + Mouse Wheel` |
| **Pan Image While Zoomed** (with active brush) | `Shift + Drag` |
| **Set Clone Stamp Source** | `Ctrl + Click` (macOS: `Cmd + Click`) |
| **Undo Last Brush Stroke** | `Ctrl + Z` (macOS: `Cmd + Z`) |
| **Reset Slider to Default** | `Double-click` slider or label |
| **Enter Exact Numeric Value** | `Click` the number next to any slider |
| **Fine-Tune with Trackpad** | `Two-finger horizontal swipe` over a slider |

---

## 🚀 Getting Started
1. Download `index.html` or clone this repository.
2. Open `index.html` in any modern web browser (Chrome, Edge, Firefox, Safari) or deploy it statically via GitHub Pages.
3. Drag and drop a photo onto the canvas or click **“Open …”**.
