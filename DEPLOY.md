# Claude Code – Deployment Handover: Klarvest Website

## Deine Aufgabe
Bereite die Klarvest-Website für das Deployment auf Netlify vor und deploye sie. Die Website existiert als fertige HTML-Datei, muss aber vor dem Deployment optimiert werden (Bilder auslagern, Struktur aufteilen).

---

## Projektstruktur die du erstellen sollst

```
klarvest/
├── index.html          (Hauptseite = V3, Fotos als <img src="assets/...">)
├── assets/
│   ├── florian.jpg     (Foto Florian Füngers)
│   ├── alexander.jpg   (Foto Alexander Lischer)
│   └── moritz.jpg      (Foto Moritz Koch)
├── berater/
│   └── florian.html    (Einzelprofil-Seite)
└── netlify.toml        (Deploy-Konfiguration)
```

---

## Schritt-für-Schritt Anleitung

### Schritt 1 – Fotos extrahieren
Die HTML-Dateien enthalten Fotos als Base64-Strings (`data:image/jpeg;base64,...`).
Extrahiere jeden Base64-String und speichere ihn als echte Bilddatei:

```python
import base64, re

with open('klarvest-v3.html') as f:
    html = f.read()

# Finde alle base64-Bilder
matches = re.findall(r'src="data:image/(jpeg|png);base64,([^"]+)"', html)
for i, (ext, b64) in enumerate(matches):
    with open(f'assets/photo_{i}.{ext}', 'wb') as f:
        f.write(base64.b64decode(b64))
    print(f"Saved photo_{i}.{ext}")
```

Benenne die Fotos dann manuell um (florian.jpg, alexander.jpg, moritz.jpg) anhand der Reihenfolge im HTML.

### Schritt 2 – Base64 durch img-Pfade ersetzen
Ersetze alle `data:image/...;base64,...` Strings im HTML durch relative Pfade:

```python
# Erster Base64-Block = Florian
html = re.sub(r'data:image/jpeg;base64,[A-Za-z0-9+/=]+', 
              lambda m, i=iter(['assets/florian.jpg','assets/alexander.jpg','assets/moritz.jpg']): next(i), 
              html, count=10)
```

### Schritt 3 – netlify.toml erstellen

```toml
[build]
  publish = "."

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-Content-Type-Options = "nosniff"
    Cache-Control = "public, max-age=3600"

[[headers]]
  for = "/assets/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"
```

### Schritt 4 – Deployen mit Netlify CLI

```bash
# Netlify CLI installieren
npm install -g netlify-cli

# Login (öffnet Browser)
netlify login

# Ins Projektverzeichnis wechseln
cd klarvest

# Initialisieren und deployen
netlify init
netlify deploy --prod
```

---

## Wichtige Hinweise

- **Keine Änderungen am Design** — nur technische Optimierung (Bilder auslagern)
- **V3 ist die finale Version** (klarvest-v3.html = index.html)
- V1 und V2 sind nur Referenz-Versionen, nicht deployen
- Die Base64-Fotos kommen in dieser Reihenfolge im HTML vor:
  1. Florian Füngers (rechts.jpg / Foto_für_Beraterseite.jpg)
  2. Alexander Lischer (WhatsApp_Image...)  
  3. Moritz Koch (grafik.png)
- Jedes Foto kommt **zweimal** vor (Teamkarte + Modal) — beide ersetzen

---

## Ziel-URL
Nach dem Deploy sollte die Seite erreichbar sein unter:
`https://klarvest.netlify.app` oder einer eigenen Domain

---

## Falls du Fragen zum Design hast
Die Seite wurde in Claude.ai (claude.ai) entwickelt. 
Alle Funktionen sind in einer einzigen HTML-Datei:
- Navigation mit Smooth Scroll
- 3 Berater-Profile als Modals (Florian, Alexander, Moritz)
- Terminbuchung via Calendly-Links
- Animierter Count-Up €4.032 p.a.
- Chatbot (unten rechts)
- Dynamische Stat-Animation im Hero
