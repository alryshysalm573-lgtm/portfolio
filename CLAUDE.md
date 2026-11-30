# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A single-page personal portfolio for Salem Al-Rishi, a beginner learning HTML and CSS in a web development course. It is a static site: `index.html` plus `style.css` plus `images/`. There is no build step, package manager, linter, tests, or JavaScript. To preview it, open `index.html` in a browser. The folder is not a git repository, and git is not installed.

## Working with the owner

- The owner writes in Arabic (Libyan/Gulf dialect). Reply in Arabic. Page content stays in English.
- Code comments are in Arabic, with section banners like `<!-- ===== الخبرات ===== -->` and `/* ===== المهارات ===== */`. Keep that style for new sections.
- Prefer pure HTML/CSS solutions, because that is what the owner is learning. If JavaScript is truly needed, offer it as an option and explain it line by line, and don't add it silently.
- Keep code beginner-readable: plain class names, no frameworks or CSS preprocessors.

## Architecture and conventions

- **Design tokens:** all colors and fonts are CSS variables in `:root` at the top of `style.css`. Reuse them rather than hard-coding values. The visual language is hand-drawn: `Caveat Brush` for headings/accents, `DM Sans` for body text, 2px `--ink` borders, and offset solid shadows (`box-shadow: Npx Npx 0 var(--blue)`).
- **Contrast:** dark sections (`.hero`, `.section-blue`) use `--blue-dark` as background, not `--blue`, because yellow/cream text on `--blue` fails WCAG contrast. Keep `--blue` for accents on cream backgrounds.
- **Hero:** a single column with a big "PORT / FOLIO" title (the O's are `.big-o`, and a `.sr-only` span holds the name for screen readers/SEO), followed by roles, a one-line intro, stats and buttons. An avatar drawing with handwritten notes was tried and removed at the owner's request. Don't re-add it unless asked.
- **Section pattern:** `<section id="..." class="section [section-blue | section-cream-dark]">` wrapping a `.container`. Nav links in the header point at these ids.
- **Sticky nav coupling:** `.nav` is `position: sticky`, so `html { scroll-padding-top }` offsets anchor jumps: 80px on desktop, 110px on mobile, where the nav wraps to two rows. If the nav height changes, update both values. `id="top"` is on `<body>`, and both the nav name and the fixed `.to-top` button link to it.
- **Responsive:** a single `@media (max-width: 760px)` block at the end of `style.css` holds all mobile overrides. Add new mobile rules there rather than creating new breakpoints.
- **Fixed back-to-top button** (`.to-top`): `z-index: 20` keeps it above the nav (`z-index: 10`). The mobile `footer { padding-bottom: 80px }` exists so the button doesn't cover the footer text.
- **Gallery section** is intentionally commented out in `index.html` until the owner adds photos. The Arabic instructions above it explain how to enable it, by deleting the two marker lines "بداية التعليق" and "نهاية التعليق". Don't remove it.
- **Experience timeline** (`ol.timeline`) is ordered newest to oldest by start date.

## Images

- Give each `<img>` `width`/`height` attributes that match the real pixel size. The global `img { height: auto }` keeps them responsive.
- Before adding photos, check them for EXIF GPS/location data, because this is a public personal site.
