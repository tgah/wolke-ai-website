# Wolke AI website

Static HTML/CSS/JS website for Wolke AI, designed for Cloudflare Pages.

## Current state (V5, 26 Nov 2026)

One Wolke principle shown on several entry cases, none of them the mandatory start:
Wolke erkennt, was im Tagesgeschäft relevant wird, bereitet den nächsten Schritt vor
und hält nach, was daraus geworden ist.

- Homepage order: hero (three example situations) → principle and value → Vertrieb →
  Ware & MHD (follow-through timeline) → Innendienst (order intake, phone as prototype)
  → Lieferung & Retouren → Geschäftsführung (Erkennen → Entscheiden → Nachhalten) →
  Anbindung → Über uns → Kontakt → FAQ
- German only, formal Sie form; all example numbers are labelled as example data
- No customer or integration claims; ERP names appear only on `/ki-grosshandel/`
- All animation is CSS; the only JavaScript is the menu and the reveal observer
- Founder photo: drop a square JPG at `assets/team/tanay-gaherwar-singh.jpg`;
  until then the initials show
- Old generations (`/en/`, `product.html`, `pricing.html`) were removed and are
  redirected by `_redirects`

## Pages

```text
/
  index.html              Homepage
  liefermanagement.html   Delivery, routes, returns
  ki-grosshandel/         SEO/AEO guide
  legal.html              Impressum, Datenschutz, Nutzungsbedingungen
  404.html                404 (absolute links, served for any path)
  _redirects              Cloudflare Pages redirects for removed pages
  robots.txt, sitemap.xml, site.webmanifest
```

## Running locally

```bash
npm run start
```

Then open `http://localhost:8080`.

No build step is required for this static iteration.

## Cloudflare Pages

Recommended settings:

```text
Build command: npm run build
Build output directory: /
```

The build command is a no-op that confirms the static site is ready.
