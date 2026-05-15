# Klarvest Website

Moderne Finanzberatungs-Landingpage mit Beraterprofilen, Terminbuchung und animiertem Hero.

## Struktur

```
klarvest/
├── index.html        → Hauptseite (V3 – finales Design)
├── v2-concept.html   → Design-Konzept V2 (Editorial)
├── assets/
│   ├── florian.jpg   → Florian Füngers
│   ├── alexander.jpg → Alexander Lischer
│   └── moritz.jpg    → Moritz Koch
├── netlify.toml      → Netlify Konfiguration
└── DEPLOY.md         → Deployment-Anleitung für Claude Code
```

## Deployment

### Netlify (empfohlen)
```bash
npm install -g netlify-cli
netlify login
netlify deploy --prod
```

### Netlify Drop
Einfach den Ordner auf https://drop.netlify.com ziehen.

## Features
- 3 Beraterprofile mit Modals (Florian, Alexander, Moritz)
- Terminbuchung via Calendly
- Animierter Count-Up €4.032 p.a.
- Dynamischer Maus-Cursor-Effekt
- Karriere-Sektion
- Chatbot

## Entwickelt mit
Claude.ai (Anthropic) – claude.ai
