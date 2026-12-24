# Thumbnail Steroid

![Thumbnail Steroid hero](assets/hero.svg)

**Big words, real contrast, clean PNG — no watermark on the export.**

> Proof: six platform presets, templates, a WCAG contrast checker and safe-zone guides, rendered on a local canvas.
> **Try it: open `index.html`, pick a template, change three words, export PNG.**

Free forever (MIT) · No account · No watermark · No build step · Your photos never leave your device.

![Thumbnail Steroid logo](assets/logo.svg)

## The problem → the result → try it

- **Problem:** thumbnail tools watermark the export, lock platform presets behind plans, or upload your face photo to a server.
- **Result:** a canvas studio with six platform presets, templates, a WCAG contrast checker, safe-zone guides, a clickability score, A/B variants and watermark-free PNG export — 100% locally.
- **Try it:** open `index.html`, click **▶ Try a template**, change three words, export.

![Hero](assets/hero.svg)

## Quick start

1. Download or clone this repository.
2. Open `index.html` in any modern browser — double-clicking the file is enough.
3. Pick a preset (YouTube, Shorts/TikTok, Instagram, X, Blog/OG, Pinterest) or set a custom size.
4. Type a 3–5 word headline, tune colours until the score is green, toggle **safe zones** to check the duration-badge corner.
5. **Export PNG** (or 2× for retina). `Ctrl/⌘ + S` exports, `Ctrl/⌘ + Z` undoes.

Optional local server: `python3 -m http.server 8000` → http://localhost:8000

## Features

- **6 platform presets** + custom dimensions (200–4000 px), canvas auto-adapts text fitting and safe zones
- **6 proven templates** (curiosity, tutorial, versus, results, mistakes, calm expert) and 8 curated palettes with one-click randomiser
- **Typography engine**: auto-fit headline sizing, manual line breaks, left/centre/right alignment, outline (stroke), highlight bar or first-word accent, sub-line and badge
- **Backgrounds**: two-colour gradients, patterns (circles, stripes, sunburst, grid), your own photo with cover-fit, scale/offset and darken overlay for legibility
- **WCAG contrast checker**: real relative-luminance ratio against both gradient ends, with a concrete fix when it fails
- **Safe-zone guides**: 5% title-safe margin, YouTube duration-badge corner, mobile centre crop — guides never appear in exports
- **Clickability score (0–100)**: word count, contrast, relative headline size, line count, badge and sub-line hooks — each with advice
- **Tiny-feed simulation**: shrinks and softens the preview so you judge it at the size viewers actually see
- **A/B variants**: save up to 8 versions with thumbnails and scores, restore or delete, compare at a glance
- **Undo/redo** (60 steps), autosave to `localStorage`, project JSON import/export (4 MB cap, validated), PNG export at 1× and 2×
- Dark-mode aware UI, mobile responsive, full keyboard access, ARIA labels, reduced-motion support

## Why the score works

At feed size a thumbnail is ~120 px wide. The score encodes what survives that: few words, huge type (≥13% of canvas height), ≥4.5:1 contrast, ≤3 lines, plus a badge/sub-line as a second focal point. It is a readability heuristic — it cannot promise click-through, which also depends on the title, topic and audience — but unreadable thumbnails lose before any of that matters.

## Architecture

One self-contained `index.html`: inline CSS + vanilla JS + Canvas 2D, no dependencies, no network calls (CSP `connect-src 'none'`). Pure logic (contrast, safe zones, text fitting, scoring, cover-fit geometry) lives in `<script id="core">` with zero DOM access, so `tests/test.mjs` unit-tests the exact code the page runs.

```
.
├── index.html                  # the entire application (HTML + CSS + JS + Canvas)
├── assets/hero.svg             # original hero artwork (1600×900, social preview)
├── assets/logo.svg             # original logo
├── assets/screenshot.png       # UI screenshot (generated locally)
├── docs/PARITY_AND_LIMITS.md   # honest capability comparison
├── tests/test.mjs              # Node test suite (no dependencies): node tests/test.mjs
├── LICENSE                     # MIT
└── README.md
```

All artwork in `assets/` is original and generated for this project. This tool is not affiliated with YouTube, TikTok or Instagram.

## Security & privacy

- No network calls, analytics, accounts or tracking — enforced by a Content-Security-Policy meta.
- Photos are read locally via the File API and stored only in your browser; export JSON for backups.
- Imports are size-capped and schema-checked before anything is applied.

## Honest limits

No stock-photo library, no AI background removal, no cloud sync or team comments, and fonts are your system's (which keeps exports identical offline). Full comparison: [docs/PARITY_AND_LIMITS.md](docs/PARITY_AND_LIMITS.md).

## Masterclass: thumbnails that get clicked

1. **Three words, one emotion.** The title explains; the thumbnail provokes. Never repeat the title verbatim.
2. **Contrast is king.** One bright accent on a dark (or one dark on a light) background; check the ratio, don't guess.
3. **One focal point.** A face, an object or a number — if everything shouts, nothing is heard.
4. **Respect the badge corner.** Bottom-right belongs to the duration; keep text out of it (safe zones show you).
5. **Judge it tiny.** Toggle the feed simulation; if you can't read it at 240 px, neither can your viewer.
6. **Make two, choose one.** Save A/B variants, sleep on it, pick the one you understand fastest.

## Licence

MIT — free for personal and commercial use, exports included. See [LICENSE](LICENSE).
