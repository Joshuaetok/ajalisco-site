# Ajalisco Production Industries — project notes

This repo is a static site (no build step, no package manager, no framework)
served via GitHub Pages at https://joshuaetok.github.io/ajalisco-site/.

- `index.html`, `styles.css`, `fonts.css`, `app.js` — the live site. Plain
  HTML/CSS/vanilla JS, edited directly; `app.js` is a small hash-router SPA
  (products, cart, size picker, forms all client-side).
- `assets/` — the live site's images and self-hosted fonts.
- `elementor/` — a hand-built Elementor Pro + WooCommerce template export
  (JSON templates + a product CSV) for porting this same design into a real
  WordPress/WooCommerce install. See `elementor/README.md` for import order,
  version requirements and known limitations before touching anything there.
  `elementor/home.json` in particular is generated from the live site's own
  markup/CSS (see its README section) rather than hand-authored — don't
  hand-edit it without understanding that pipeline.
- `elementor/assets/` — byte-identical copies of the images/fonts the
  Elementor export needs, bundled separately from the live site's `assets/`.
