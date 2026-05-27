# apple-ring-concept-landing

A fictional Apple product launch page for "Apple Ring" — built as a frontend design experiment.
Apple-style dark aesthetic, animated titanium ring, cinematic scroll reveals, full pricing section.
Zero dependencies. Pure HTML + CSS + vanilla JS.

![Concept](https://img.shields.io/badge/Type-Fan%20Concept-0071e3?style=flat-square)
![No Dependencies](https://img.shields.io/badge/Dependencies-Zero-1d1d1f?style=flat-square)
![Deploy](https://img.shields.io/badge/Deploy-Vercel-000?style=flat-square&logo=vercel)

> ⚠️ This is a fictional fan concept and is NOT affiliated with Apple Inc. in any way.

## What's inside

- **Animated titanium ring** — pure CSS conic-gradient, orbiting dot, floating animation, radial glow
- **Apple-style dark navbar** with backdrop blur
- **Cinematic scroll reveals** via IntersectionObserver
- **Full feature grid** — 4 cards with accent glows
- **Spec bar** — key numbers displayed large
- **Big statement section** with gradient text
- **Color swatch selector** — 5 titanium finishes
- **3-tier pricing section** — Ring / Ring Pro / Ring Ultra
- **Disclaimer footer** — makes it clear it's a concept
- Fully responsive down to 375px

## Stack

| Layer | Tech |
|---|---|
| Markup | Semantic HTML5 |
| Styling | CSS custom properties, conic-gradient, backdrop-filter |
| Fonts | System font stack (SF Pro fallback to Helvetica Neue) |
| Animation | CSS keyframes + IntersectionObserver |
| Deploy | Vercel static |

## Deploy

```bash
# Vercel CLI
npm i -g vercel && vercel

# Or drag folder to vercel.com/new → Framework: Other → Deploy
```

## GitHub + Vercel auto-deploy
1. Push to GitHub as `apple-ring-concept-landing`
2. Import at vercel.com/new → Framework: **Other**
3. Every push auto-deploys ✅

## Local preview
```bash
open index.html
# or
npx serve .
```

## Customization

| Element | Location |
|---|---|
| Product name | `<title>`, `.hero-title`, nav link |
| Ring colors | CSS `conic-gradient` in `.ring-main` |
| Feature cards | `.feat-card` blocks |
| Specs | `.spec-item` blocks |
| Pricing tiers | `.price-card` blocks |
| Color swatches | `.swatch` + `.swatch-circle` backgrounds |
| Disclaimer | `footer .footer-legal` |

## Legal note
This page must retain the disclaimer that it is a fictional fan concept not affiliated with Apple Inc. Do not remove the footer disclaimer before publishing.

## License
MIT — educational and portfolio use only. Not for commercial use implying Apple affiliation.
