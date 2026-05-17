# Science Lab PWA — Deployment Guide

## What's included
- `index.html`     → Full app (all screens, AI Tutor, simulator)
- `manifest.json`  → Makes it installable like a real app
- `sw.js`          → Service worker (offline support, fast loading)
- `icons/`         → App icons for home screen

---

## How to publish (free options)

### Option 1 — Netlify (Easiest, recommended)
1. Go to https://netlify.com and sign up free
2. Drag and drop the entire `sciencelab-pwa` folder onto the Netlify dashboard
3. Your app goes live instantly at a URL like: `https://science-lab-abc123.netlify.app`
4. Done! Share the link — users can install it from their phone browser

### Option 2 — GitHub Pages (Free forever)
1. Create a free account at https://github.com
2. Create a new repository called `science-lab`
3. Upload all files from this folder
4. Go to Settings → Pages → select "main" branch → Save
5. Live at: `https://yourusername.github.io/science-lab`

### Option 3 — Vercel (Fast & free)
1. Go to https://vercel.com and sign up
2. Click "Add New Project" → drag and drop the folder
3. Live in seconds at: `https://science-lab.vercel.app`

---

## How users install it (Add to Home Screen)

### Android (Chrome)
1. Open the app URL in Chrome
2. Tap the 3-dot menu → "Add to Home Screen"
3. Tap "Install" on the banner that appears
4. App appears on home screen like a native app ✅

### iPhone (Safari)
1. Open the app URL in Safari
2. Tap the Share button (box with arrow)
3. Scroll down → "Add to Home Screen"
4. Tap "Add" ✅

---

## Customization tips
- Change app name: edit `"name"` in `manifest.json`
- Change color: edit `--teal: #1D9E75` in `index.html` CSS
- Add more experiments: add objects to the `EXP` array in `index.html`
- Replace icons: put your own 192×192 and 512×512 PNG files in `icons/`

---

## Monetization ideas
- Add Google AdSense (free account at google.com/adsense) — earn from ads
- Add a "Pro" upgrade popup (remove ads, unlock more experiments)
- Sell to schools — charge a flat monthly fee per school
- License the app to tutoring centers

Built with HTML, CSS, JavaScript + Claude AI API.
