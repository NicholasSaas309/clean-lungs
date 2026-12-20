# CleanLungs® — Landing Page

Static landing page for the CleanLungs® respiratory-support botanical spray.

Single self-contained `index.html` (inline CSS/JS) with all assets under `assets/`.
Built on the same structure/layout as the "SITE BASE" template.

## Structure
```
index.html
assets/
  favicon.ico
  kits/      2.png 3.png 6.png        (product packs)
  img/       guarantee-badge.webp, gmp.png, foreign.png, gmo.png, cards.webp, cards-dark.webp
  videos/    depoimento-1.mp4 depoimento-2.mp4   (looping, muted, mute/unmute toggle)
```

## Deploy on Vercel
No build step. Import this repo in Vercel:
- **Framework Preset:** Other
- **Build Command:** *(leave empty)*
- **Output Directory:** `.` (repo root)

`index.html` is at the repo root and every asset path is relative (`assets/...`),
so there are no 404s once deployed.

## Run locally
```
python -m http.server 8080
# open http://localhost:8080
```
