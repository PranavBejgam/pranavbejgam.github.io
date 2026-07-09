# MOLTEN — Portfolio of Pranav Bejgam

A single-file, zero-framework immersive portfolio. One GLSL-shaded WebGL scene
(Three.js r128 via CDN) drives a scroll-choreographed six-scene experience:
IGNITION → STOKING → SMITHING → QUENCHING → INSPECTION → WHITE HOT.

## Live
https://pranavbejgam.github.io

## Files
- `index.html`   — the entire site (HTML + CSS + JS + GLSL, ~41 KB)
- `og-image.png` — social share card (1200×630, referenced by OG/Twitter meta)
- `favicon.png`  — browser/app icon (256×256)
- `robots.txt`   — crawler policy + sitemap pointer
- `sitemap.xml`  — single-URL sitemap
- `README.md`    — this file

No `CNAME` file — this project uses the free GitHub Pages URL, not a custom domain.

## Run locally
No build step required. Either double-click `index.html`, or serve it:
```
npx serve .
# or
python3 -m http.server 8000
```

## Deploy — GitHub Pages (current setup)
1. Repo: `pranavbejgam.github.io` (must match your GitHub username exactly)
2. Upload ALL files in this folder to the repo root (overwrite existing)
3. Settings → Pages → Source: Deploy from branch → main → / (root)
4. Custom domain field should be **empty** — leave it blank
5. Live in ~1 minute at https://pranavbejgam.github.io

## If you want a custom domain later
1. Buy a domain from a registrar (Namecheap, Cloudflare, GoDaddy, etc.)
2. At the registrar's DNS settings, add:
   - 4x A records, Host `@`, pointing to:
     185.199.108.153 / 185.199.109.153 / 185.199.110.153 / 185.199.111.153
   - 1x CNAME record, Host `www`, value `pranavbejgam.github.io`
3. In GitHub → Settings → Pages → Custom domain, enter your domain
   (this recreates the CNAME file automatically)
4. Wait for DNS propagation (check at whatsmydns.net), then enable "Enforce HTTPS"
5. Update every `https://pranavbejgam.github.io` reference inside `index.html`,
   `robots.txt`, and `sitemap.xml` to your new domain (canonical, og:url,
   og:image, twitter:image, JSON-LD, sitemap loc)

## After deploying (do once)
1. Open LinkedIn's Post Inspector and paste your live URL — primes the share-card cache
2. Test on your own phone (Safari + Chrome)
3. Add the URL to: resume header, LinkedIn contact info + Featured section,
   GitHub profile README, Naukri/Instahyre profiles, email signature

## Customize
All design tokens live in `:root` at the top of the `<style>` block (colors, fonts).
Scene copy is plain HTML inside each `<section class="scene">`.
Camera/heat choreography is the `KF` keyframe array in the script — one entry
per scene: position, heat, colors, satellite/lattice mix, glow intensity.
The shader itself: search for `ShaderMaterial` — vertex noise displacement
(simplex noise) + fresnel-rim fragment shader.

## Graceful degradation (built in)
- No WebGL or `prefers-reduced-motion` → static warm gradient background,
  all content fully readable, no canvas initialized
- No JavaScript → `<noscript>` override forces all content panels visible
- Touch devices → native system cursor, half particle budget for performance
- Hidden browser tab → WebGL rendering pauses automatically
- IntersectionObserver failure → 4-second fallback timer force-reveals all panels
- Each major script block (hero animation, WebGL/cursor, reveals/HUD, command
  palette) runs in its own try/catch, so one failure can't break the others

## Known fixes already applied
- Canvas has `pointer-events:none` so it never blocks clicks on buttons/links
- "Contact me" smooth-scrolls to the final section (not a raw mailto jump)
- Reveal animations use only opacity/transform (no clip-path) for reliable
  cross-browser IntersectionObserver behavior

© 2026 Pranav Bejgam
