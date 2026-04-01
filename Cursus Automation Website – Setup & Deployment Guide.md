# Cursus Automation Website – Setup & Deployment Guide

## 📋 Überblick

Dies ist eine vollständige React 19 + Tailwind 4 Website für Cursus Automation – eine österreichische AI-Automation-Agentur für Handwerksbetriebe.

**Live-Demo:** https://3000-iatyacbsx80mdu7d5wj3a-27059e0e.us2.manus.computer

---

## 🎨 Design & Features

- **Hero-Section:** Dunkler dramatischer Gradient mit emotionaler Copy
- **Problem-Lösung:** Split-Screen-Vergleich
- **Funktionsweise:** 3-Schritte-Erklärung mit Diagramm
- **Features:** 6 Hauptfeatures mit Icons
- **Pricing:** Einfache €149/Monat-Struktur
- **Live-Demo:** Eingebettetes Kontaktformular von mueler-installationen.netlify.app
- **FAQ:** 8 häufig gestellte Fragen mit Akkordeon
- **Kontaktformular:** Vollständig funktionsfähig
- **Rechtliche Seiten:** Impressum, Datenschutz, AGB

---

## 📁 Dateistruktur

```
cursus-automation/
├── client/
│   ├── public/
│   │   ├── favicon.ico
│   │   └── robots.txt
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Home.tsx          ← Landing Page (Hauptseite)
│   │   │   ├── Impressum.tsx     ← Rechtliche Seite
│   │   │   ├── Datenschutz.tsx   ← DSGVO-Seite
│   │   │   ├── AGB.tsx           ← Allgemeine Geschäftsbedingungen
│   │   │   └── NotFound.tsx      ← 404-Seite
│   │   ├── components/
│   │   │   └── ui/               ← shadcn/ui Komponenten
│   │   ├── contexts/
│   │   │   └── ThemeContext.tsx  ← Theme-Management
│   │   ├── App.tsx               ← Router & Layout
│   │   ├── main.tsx              ← React Entry Point
│   │   └── index.css             ← Global Styles & Design Tokens
│   └── index.html                ← HTML Template
├── server/
│   └── index.ts                  ← Express Server (für Produktion)
├── package.json                  ← Dependencies
├── vite.config.ts                ← Vite-Konfiguration
└── tsconfig.json                 ← TypeScript-Konfiguration
```

---

## 🚀 Installation & Entwicklung

### 1. Dependencies installieren

```bash
cd cursus-automation
pnpm install
```

### 2. Dev-Server starten

```bash
pnpm dev
```

Der Server läuft dann auf `http://localhost:3000`

### 3. Für Produktion bauen

```bash
pnpm build
```

Dies erstellt:
- `dist/public/` – Statische Frontend-Dateien
- `dist/index.js` – Express-Server

### 4. In Produktion starten

```bash
pnpm start
```

---

## 🎯 Wichtige Dateien zum Anpassen

### 1. **Home.tsx** – Landing Page
- Alle Texte, Headlines, CTAs
- Bilder und Logos
- FAQ-Inhalte
- Kontaktformular

**Bilder in Home.tsx:**
```tsx
// Hero-Bild
src="https://d2xsxph8kpxj0f.cloudfront.net/310519663490280132/XaWtu4Jctk5mYwYyQpo449/hero-automation-workflow-3vqHbJg9eXxScP2TpRW6fj.webp"

// Problem-Bild
src="https://d2xsxph8kpxj0f.cloudfront.net/310519663490280132/XaWtu4Jctk5mYwYyQpo449/problem-scenario-illustration-cgNDSppfSmGpA4bfBX9GJG.webp"

// Workflow-Diagramm
src="https://d2xsxph8kpxj0f.cloudfront.net/310519663490280132/XaWtu4Jctk5mYwYyQpo449/automation-system-diagram-Pwg6mRqCzfx68BTKPeT6JM.png"

// Logo
src="https://d2xsxph8kpxj0f.cloudfront.net/310519663490280132/XaWtu4Jctk5mYwYyQpo449/cursus-logo_f65dd6b3.jpg"
```

**Bilder ersetzen:**
1. Neue Bilder hochladen (z.B. auf Cloudinary, Imgix oder S3)
2. URLs in Home.tsx aktualisieren

### 2. **index.css** – Design-System
- Farbpalette (Schwarz, Weiß, Akzentblau)
- Typografie (Syne, DM Sans)
- Spacing & Radius
- Dark/Light Theme

