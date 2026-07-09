# MOLTEN — Portfolio of Pranav Bejgam

A single-file, zero-framework immersive portfolio. One GLSL-shaded WebGL scene
(Three.js r128 via CDN) drives a scroll-choreographed six-scene experience:
IGNITION → STOKING → SMITHING → QUENCHING → INSPECTION → WHITE HOT.

## Live
https://www.pranavbejgam.com

## Files
- `index.html`   — the entire site (HTML + CSS + JS + GLSL, ~41 KB)
- `og-image.png` — social share card (1200×630)
- `favicon.png`  — browser/app icon (256×256)
- `CNAME`        — custom domain for GitHub Pages
- `robots.txt`   — crawler policy + sitemap pointer
- `sitemap.xml`  — single-URL sitemap
- `README.md`    — this file

## Run locally
No build step. Serve with: `npx serve .` or `python3 -m http.server 8000`

## Deploy — GitHub Pages
1. Push ALL files to `pranavbejgam.github.io` repo
2. Settings → Pages → Custom domain: www.pranavbejgam.com
3. Ensure your DNS has: CNAME record `www` → `pranavbejgam.github.io`
4. Check "Enforce HTTPS" in Pages settings

## Graceful degradation
- No WebGL / prefers-reduced-motion → static gradient, all content readable
- No JavaScript → noscript override forces all panels visible
- Touch devices → native cursor, half particle budget
- Panels have a 4-second fallback timer (show even if IntersectionObserver fails)

© 2026 Pranav Bejgam
