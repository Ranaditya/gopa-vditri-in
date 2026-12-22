# gopa.vditri.in — Entity Home for Gopa Trivedi (Kolkata)

Static Entity Home hosted on GitHub Pages for **Gopa Trivedi (গোপা ত্রিবেদী)** — Founder of **Vditri Boutique** and Creator & Host of **Adhyatmik Kotha**.

## DNS Setup (Hostinger)

Add a single `CNAME` record on `vditri.in`:

- **Type:** `CNAME`
- **Name:** `gopa`
- **Target:** `ranaditya.github.io`
- **TTL:** `300` (or default)

Once DNS propagates, GitHub Pages provisions Let's Encrypt HTTPS automatically for `https://gopa.vditri.in`.

## Updating `sameAs` (e.g., LinkedIn)

When the public LinkedIn profile is created, add its URL to:
1. The `sameAs` array in `index.html` JSON-LD (`@id: https://gopa.vditri.in/#person`).
2. An optional visible link in `index.html`.
3. Update `dateModified` in JSON-LD and `<lastmod>` in `sitemap.xml`, then push to `main`.