**Farben anpassen:**
```css
:root {
  --primary: #1E40AF;           /* Akzentblau */
  --background: #FFFFFF;         /* Weiß */
  --foreground: #0a0a0a;         /* Schwarz */
  /* ... weitere Farben ... */
}
```

### 3. **App.tsx** – Routing
- Seiten-Routen definieren
- Theme-Provider konfigurieren

### 4. **Rechtliche Seiten**
- `Impressum.tsx` – Mit echten Daten befüllen
- `Datenschutz.tsx` – DSGVO-konform
- `AGB.tsx` – Geschäftsbedingungen

---

## 🔗 Externe Links & Integrationen

### Live-Demo-Formular
Das Kontaktformular auf der Website ist von hier eingebunden:
```
https://mueler-installationen.netlify.app
```

Dieses wird als `<iframe>` eingebunden. Um es zu ändern:
1. Gehen Sie zu Home.tsx, Zeile ~600
2. Ändern Sie die `src` des `<iframe>`

### Kontaktformular-Backend
Aktuell ist das Kontaktformular nur Frontend. Um echte Anfragen zu erhalten:

**Option 1: Netlify Forms**
```tsx
<form name="contact" method="POST" netlify>
  {/* Felder */}
</form>
```

**Option 2: Formspree**
```tsx
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
  {/* Felder */}
</form>
```

**Option 3: Eigener Backend-Endpoint**
Erstellen Sie einen API-Endpoint in `server/index.ts`

---

## 🎨 Design-System

### Typografie
- **Display:** Syne Bold (Headlines)
- **Body:** DM Sans (Text)

**Google Fonts importieren** (in `client/index.html`):
```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700&family=DM+Sans:wght@400;500;600&display=swap" rel="stylesheet" />
```

### Farbpalette
- **Primär:** #1E40AF (Akzentblau)
- **Hintergrund:** #FFFFFF (Weiß)
- **Vordergrund:** #0a0a0a (Schwarz)
- **Grau:** #f3f4f6, #e5e7eb, #d1d5db

### Spacing
- Basis: 4px (Tailwind default)
- Container: max-width 1280px

---

## 📱 Responsive Design

Die Website ist vollständig responsive:
- **Mobile:** 320px+
- **Tablet:** 768px+
- **Desktop:** 1024px+

Alle Breakpoints verwenden Tailwind-Standard (`sm:`, `md:`, `lg:`, `xl:`)

---

## 🔍 SEO-Optimierung

### Meta-Tags
In `client/index.html`:
```html
<title>Cursus Automation – AI-Automation für Handwerksbetriebe</title>
<meta name="description" content="..." />
<meta name="keywords" content="..." />
```

### robots.txt
Bereits vorhanden in `client/public/robots.txt`

### Sitemap
Manuell erstellen oder mit Tool generieren:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url><loc>https://cursusautomation.at/</loc></url>
  <url><loc>https://cursusautomation.at/impressum</loc></url>
  <url><loc>https://cursusautomation.at/datenschutz</loc></url>
  <url><loc>https://cursusautomation.at/agb</loc></url>
</urlset>
```

---

## 🚀 Deployment-Optionen

### Option 1: Netlify (empfohlen für statische Seiten)
```bash
# 1. Build
pnpm build

# 2. Netlify CLI installieren
npm install -g netlify-cli

# 3. Deployen
netlify deploy --prod --dir=dist/public
```

### Option 2: Vercel
```bash
# 1. Vercel CLI installieren
npm install -g vercel

# 2. Deployen
vercel --prod
```

### Option 3: Eigener Server (Node.js)
```bash
# 1. Build
pnpm build

# 2. Auf Server hochladen
scp -r dist/* user@server:/var/www/cursus-automation/

# 3. PM2 oder ähnliches verwenden
pm2 start dist/index.js --name cursus-automation
```

---

## 🔐 Umgebungsvariablen

Aktuell keine erforderlich. Falls Sie später APIs integrieren:

```bash
# .env
VITE_API_URL=https://api.example.com
VITE_ANALYTICS_ID=...
```

---

## 📞 Support & Kontakt

**Email:** info@cursusautomation.at
**Website:** cursusautomation.at

---

## 📄 Lizenz

MIT

---

## 🎯 Nächste Schritte

1. ✅ Domain `cursusautomation.at` mit Hosting verbinden
2. ✅ Kontaktformular-Backend einrichten (Netlify Forms / Formspree)
3. ✅ Google Analytics einbinden
4. ✅ Echte Testimonials hinzufügen
5. ✅ Video-Demo erstellen
6. ✅ SSL-Zertifikat aktivieren

---

**Erstellt:** April 2026
**Version:** 1.0.0
