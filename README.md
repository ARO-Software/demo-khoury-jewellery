# مجوهرات توفيق وغسان خوري — Tawfic & Ghassan Khoury Jewelry

**Business:** مجوهرات توفيق وغسان خوري (Tawfic & Ghassan Khoury Jewelry)
**Category:** jewelry store
**pitch_type:** site
**Build date:** 2026-06-28
**Demo URL:** https://aro-software.github.io/demo-khoury-jewellery/

---

A single-page, static, Arabic-first (full RTL) demo website for a long-established
Levantine family jeweller in Amman, Jordan. Built as a paid-agency pitch by ARO Solutions.

## Highlights
- **Arabic-first, full RTL** with fluent MSA copy and self-hosted Arabic webfonts
  (Amiri for display, IBM Plex Sans Arabic for body — no external font requests).
- **Art direction:** "jewel box" heritage — deep emerald + midnight with antique gold,
  elegant serif, subtle ornament. Classical, dignified, distinct.
- **Typographic logotype** generated from «خوري / Khoury» (no stretched images).
- **Mobile-first** (designed at 375px), ≥44px tap targets, fluid `clamp()` type, no
  horizontal scroll.
- **Motion:** hero entrance, IntersectionObserver scroll reveals, sticky condensing
  header, gallery zoom — transform/opacity only, 60fps, `prefers-reduced-motion` safe.
- **Real photos** of the actual store (storefront, window displays, interior, fine
  pieces), optimized and self-hosted (no hotlinking).
- **Sections:** hero · نبذة · المجموعات · المعرض · ساعات العمل والموقع (live Google Map
  iframe + directions link) · تواصل معنا.
- **Contact:** prominent WhatsApp CTA (`wa.me`) and a prominent `tel:` button (landline).
- **Credibility:** 4.2★ / 95 reviews, "صُمّم بواسطة ARO Solutions", Khalili Jewellery
  portfolio reference.
- No trackers, no backend, no build step.

## Structure
```
index.html          # single page, inline CSS + JS
assets/
  fonts/            # self-hosted woff2 (Amiri + IBM Plex Sans Arabic, ar + latin subsets)
  web/              # optimized JPEGs used by the site (p1..p5)
  photo-1..5.jpg    # original source photos (real store)
README.md
build_spec.json
```

## Deploy (handled outside this build step)
Repo `demo-khoury-jewellery` under the **ARO-Software** GitHub org, static files at root,
GitHub Pages on `main` (root).

---

Demo by ARO Solutions · https://www.aro.solutions
