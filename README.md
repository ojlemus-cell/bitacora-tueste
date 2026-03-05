# Bitácora de Tueste ☕

A professional coffee roasting logbook — built as a Progressive Web App (PWA). Works offline, installable on iPhone directly from Safari. No App Store required.

---

## Features

- **Roast Timer** — start, pause, and reset with one tap
- **SCA Roast Timeline** — capture time & temperature for every key milestone:
  - Charge · Turning Point · Yellowing · Cinnamon · First Crack · End Crack / Development · Drop
- **°C / °F Toggle** — switch temperature units live; all values convert automatically
- **Weight & Yield** — track green vs. roasted weight, loss %, and SCA moisture range
- **Coffee Identification** — name, origin, region, varietal, process, roast level, Agtron score, star rating, notes
- **Optional Modules** (add only what you need):
  - **ROR — Rate of Rise** — °/min between each timeline point, color-coded against SCA ranges
  - **DTR — Development Time Ratio** — post-crack % of total roast time with SCA ideal zone (20–25%)
- **Roast History** — searchable log of all saved roasts with detail modal
- **Multilingual** — Spanish · English · Portuguese
- **Dark / Light theme** — auto-detects OS preference, manual override available
- **Drag & drop** — reorder panels, timeline milestones, and form fields
- **Fully offline** — works with no internet after first load (service worker cache)
- **localStorage** — all roast data and settings saved locally on your device

---

## Getting Started

### Install on iPhone (Recommended)

1. Open the app URL in **Safari** on your iPhone
2. Tap the **Share** button (⬆)
3. Tap **"Add to Home Screen"**
4. Tap **Add**
5. The app icon appears on your home screen — tap to launch like any native app

### Run Locally

You need a local server (PWA service workers require `http://` or `https://`, not `file://`):

```bash
# Option 1 — Python (no install needed on Mac)
cd coffee-roaster-app
python3 -m http.server 8080
# Open http://localhost:8080 in your browser

# Option 2 — Node (if installed)
npx serve .
```

---

## File Structure

```
coffee-roaster-app/
├── index.html       # The entire app (HTML + CSS + JS, single file)
├── manifest.json    # PWA manifest (name, colors, icons)
├── sw.js            # Service worker (offline caching)
└── icons/
    ├── icon-192.png # App icon 192×192
    └── icon-512.png # App icon 512×512
```

---

## SCA Reference Values Used

| Stage | Temperature |
|---|---|
| Charge | 175–205 °C · 347–401 °F |
| Turning Point | ~80 °C · 176 °F |
| Yellowing | ~150 °C · 302 °F |
| Cinnamon | ~196 °C · 385 °F |
| First Crack | 196–205 °C · 385–401 °F |
| End Crack / Dev | 205–215 °C · 401–419 °F |
| Drop | 205–225 °C · 401–437 °F |

**Weight loss (SCA):** 12–20% typical · >20% = very dark
**DTR ideal range:** 20–25%
**ROR ideal:** Drying 15–20°/min · Maillard 8–12°/min · Development <8°/min

---

## Hosting (Free)

Hosted via **GitHub Pages** — free, no credit card required.

Live URL: `https://YOUR-USERNAME.github.io/bitacora-tueste/`

To deploy:
1. Push this folder to a public GitHub repository
2. Go to **Settings → Pages → Source → main / root**
3. Save — live in ~2 minutes

---

## Data & Privacy

All roast data is stored **locally on your device** using `localStorage`.
No data is sent to any server. No accounts. No tracking.

---

## Built With

- Vanilla HTML · CSS · JavaScript (no frameworks)
- [DM Serif Display + DM Mono](https://fonts.google.com/) — Google Fonts
- SCA (Specialty Coffee Association) roasting standards

---

*Made with ☕ for specialty coffee roasters.*
