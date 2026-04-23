# Wesson Group — Web & Brand Package

Static HTML websites and stationery templates for the three Wesson Group companies: Lionsbridge Investments (London), Lionsbridge (Sydney, operator), and Westech International (Sydney, engineering).

## Structure

```
public/                          ← deploy this folder to any static host
├── index.html                   ← hub page, links to everything
├── lionsbridge.html             ← Lionsbridge operator site
├── investments.html             ← Lionsbridge Investments site
├── westech.html                 ← Westech International site
├── assets/                      ← images used by the sites
├── templates/                   ← 9 HTML stationery templates (A4 print-ready)
├── docx/                        ← 9 editable Word documents
└── pptx/                        ← 3 PowerPoint decks (letter/memo/report per brand)

wesson-group-site.zip            ← bundled public/ folder, ready to drag-drop deploy
netlify.toml                     ← Netlify deploy config (publish = "public")
```

## Deploy to Netlify

**Option 1 — Drag & drop (fastest, no account needed)**
1. Download `wesson-group-site.zip` from this repo
2. Unzip it
3. Drag the `public/` folder onto https://app.netlify.com/drop
4. Netlify returns a live URL instantly

**Option 2 — Connect this repo to Netlify (auto-deploy on every commit)**
1. Log into Netlify
2. Click "Add new site" → "Import an existing project" → choose GitHub → pick this repo
3. Netlify reads `netlify.toml` and publishes `public/` automatically
4. Every push to `main` re-deploys

## Local preview

```bash
cd public && python3 -m http.server 8000
# then open http://localhost:8000
```

## Editing

- **Websites** — HTML/CSS in `public/*.html`. Brand tokens at the top of each file (navy + gold, or red + cream for Westech).
- **HTML templates** — `public/templates/*.html`, print-ready A4 with `@page { size: A4; margin: 0 }`.
- **Word docs** — `public/docx/*.docx`, open in Word / Pages / Google Docs and edit normally.
- **PowerPoint decks** — `public/pptx/*.pptx`, open in PowerPoint / Keynote / Google Slides.

## Brand palettes

- **Lionsbridge Investments** (Sponsor, London) — Navy `#1F2347` + Gold `#C9A35A` · Cormorant Garamond / Inter
- **Lionsbridge** (Operator, Sydney) — Navy `#1F2347` + Gold `#C9A35A` · Cormorant Garamond / Inter
- **Westech International** (Engineering, Sydney) — Red `#B23621` + Cream `#F8EAC6` · Cinzel / Poppins
