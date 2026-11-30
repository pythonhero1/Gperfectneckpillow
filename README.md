# G Perfect Neck Pillow — Private Redesign Preview

A modern, responsive redesign concept for [gperfectneckpillow.com](https://www.gperfectneckpillow.com/), built with Astro and Tailwind CSS. This private concept preserves the business's verified product details, customer-care links, policies, testimonials and existing Wix checkout destinations.

## Commands

```bash
npm install
npm run dev
npm run check
npm run build
npm run preview
```

## Project structure

- `src/components/` — reusable header, footer, layout, product and testimonial components
- `src/pages/` — Home, Shop, About, Gallery, Reviews, FAQ, Contact and Shipping/Returns
- `src/styles/` — global design tokens, responsive utilities and accessibility styles
- `public/images/` — locally stored assets sourced from the public business website
- `public/robots.txt` and generated sitemap — basic technical SEO

## Implementation notes

- This is a private, independent redesign preview, not the official business website.
- Product CTAs deliberately connect to the original Wix store. No checkout, account or payment flow is imitated.
- Legal privacy content is not rewritten; the footer preserves the existing external privacy-policy destination.
- Medical language has been softened in redesigned copy. Product specifications, prices, materials, policies and testimonials come from the public current website.
- The canonical site value in `astro.config.mjs` targets the anticipated Cloudflare Pages preview URL and can be updated if Cloudflare assigns a different project hostname.

## Classic Wix Editor reproduction

The layout uses full-width strips, centered content containers, simple two- and three-column rows, repeatable product/testimonial cards, standard buttons, an accordion FAQ and a conventional mobile menu. All grids collapse to single-column mobile arrangements, and there are no Studio-only effects, advanced masks, WebGL, custom canvas interactions or fragile overlaps. The soft reveal, image hover and sticky header can be reproduced with standard Wix animations and settings.
