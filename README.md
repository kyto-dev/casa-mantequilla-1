# Casa Mantequilla

Marketing landing page for Casa Mantequilla, a butter-dense bakery in Armenia, Quindío, Colombia. Single static HTML page — no build step, no dependencies to install.

## What's inside

- `index.html` — the entire site: markup, CSS, and JS in one file (~650 lines). Spanish-language copy.
  - Custom cursor, animated page loader, scrolling marquee, and scroll-reveal animations (vanilla JS `IntersectionObserver`, no libraries).
  - Product cards (cakes, cookies, brownies, blondies) with prices and "Solicitar" buttons.
  - All ordering CTAs link out to WhatsApp (`wa.me/573164823795`) — there's no cart or checkout, orders are taken directly over chat.
  - Google Fonts (`Archivo Black`, `Space Mono`) loaded via CDN `<link>` tags — the only external dependency.
  - Several product images are hotlinked from third-party sites (`createbakemake.com`, `epicurious.com`, `iambaker.net`, `amycakesbakes.com`, `unsplash.com`) rather than hosted in-repo.

## Viewing it locally

No build, no package manager, no server required — just open the file:

```bash
open index.html
```

Or serve it if you need a real HTTP context (e.g. to test the fonts/CDN requests under `file://` restrictions):

```bash
python3 -m http.server 8000
```

then visit `http://localhost:8000`.

## Known issues

- `index.html:465` has a malformed closing tag — `Mantequilla real/h3>` is missing the `<` before `/h3>`.

## Deploy

No CI workflow, Dockerfile, or hosting config is checked into this repo — deployment is whatever static host serves `index.html` as-is (verify with whoever owns hosting for this site before assuming a target).
