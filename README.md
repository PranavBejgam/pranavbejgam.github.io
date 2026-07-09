# MOLTEN — Portfolio of Pranav Bejgam

A single-file, zero-framework immersive portfolio. One GLSL-shaded WebGL scene
(Three.js r128 via CDN) drives a scroll-choreographed six-scene experience:
IGNITION → STOKING → SMITHING → QUENCHING → INSPECTION → WHITE HOT.

## Files
- `index.html`   — the entire site (HTML + CSS + JS + GLSL, ~40 KB)
- `og-image.png` — social share card (1200×630, referenced by OG/Twitter meta)
- `favicon.png`  — browser/app icon (256×256)
- `robots.txt`   — crawler policy + sitemap pointer
- `sitemap.xml`  — single-URL sitemap
- `README.md`    — this file

## Run locally
No build step. Either double-click `index.html`, or serve it:
    npx serve .
    # or: python3 -m http.server 8000

## Deploy — GitHub Pages (recommended, free, matches all metadata URLs)
1. Create a repo named exactly: `pranavbejgam.github.io`
2. Upload ALL files in this folder to the repo root
3. Settings → Pages → Source: Deploy from branch → main → / (root)
4. Live in ~1 minute at https://pranavbejgam.github.io

## Deploy — Netlify / Vercel (alternative)
Drag-and-drop this folder into Netlify Drop, or `vercel deploy` from the folder.
IMPORTANT: if you use a different domain, update every occurrence of
`https://pranavbejgam.github.io/` inside `index.html`, `robots.txt`, `sitemap.xml`
(canonical, og:url, og:image, twitter:image, JSON-LD, sitemap loc).

## After deploying (do once)
1. Open LinkedIn Post Inspector and paste your URL — primes the share-card cache
2. Test on your own phone (Safari + Chrome)
3. Add the URL to: resume header, LinkedIn contact info + Featured, GitHub profile,
   Naukri/Instahyre profiles, email signature

## Customize
All design tokens live in `:root` at the top of the CSS (colors, fonts).
Scene copy is plain HTML inside each `<section class="scene">`.
Camera/heat choreography is the `KF` keyframe array in the script
(one entry per scene: position, heat, colors, satellite/lattice mix, glow).
Shader: search `ShaderMaterial` — vertex noise displacement + fresnel fragment.

## Graceful degradation (built in)
- No WebGL or `prefers-reduced-motion` → static warm gradient, all content readable
- No JavaScript → `<noscript>` forces all panels visible
- Touch devices → native cursor, half particle budget
- Hidden tab → rendering pauses

© 2026 Pranav Bejgam — forged by hand.
