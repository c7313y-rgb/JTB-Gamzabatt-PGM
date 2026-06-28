# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

A Japanese-language static landing page (LP) for a school trip educational program — a collaboration between **Kamja Batt** (カムジャバト, a Korean potato bread brand), **Mitsukoshi Isetan** (三越伊勢丹), and **JTB**. The LP is a sales/marketing demo used to pitch the program to schools and enterprises.

Deployed via **GitHub Pages**: `index.html` and `assets/` at the repository root map directly to the public site.

## Repository structure

```
index.html        # The entire site — HTML, CSS, and JS all inline
assets/           # WebP images only (no SVG except favicon)
```

There is no build step, no package manager, no framework, and no external dependencies. Everything is self-contained in `index.html`.

## Development workflow

Since there is no build system, development is direct file editing:

- **Preview locally**: Open `index.html` in a browser, or serve with any static server:
  ```bash
  python3 -m http.server 8080
  # or
  npx serve .
  ```
- **Deploy**: Push `index.html` and `assets/` to the `main` branch; GitHub Pages serves it automatically.

There are no lint, test, or build commands.

## Architecture of `index.html`

The file is structured as a single scroll-page with these sections (matched to `id` anchors):

| Section `id` | Content |
|---|---|
| `#top` / `.hero` | Hero with program summary stats |
| `#about` | 3 value cards + central inquiry question |
| `#school` | School operations: 3-tier plan (Light / Standard / Full), workload mini-cards |
| `#lecturer` | Lecturer option cards (Base / Online / On-site) |
| `#enterprise` | Enterprise touchpoints + dashboard of outputs |
| `#flow` | 3 phases: タビマエ / タビナカ / タビアト |
| `#themes` | 8 learning themes |
| `#deliverables` | Outputs for school / enterprise / students + Kanban board |
| `#calculator` | Interactive plan simulator (JS-driven) |
| `#safety` | Risk controls |
| `#stakeholders` | 5-stakeholder fit + 5-step rollout roadmap |
| `#contact` / `.cta` | Inquiry form (currently a no-op demo alert) |

**CSS**: All styles are in a single `<style>` block in `<head>`. CSS custom properties (on `:root`) define the full design token set — colors, shadows, radius, max-width. Two responsive breakpoints: `1040px` (tablet) and `680px` (mobile).

**JS**: Inline `<script>` at the end of `<body>`. Two functions:
1. `IntersectionObserver` — adds `.show` to `.reveal` elements on scroll to trigger CSS opacity/translate transitions.
2. `updateCalc()` — reads the four simulator inputs (`#students`, `#capacity`, `#enterpriseLevel`, `#lecturerSupport`) and writes derived values into the result panel and progress bars. All logic is `if/else` on string values; no external state.

## Items that must be replaced before going live

The README lists these placeholders:
- Contact email: `xxxxx@jtb.com` (in the CTA mailto link)
- Contact form: currently fires a `preventDefault` + `alert()`; needs a real Google Form or CRM URL
- Logos, photos, trademarks (all current assets are drafts)
- Pricing, lecturer option fees, on-site transport expense rules
- Implementation conditions, available dates, store photography permissions
- Privacy policy URL

## Language and content conventions

- All user-facing content is in **Japanese**.
- Section kickers (e.g. "Program Core", "School Operation") are in English uppercase.
- Color naming follows the `:root` token names (`--navy`, `--red`, `--gold`, `--cream`, etc.).
- Image assets are **WebP only**. Do not add JPG/PNG without converting.
- The `.reveal` + `.show` pattern drives all scroll animations; new content sections should follow the same pattern.
